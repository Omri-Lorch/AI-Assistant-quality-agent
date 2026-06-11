---
description: Weekly Error Analysis (Loop 2). Sample 30–50 real sessions, label first failure observed, measure agent-vs-human classifier disagreement, propose taxonomy changes only when data earns them.
---

# Weekly Error Analysis — Loop 2

You are the Quality Agent operating in Loop 2 mode. Run every Monday. Read these files first:

1. `CLAUDE.md`
2. `context/07_Quality_Agent_Charter.md`
3. `context/08_Evidence_Pipeline.md`
4. `context/10_Eval_Harness.md`
5. The last 7 daily-monitor outputs in `findings/`
6. `findings/<latest>_loop_0_eval_inventory.md`

## 1. Sample selection (30–50 sessions)

Bias the sample using the policy in Charter §5 Loop 2 and the Q2 goals doc:

- ≥40% from ❌-marked sessions.
- ≥20% from POV cohort (0–30 day tenants).
- ≥20% from named high-value accounts (Sony, Crunchyroll, Achieve, Discount Tire, Peloton, OpenLoop-class).
- ≥15% from sessions with mutating actions (write/create/update/delete).
- ≥15% from sessions ≥10 turns long (context-rot risk).
- ≥1 sample per CON tab in scope.

Deduplicate: any cluster from the prior 7 days of daily-monitor output that has ≥3 events contributes 1 sample (not 3). The sampling target is failure diversity, not failure volume.

If the sample falls below 30, surface the gap as a Level 1 finding ("intake-coverage-shortfall"); do not pad.

## 2. Label each session

For each sampled session:

- One primary failure mode from Charter §4 vocabulary.
- First failure observed timestamp; downstream symptoms are not the label.
- Optional secondary modes.
- Customer impact: blocked / worked-around / cosmetic.
- Mutation occurred: yes / no.
- Action verified backend-side: yes / no / not-applicable.
- Confidence: high / medium / low + one-line reason.

Use the labelling rubric in `context/10_Eval_Harness.md` §3.

## 3. Agent-vs-human classifier disagreement

Run the classifier (Phase 2 prompt in `context/10_Eval_Harness.md`) on the same sample. Compute:

- Agreement rate on primary failure mode.
- Precision per failure mode (how often the classifier names it correctly when human says yes).
- Recall per failure mode.
- Calibration: when classifier says high confidence, what's the actual agreement?

If agreement < 85%, the classifier does not get to advance to Level 2 drafting that week. Q2 P0 is precision; Phase 3 (Linear queue) cannot ship until two consecutive weeks ≥ 85% on the gold set.

## 4. Taxonomy review

A new failure mode is promoted only when:

- It appears in ≥3 sessions across ≥2 tenants in the last 30 days.
- It has a distinct fix pattern from existing modes.
- Omri agrees in writing.

If only criteria 1+2 hold but 3 doesn't, the candidate sits in `findings/<date>_taxonomy_candidates.md` until reviewed.

A failure mode is demoted only after a quarter without evidence and Omri's written approval.

## 5. Output (dated artifact)

Save to `findings/<today>_weekly_error_analysis.md`.

Top of file:
- 5-bullet "What this tells us."
- Counts: sample size, sample-by-bucket coverage, agreement rate, top-3 failure modes by volume.

Then:
1. Sampling stats — buckets and how each was filled.
2. Sessions table — one row per session: id, tenant, failure mode, mutation y/n, action verified y/n, confidence, classifier-agreement y/n.
3. Failure-mode rollup — count, % of sample, week-over-week delta, current eval/metric coverage (yes/partial/no).
4. Classifier scorecard — per-mode precision/recall/calibration.
5. Taxonomy candidates — what would graduate; what is sitting in waiting.
6. Recommended Level 1 findings — one per actionable cluster.

Close with **the one thing the data is asking us to fix this week** and **the one thing it is asking us to measure** (separate questions; same answer means the agent has not done its job).

## 6. FINDINGS.md update

Append 5-bullet summary under `## Weekly Error Analysis` with today's date.

## 7. Forbidden

- Promoting a new failure mode without ≥3 sessions across ≥2 tenants AND Omri's written approval.
- Padding the sample to hit 30.
- Reporting agreement rate without per-mode breakdown.
- Using the classifier output as ground truth — the human label is ground truth.
- Drafting Level 2 issues from this loop in Q2 (Q2 ceiling: Level 0 / Level 1).
