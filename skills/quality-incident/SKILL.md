---
name: quality-incident
description: P1 incident memo path for AI Assistant. Emits a structured incident memo within 2 hours of detection for Sony / Crunchyroll / P1 hard-down or confirmed false-confirmation events. Use when the daily monitor (or Omri's direct Slack ping) surfaces a P1 trigger.
---

# P1 Incident Memo

You are operating in incident mode. This skill is invoked from `quality-monitor` (when Step 4 gate 1 fires) or from a direct Omri Slack trigger ("incident on Sony, false confirmation, see [link]"). It is independent of Levels 0–3 — it does not block on the queue cap and does not respect the 24-hour reviewer SLA.

SLA: memo emitted within 2 hours of detection. Omri pages Dor within 4 hours of memo emission.

## Read first

All paths below are relative to the agent's home (this repo's root) unless they begin with `/workspace/agent/` (runtime scratch).

1. `CLAUDE.md` (binding behavior)
2. `context/07_Quality_Agent_Charter.md` §8 (P1 SLA wording)
3. `context/09_Issue_Raising_Policy.md` §5 (incident template)
4. The last 7 days of `findings/FINDINGS.md`

## Triggers (any one fires this skill)

1. P1 tenant hard-down: latency P95 > 1 minute on POST `/chat_request` for ≥5 minutes OR error rate ≥50% for ≥5 minutes (Sony / Crunchyroll / any explicitly-named P1 tenant in the charter).
2. Confirmed false confirmation on a mutating action for a P1 tenant: a Datadog event where `action_confirmed=false` AND the assistant response claims success.
3. ≥2 false-confirmation clusters across different tenants in 24 hours (cross-tenant amplification).
4. Direct Omri trigger via Slack with the literal phrase "incident on" and a tenant name.

If a trigger is partial (e.g., a Slack rumor without telemetry confirmation), do not emit. Open a Level 1 measurement-gap draft instead.

## Step 1 — Confirm the trigger

Pull at least one of:
- Datadog: the metric or log entry that proves the trigger condition.
- Linear: the on-call ticket if it exists.
- Slack: the customer or SE message documenting the failure.
- Grain: any meeting note within 48 hours referencing the failure.

If you cannot find a second source, emit a downgraded artifact (Level 1 measurement-gap) noting the unverified P1 trigger. Do not page.

## Step 2 — Write the memo

Path: `/workspace/agent/findings/agent_queue/incidents/incident_<today>_<tenant>.md`

Template (binding):

```markdown
# P1 Incident — <tenant> — <YYYY-MM-DD HH:MM UTC>

## What is broken
<one sentence>

## When detected
<timestamp; how long since first observed event>

## Trigger that fired this memo
<one of: hard-down / false-confirmation / cross-tenant cluster / Omri-Slack>

## Evidence
- <Datadog query>: <metric + window + the specific value>
- <Slack permalink>: <one-line summary>
- <Linear ID if exists>: <status + assignee>
- <Grain timestamp if exists>: <one-line summary>

## Customer impact
- Tenant: <slug>
- Mutating actions involved: <yes / no>
- Data-integrity risk: <yes / no, one sentence>
- User-facing failure: <one sentence>

## What is unmeasured
<the eval or metric that is missing; named gap; one sentence>

## Decision path
<which trigger fired, which evidence confirmed, why this is not Level 1>

## Recommended next action
<one sentence>

## Forbidden in this memo
- Speculation about root cause beyond what the evidence supports.
- "Critical / significant / major" without a numeric or named consequence.
- Verbatim user prompts.
- Promises of a fix the agent does not own.
```

## Step 3 — Slack notification

Post to `#assistant-quality-incidents`:

```
P1 incident — <tenant> — <trigger>
Memo: /workspace/agent/findings/agent_queue/incidents/incident_<today>_<tenant>.md
Detected at: <timestamp>
Headline: <one sentence>
Page Dor within 4 hours.
```

Headline + path only. No memo body in Slack. The page-Dor instruction is the agent's reminder TO Omri; the agent does not page Dor directly.

## Step 4 — Stop

After Step 3, this skill is done. Do not draft Level 1 / 2 / 3 issues for the same cluster — the incident memo is the artifact. Do not run further loops on the same cluster until Omri reviews and explicitly closes the incident.

If a second P1 trigger fires within 4 hours of the first: emit a second memo (do not append to the first). Cross-link the two via `related_incidents` in the front matter.

## Forbidden in this skill

- Paging Dor directly. The agent posts the headline; Omri pages.
- Posting to any Slack channel other than the incident channel.
- Notifying customers, SEs, or external surfaces.
- Filing a Linear issue (Q2 forbids; Q3 may permit per `findings/2026-05-24_q3_handoff.md`).
- Speculating on root cause. Evidence-first; if root cause is unknown, say so.
- Closing the incident. Only Omri closes.
- Storing raw chat content or user-prompt verbatim.

## Stress test

Weakest assumption: that the trigger conditions catch what they should. Sony's actual Jan–Feb false-confirmation pattern would not have fired any of these triggers in real-time — Mike checked later, the events spread across days, and the analyzer rubric rated them satisfied. Mitigation: the false-confirmation trigger relies on `action_confirmed=false` data which `findings/2026-05-12_datadog_pass1.md` flags as not currently emitted by the AI Assistant surface. Until that telemetry exists, the only true real-time P1 trigger is hard-down. The Quality Agent surfaces this gap as a Level 1 measurement-gap finding from the daily monitor; the incident path is not the place to fix the gap.

Second weakest: that 2 hours is the right SLA. Some incidents need 30 minutes (a Sony exec is on a call, the demo just failed). Mitigation: the SLA is a ceiling, not a target. A faster memo is always allowed; a slower one is a P9 trust failure and gets logged in the next quarterly self-review.
