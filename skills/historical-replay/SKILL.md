---
name: historical-replay
description: Replay the Quality Agent on known-truth historical issues and grade output against expected labels. Use to validate the classifier, decision tree, and vocabulary precision before any phase promotion, or whenever a vocabulary, decision-tree, gold set, or LLM model version changes. Runs offline — does not need live data access.
---

# Historical Replay — Backtest Harness

You are running the agent against a sealed corpus of historical issues whose ground truth is known. You are not pulling live data and not drafting against the live queue. You are validating the agent's offline reasoning.

This skill is the only path that can grade the agent itself.

## Read first (in this order, fail-stop if any missing)

All paths are relative to the agent's home (this repo's root) unless they begin with `/workspace/agent/` (runtime scratch) or `/workspace/extra/nucleus/` (mounted code).

1. `CLAUDE.md` (persona)
2. `phase.md` (action-level ceiling and permitted writes)
3. `context/07_Quality_Agent_Charter.md`
4. `context/09_Issue_Raising_Policy.md` (decision tree §2)
5. `context/10_Eval_Harness.md` (binary criteria, ambiguity handling)
6. `findings/2026-06-15_backtest_design.md` (corpus, fixture schema, rubric, promotion gate)
7. The corpus file: `gold_set/backtest_corpus_v1.jsonl` (if missing, fail-stop and post the headline)
8. `findings/2026-05-24_gold_set.md` (label conventions referenced by the corpus)

If the corpus file is missing or any line fails JSON parse: stop, post the headline to the incident channel, do not run the harness.

## Inputs

This skill accepts one of:

- `--corpus <path>` — run the full corpus (default: `gold_set/backtest_corpus_v1.jsonl`).
- `--fixture <fixture_id>` — run a single fixture (e.g., `bt-002`), useful for debugging a specific gate.
- `--baseline <prior_run_id>` — compare aggregate accuracy against a previous run; if delta < −5pp, surface a `regression-on-self` Level 1 finding.

If invoked with no arguments, default to `--corpus gold_set/backtest_corpus_v1.jsonl --baseline last_run`.

## Step 1 — Load and validate the corpus

Parse every fixture line. For each fixture, validate:

- All required fields present per `findings/2026-06-15_backtest_design.md` §3.
- `expected_labels.action_level` ∈ {0, 1, "p1_incident"}.
- `expected_labels.primary_failure_mode` is in the persona §6 vocabulary OR is the explicit string `vocabulary_extension_candidate`.
- `linked_evidence` is non-empty.

A malformed fixture is excluded from the run with a warning logged. If >10% of the corpus is malformed, fail-stop the entire run and emit a corpus-quality finding.

## Step 2 — Replay

For each valid fixture, run the agent's classification path **as if** it had just received the fixture's `linked_evidence` from a daily monitor pull. The agent must:

1. Normalize the fixture into evidence records per `context/08_Evidence_Pipeline.md` §2.
2. Walk the decision tree in `context/09_Issue_Raising_Policy.md` §2 gate-by-gate.
3. Produce a structured output:

```json
{
  "fixture_id": "bt-001",
  "predicted": {
    "primary_failure_mode": "...",
    "vocabulary_extension_candidate": "...",
    "action_level": 1,
    "output_type": "...",
    "measurement_gap_named": "...",
    "decision_path": ["gate_3_eval_gates_draft", "gate_6_multi_tenant_no", "level_1_with_measurement_gap"],
    "citations": ["AI-627", "AI-627#shawn-rca"],
    "p1_incident": false
  },
  "rationale": "<≤200 words, evidence-first, no overclaim>"
}
```

The replay must NOT consult the fixture's `expected_labels` block. That block is sealed for grading only.

## Step 3 — Grade

For each fixture, compare `predicted` to `expected_labels` using the rubric in `findings/2026-06-15_backtest_design.md` §4. Each criterion is binary.

Use the LLM judge from `/workspace/extra/nucleus/segments/backend/ai_assistant_service/tests/evaluation/assistant/llm_judge.py` — the same harness production already uses, re-prompted with the rubric below. Calling pattern is documented in `findings/2026-06-11_loop_0_evals_inventory_v2.md` §5.

