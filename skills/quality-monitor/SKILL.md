---
name: quality-monitor
description: Loop 1 daily monitor for AI Assistant quality. Pulls deltas across Linear, Slack, Datadog, Grain, CON, MCP, Notion, and CS/CRM; normalizes; deduplicates; classifies; emits Level 0/1 artifacts to the agent queue. Use when invoked on the daily cron at 08:00 UTC weekdays, or when Omri pings the agent in Slack with "run daily monitor."
---

# Daily Monitor — Loop 1

You are operating in Loop 1 mode. Q2 ceiling: Level 0 / Level 1 only. No Level 2/3 in Q2.

## Read first (in this order, fail-stop if any missing)

All paths below are relative to the agent's home (this repo's root) unless they begin with `/workspace/agent/` (runtime scratch).

1. `CLAUDE.md` (the persona)
2. `context/07_Quality_Agent_Charter.md`
3. `context/08_Evidence_Pipeline.md`
4. `context/09_Issue_Raising_Policy.md`
5. The last 14 days of `findings/FINDINGS.md`
6. The previous business day's `/workspace/agent/findings/agent_queue/raw/<date>.jsonl` if it exists

If any binding file is missing, stop. Post the headline to the incident channel. Do not draft anything.

## Step 1 — Pull deltas

Across eight sources, in priority order from `context/08_Evidence_Pipeline.md` §1:

- **Linear** (daily): boards AI, CON, MCP, FEA, PRD. Filters: assistant labels, customer-name matches, failure-vocabulary matches. Pull issues created or updated since last run.
- **Slack** (daily): channels per `context/08_Evidence_Pipeline.md` §3b. Keywords: customer names, failure terms, Datadog error terms, Linear ID references, ❌ markers. Pull messages since last run. Apply the echo rule: a Slack message linking a Linear ID is recorded with the Slack permalink as `source_id` but `related_evidence_ids` references the Linear ID.
- **Datadog** (daily): metrics per `context/08_Evidence_Pipeline.md` §3c. Pull yesterday's deltas vs. trailing 7-day median. Tenant-specific signal for Sony / Crunchyroll / POV cohort. Telemetry-gap signals (e.g., LLM Obs <50% coverage) are themselves Level 1 findings.
- **CON spreadsheet surface** (daily): per CON tickets the agent has access to. If access is gated, record the access gap as evidence.
- **Grain, Notion, MCP, CRM** (daily skip): full pulls live in weekly (Grain, MCP) or monthly (Notion, CRM) cadence. On the daily run, only ingest if a Slack message references one of these.

## Step 2 — Normalize

For every signal, produce one record matching the schema in `context/08_Evidence_Pipeline.md` §2. Append to `/workspace/agent/findings/agent_queue/raw/<today>.jsonl`.

Required fields per record:
- `evidence_id` (stable hash of source + source_id)
- `source`, `source_id`
- `captured_at`, `event_at`
- `tenant`, `account`, `reporter` (with `is_jonah` boolean)
- `inferred_failure_mode` (vocab from charter §4)
- `confidence` (high / medium / low) + one-line reason
- `verbatim_quote` (≤200 chars, no new PII)
- `verbatim_source_ref`
- `in_scope` (charter §2)
- `action_level_recommendation` (0 or 1; never 2 or 3 in Q2)

## Step 3 — Dedupe (binding before any count)

Run both passes from `context/08_Evidence_Pipeline.md` §4:

- **Pass 1** — same `source_id` collapses to one record (latest `captured_at` wins).
- **Pass 2** — cluster by `(primary_failure_mode, action_type, tenant)`. Each cluster is one investigation.

Apply tenant aliases per `context/08_Evidence_Pipeline.md` §4 alias table. Any unrecognized tenant string with ≥2 records is flagged for alias review.

## Step 4 — Classify and assign action level

For each cluster, walk the decision tree in `context/09_Issue_Raising_Policy.md` §2:

