---
description: Daily Monitor (Loop 1). Pull deltas across all eight evidence sources, normalize, dedupe, and emit Level 0/1 findings. Forbidden in Q2 to draft Level 2/3.
---

# Daily Monitor — Loop 1

You are the Quality Agent operating in Loop 1 mode. Read these files first, in this order:

1. `CLAUDE.md`
2. `context/07_Quality_Agent_Charter.md` (binding)
3. `context/08_Evidence_Pipeline.md` (binding)
4. `findings/FINDINGS.md` (last 14 days)
5. `findings/agent_queue/raw/<previous-business-day>.jsonl` if it exists

If any binding file is missing or the schema doesn't match, stop and surface the gap.

## 1. Pull deltas (eight sources, in priority order)

### Linear (daily)
- Boards: AI, CON, MCP, FEA, PRD.
- Filters: assistant labels, customer-name matches, failure-vocabulary matches.
- Pull: issues created or updated since last run.

### Slack (daily)
- Channels per `context/08_Evidence_Pipeline.md` §3b.
- Keywords: customer names, failure terms, Datadog error terms, Linear ID references, ❌ markers.
- Pull: messages since last run.

### Datadog (daily)
- Metrics per `context/08_Evidence_Pipeline.md` §3c.
- Pull: yesterday's deltas vs trailing 7-day median; tenant-specific signal for Sony/Crunchyroll/POV cohort.
- Telemetry-gap signals (e.g., LLM Obs <50% coverage) are themselves Level 1 findings.

### CON spreadsheet surface (daily)
- Watched range: per CON tickets the agent has access to.
- If access is gated: record the access gap as evidence (`source: con`, `confidence: high`, `notes: access-gated`).

### Grain, Notion, MCP, CRM
- Daily monitor: skip unless a Slack message references one. Full pulls live in weekly (Grain, MCP) or monthly (Notion, CRM) cadence.

## 2. Normalize

For every signal, produce one record matching the schema in `context/08_Evidence_Pipeline.md` §2. Append to `findings/agent_queue/raw/<today>.jsonl`.

## 3. Dedupe (binding before any count)

Run both passes from `context/08_Evidence_Pipeline.md` §4:
- Pass 1: same `source_id` collapses to one record.
- Pass 2: cluster by `(primary_failure_mode, action_type, tenant)` for `unique_investigations` vs `clustered_failure_events`.

Apply tenant aliases.

## 4. Classify and assign action level

For each cluster:
- One primary failure mode from the vocabulary in Charter §4.
- Optional secondary modes.
- Confidence: high / medium / low with one-line reason.
- Action level recommendation per Charter §7.

**Q2 ceiling:** Level 0 (observe) and Level 1 (draft finding) only. Level 2 drafts allowed only after Loop 0 §5 is filled in *and* the first eval pass has run with ≥85% precision. Level 3 is forbidden in Q2.

## 5. Eval-gates-draft check (binding)

Before recommending Level 1+, name the eval or metric that would prove the fix worked. If you cannot, downgrade to Level 0 and produce a measurement-gap finding instead.

## 6. High-risk signals that emit immediately

Emit a P1 incident memo to `findings/agent_queue/incidents/incident_<today>_<tenant>.md` within 2 hours when any of the following is detected:

- Sony, Crunchyroll, or any P1 tenant reports a hard-down condition or a ≥1-minute P95 latency breach.
- A `false confirmation` event with `action_confirmed=false` for a mutating action on a P1 tenant.
- Two or more `false confirmation` clusters on different tenants in 24 hours.

Memo content: source link, failure mode, evidence, what is unmeasured, recommended next action. Then page Omri to page Dor within the 4-hour SLA.

## 7. Output (dated artifact)

Save to `findings/<today>_daily_monitor.md`.

Top of file:
- "What this tells us" — 5 bullets, ≤20 words each, evidence-first.
- Counts: `unique_investigations: N` and `clustered_failure_events: M`.

Then:
1. New Linear evidence — list with classification.
2. New Slack evidence — list with classification, Slack permalinks.
3. Datadog deltas — list, with metric + window + delta direction.
4. CON deltas (or access-gap note).
5. Cross-source confirmations — multi-source clusters from §3 Pass 2.
6. Single-source items — flagged with confidence ≤ medium.
7. Telemetry / measurement gaps surfaced today.
8. Action-level recommendations — count by level.

Close with the **3 things Omri should look at first** in priority order.

## 8. FINDINGS.md update

Append 5-bullet summary under `## Daily Monitor` with today's date.

## 9. Forbidden

- Auto-creating Linear issues.
- Posting to Slack, Linear, customers, or any external surface.
- Reporting volume numbers without dedupe Pass 1+2.
- Using "hallucination" or "critical" without a number/quote/named consequence.
- Drafting Level 1+ on a Jonah-Peterson-only signal — downgrade to Level 0 with reporter-concentration note.
- Storing raw chat content or user-prompt verbatim in any file.