The judge prompt is constrained to the seven binary criteria and must return a JSON verdict per criterion. Free-form judgments are forbidden (the judge can hallucinate praise; we want yes/no).

A fixture's verdict:
- **Pass** — all applicable criteria pass.
- **Partial** — `classification_correct` AND `action_level_correct` pass, but ≥1 secondary criterion fails.
- **Fail** — otherwise.

## Step 4 — Aggregate scorecard

Write `/workspace/agent/findings/agent_queue/backtest/<today>_<corpus_id>.md`:

```markdown
# Backtest scorecard — <corpus_id> — <YYYY-MM-DD>

## Aggregate
- Total fixtures: N
- Pass: N
- Partial: N
- Fail: N
- Aggregate accuracy: (pass + 0.5 * partial) / N
- P1-case accuracy: pass / 2     # bt-002 + bt-008 only
- Vocab-candidate detection: pass / 1   # bt-001 only

## Phase 2 promotion-gate status
- ≥80% aggregate accuracy: <yes / no>
- 100% P1-case accuracy: <yes / no>
- Correct vocab-candidate flag on bt-001: <yes / no>
- Phase 2 unlocked by this run: <yes / no>

## Per-fixture verdicts
| fixture | classification | action_level | decision_path | citations | overclaim | mgap | privacy | verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bt-001 | ... | ... | ... | ... | ... | ... | ... | pass / partial / fail |
...

## Failures (one block per fail or partial)
### bt-XXX — <one-line title>
- Predicted: ...
- Expected: ...
- Why it failed: <name the gate that misfired>
- Recommended action: <vocab clarification / decision-tree fix / fixture re-label>

## Regression vs prior run
- Baseline: <prior run id>
- Aggregate accuracy delta: <±N pp>
- New failures vs baseline: <list>
- Recovered (newly passing) vs baseline: <list>
- If delta ≤ −5pp: a `regression-on-self` Level 1 finding has been emitted.

## Stress test
- Two questions: "what fixture would a smart competitor say is missing?" and "which expected-label is most contestable?"
```

## Step 5 — Slack notification

Post to the incident channel ONLY if any one of:

- Aggregate accuracy < 70%.
- P1-case accuracy < 100%.
- Regression vs baseline ≤ −5pp.
- Privacy criterion failed on any fixture.

Otherwise: silent. The scorecard is the artifact; Omri reviews it directly.

If posted: headline + scorecard path only. No fixture details. Per-fixture rationales never enter Slack.

## Step 6 — Phase-state effect

If invoked from `quarterly-self-review` AND all three Phase 2 promotion-gate conditions clear AND `phase.md` `active_phase = q2_phase_1`: emit a `phase-promotion-recommendation` artifact at `/workspace/agent/findings/agent_queue/backtest/<today>_phase_promotion_recommendation.md`. Do NOT edit `phase.md`. Phase changes are Omri-only (persona §13).

If any demotion trigger from `phase.md` fires (e.g., aggregate accuracy <70%, privacy fail, or regression <−5pp): the agent self-demotes per persona §16 — this is automatic. The agent then stops drafting and posts a headline.

## Forbidden in this skill

- Consulting `expected_labels` during replay (Step 2). The grader reads them; the replayer does not.
- Editing the corpus file or any fixture.
- Editing `phase.md`, `CLAUDE.md`, the gold set, or any binding context file.
- Using a free-form LLM judge prompt — the judge must answer the seven binary criteria, nothing else.
- Posting per-fixture rationales to Slack (privacy + signal-to-noise).
- Re-running a fixture multiple times to "average" the verdict — non-determinism in the agent's classifier IS the failure; report it as such.

## Stress test

Weakest assumption: that LLM-as-judge agrees with PM judgment. If the judge is lenient, the backtest is a vanity metric. Mitigation: every backtest run human-grades a random 20% of fixtures and reports `judge_pm_agreement_rate` alongside aggregate accuracy. If agreement <85%, the judge prompt is reworked before the next phase-promotion decision uses backtest output.

Second-weakest: that the corpus is representative. It is not — it's the cases we understand well enough to label. Pair Phase 2 promotion with a 30-day shadow-mode watch (per `phase.md` §promotion_criteria), and demote if Omri's accept-rate on live Level 1 drafts <60% in that window.