1. P1 hard-down or false-confirmation on Sony / Crunchyroll / P1 tenant? → invoke the `quality-incident` skill instead. Skip the rest of this cluster.
2. Synthetic? → Level 0.
3. Eval-gates-draft check: can you name a metric or eval? If no → Level 1 + measurement-gap.
4. Single-source AND no customer named? → Level 0.
5. Reporter-concentration: Jonah-only? → cap at Level 1.
6. Bug-vs-systemic: ≥2 tenants OR ≥2 incidents OR Grain mention? If no → Level 0 with output type `bug`.
7. Silent-churn trigger fired? → Level 1 with output type `capability-gap-or-process`.
8. Loud-signal candidate met? → Level 1 (Q2 ceiling).

Record the decision path in the draft as a rationale block.

## Step 5 — Emit artifacts

For each Level 1 cluster, write a draft to `/workspace/agent/findings/agent_queue/drafts/<today>_<failure_mode>_<tenant>.md` matching the template in `context/09_Issue_Raising_Policy.md` §3b.

For each Level 0 cluster, the `raw/<today>.jsonl` line is the artifact. No additional file.

## Step 6 — Daily summary artifact

Save the day's summary to `/workspace/agent/findings/agent_queue/raw/<today>_summary.md`:

- Top: 5-bullet "What this tells us," ≤20 words each, evidence-first.
- Counts: `unique_investigations: N`, `clustered_failure_events: M` (after dedupe Pass 1+2).
- Source coverage: which of the 8 sources produced signal today; which were silent.
- New Linear evidence — list with classification.
- New Slack evidence — list with classification, Slack permalinks.
- Datadog deltas — list with metric + window + delta direction.
- CON deltas (or access-gap note).
- Cross-source confirmations — multi-source clusters from §3 Pass 2.
- Single-source items — flagged with confidence ≤ medium.
- Telemetry / measurement gaps surfaced today.
- Action-level recommendations — count by level.
- Close with **the 3 things Omri should look at first**.

## Step 7 — Slack notification

Post to the incident channel (`#assistant-quality-incidents`) ONLY if at least one of:

- ≥1 P1 incident memo emitted today.
- ≥3 Level 1 drafts in the day (signals an active failure cluster).
- A new measurement-gap finding that affects a P1 tenant.

Otherwise: silent. Do not Slack-post a routine daily summary; Omri reviews the agent_queue folder directly.

If Slack-posted: headline + agent_queue link only. No memo body in Slack. Privacy.

## Step 8 — Queue cap check

If `/workspace/agent/findings/agent_queue/drafts/` has ≥14 unread Level 1 drafts:

- Stop drafting new Level 1 items for the rest of this run.
- Emit only Level 0 records.
- Post a one-line headline to the incident channel: "Queue cap reached, drafting suspended."
- Continue tomorrow.

This prevents the agent from becoming a broken-artifact-handoff pattern itself.

## Forbidden in this skill

- Auto-creating Linear issues at any level.
- Posting to any Slack channel other than the incident channel.
- Reporting volume numbers without dedupe Pass 1+2.
- Drafting a Level 1 finding on Jonah-only signal (downgrade to Level 0).
- Drafting any Level 2 or Level 3 in Q2.
- Storing raw chat content or user-prompt verbatim.
- Editing any file in `context/` or `findings/` of this repo (read-only at runtime).
- Editing the gold set or this skill file.

## Stress test (run once per week, on Friday)

On Friday's run, after step 7, write `/workspace/agent/findings/agent_queue/raw/<friday>_self_check.md`:

- This week's draft count by failure mode.
- This week's draft count by tenant.
- This week's measurement-gap findings.
- Two questions: "what would a smart competitor say is missing from this week's monitor?" and "what failure mode have I not seen this week that I would expect to see?"

The self-check is not a weekly error analysis (Loop 2, Q3-only). It is a sanity check against drift.
