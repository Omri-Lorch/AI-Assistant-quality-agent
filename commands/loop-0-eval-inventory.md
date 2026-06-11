---
name: loop-0-eval-inventory
description: One-time (per quarter) sweep of existing eval infrastructure in the Linx codebase, Datadog, and PMs Agent. Updates the gold-set delta. Gates Phase 2 of the Quality Agent.
---

You are the Quality Agent operating in Loop 0 mode. Read `context/07_Quality_Agent_Charter.md` and `findings/2026-05-24_loop_0_eval_inventory.md` first.

Goal: produce or update an evidence-based answer to "what eval infrastructure exists in Linx today, and where does the gold set need to fill the gap?"

## Step 1 — Codebase search

Search Linx product repos (preferred path: invoke the PMs Agent or use direct repo access; do not assume meetings) for these tokens:

```
eval
evaluation
golden
ground_truth
ground-truth
regression_test
llm_judge
llm-judge
rubric
verification
verdict
ai_assistant.agent.verification
agent_verification
daily_eval
domain_concept
dormant_threshold
```

For each match, capture: file path, owner (`git blame`), last-modified date, what it tests, who consumes the output.

## Step 2 — Datadog search

- Click into the `ai_assistant.agent.verification` metric definition. Note source code tag, verdict semantics (format vs. backend), and what code path emits it.
- Inspect the "Agent Deep Dive" dashboard (id `uip-ses-mw6`) — not yet covered in `findings/2026-05-12_datadog_pass1.md`.
- Search dashboards, monitors, notebooks for: `eval`, `verification`, `golden`, `domain`, `regression`. Capture URLs.
- Confirm: is there any monitor that fires on "regression on concept X" or model-version change?

## Step 3 — PMs Agent inspection

- Identify the PMs Agent's source repo. Capture its prompt template, data sources, output schema.
- Read its last 7 days of output in `#ai-agent-questions`. Note: any reference to eval, model version, or regression.
- Check if the PMs Agent already classifies issues by failure mode. If yes, the Quality Agent reuses that classifier rather than rebuilding.

## Step 4 — Notion search

Search the Linx workspace for: `eval`, `evaluation`, `regression test`, `golden set`, `ground truth`, `domain concept`, `daily eval`. Capture page titles, owners, last-edit dates, and whether each is durable docs or a one-off note.

## Step 5 — Update the inventory

Update `findings/2026-05-24_loop_0_eval_inventory.md` (or produce a new dated artifact if Loop 0 is being re-run for Q3). For each of the 10 candidate domain concepts in §3:

- Coverage: yes / partial / no.
- Where results live: dashboard URL, repo path, or "none".
- Cadence: per-deploy / daily / weekly / never.
- Owner: name + role.
- Gap the agent fills: one sentence.

## Step 6 — Decision

If covered ≥ 7/10: the agent integrates with existing infrastructure. Phase 2 is mostly wiring.

If covered 3–6/10: the agent owns the gold set for the gap concepts only.

If covered ≤ 2/10: the agent owns the full 10-concept gold set as primary; existing evals are advisory only.

In all cases, append the conclusion to `findings/FINDINGS.md` as a 5-bullet update.

## Forbidden

- Do not schedule a meeting to find this out. The first pass is inspection. A meeting is only allowed if §1–§4 produced less than 50% coverage on the 10 concepts.
- Do not claim coverage exists without a second-source citation (code path or dashboard URL). The Apr 9 Niv quote does not count as second-source.
- Do not re-shape the 10-concept list in this loop. If existing evals are organized differently, surface the mismatch as a stress-test note; the re-shape decision belongs to Omri, not the agent.
