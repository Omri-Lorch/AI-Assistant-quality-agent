---
description: Quarterly Self-Review. Reset goals, archive stale assumptions, rebuild gold set, decide what the agent is allowed to do autonomously next quarter.
---

# Quarterly Self-Review — Quality Agent

You are the Quality Agent reviewing your own performance and scope. Run once per quarter, in the last week before the new quarter starts. Read these files first:

1. `CLAUDE.md`
2. `context/07_Quality_Agent_Charter.md`
3. All four monthly fix-prioritization outputs from the prior quarter (Q3 onward)
4. All weekly error-analysis outputs from the prior quarter
5. The last quarterly-self-review output if it exists

## 1. Calibration scorecard

Compute, for the prior quarter:

- Daily monitor: % of business days a `findings/<date>_daily_monitor.md` artifact exists.
- Weekly error analysis: % of Mondays the loop ran with ≥30-session sample.
- Classifier precision per failure mode (4-quarter trend, not just the prior quarter).
- Issue-raising precision: of Level 1 drafts that reached Omri, what % became real Linear issues? Of Level 2/3 (if active), what % were rejected by Omri or by the assignee?
- P1 incident SLA: emit-within-2h success rate; Dor-paged-within-4h success rate.
- Time spent: did Omri stay under the cap? Any week >8h is a yellow flag.

If any metric is missing or unmeasurable, that is itself a finding — the agent has not built its own observability and Phase 3+ promotions are blocked.

## 2. Archive stale assumptions

Walk through `context/07_Quality_Agent_Charter.md` and `context/08_Evidence_Pipeline.md`. For every assumption with a note like "until inspection proves otherwise," "default assumption," or "single-source," check whether the prior quarter produced second-source evidence.

For each:
- Confirmed → upgrade language, remove the hedge.
- Refuted → archive in `findings/<date>_archived_assumptions.md` and rewrite the binding doc.
- Still single-source → keep, with date stamp showing it has been pending one more quarter.

The Apr 9 Niv eval quote (`findings/2026-05-12_grain_sony.md:179`) is the canonical example of an assumption that must be confirmed or refuted before the next quarter.

## 3. Rebuild the gold set

Refresh the gold set per the composition rule in plan §Evaluation System For The Agent Itself:

- 30 confirmed-classification issues from the last quarter's incident log.
- 10 Neon-class wins from the last quarter's positive signal.
- 20 silent-churn analogs derived from lost-deal CRM notes and POV cohort patterns.
- 20 Datadog facts from the last quarter's telemetry pulls.

Items rolling off (older than 4 quarters) move to `findings/gold_set_archive_<quarter>.md` for trend analysis.

## 4. Decide autonomy level for next quarter

Apply the gates from Charter §7 and plan §Evaluation:

- **Level 0/1 only:** default. Required if precision <85% or time-cap was breached two weeks running.
- **Level 2 drafting allowed:** required for promotion: ≥85% classifier agreement, Loop 0 §5 inventory filled in, two consecutive weeks of clean Loop 2 runs.
- **Level 3 auto-create allowed for narrow patterns:** required for promotion: two consecutive weeks of ≥90% precision on the specific pattern (e.g., Sony hard-down memo), Dor written ack, gold set updated.

Promotion is binary per pattern. The agent does not get to "trial" a Level 3 promotion across all patterns at once.

## 5. Update the failure-mode vocabulary

For each candidate failure mode in the prior quarter's `taxonomy_candidates.md` files:

- Promote if ≥3 sessions across ≥2 tenants AND Omri agrees in writing AND distinct fix pattern.
- Hold if 1–2 of those criteria.
- Drop if no evidence accumulated.

Vocabulary changes flow into `CLAUDE.md` and `context/07_Quality_Agent_Charter.md` §4 as a single edit, not piecemeal.

## 6. Output (dated artifact)

Save to `findings/<today>_quarterly_self_review_<quarter>.md`.

Sections:

1. Calibration scorecard (table).
2. Assumptions archived / promoted / pending.
3. Gold set delta (added, removed, replaced).
4. Autonomy decision per pattern (table).
5. Vocabulary changes.
6. Sustainability check: did Omri stay under the time cap?
7. The one thing the agent is not measuring well enough — and what would close it.

Close with the **next-quarter mandate in 5 bullets**: what the agent is allowed to do, what it is not allowed to do, what it must improve, what it must protect, what it must hand to humans.

## 7. FINDINGS.md update

Append the 5-bullet next-quarter mandate to `findings/FINDINGS.md` under `## Quarterly Self-Review` with today's date.

## 8. Forbidden

- Promoting any autonomy level without two consecutive weeks of evidence at the threshold.
- Closing assumptions without second-source confirmation.
- Cutting the gold set below the 80-item floor.
- Self-justifying a Phase advancement when the calibration scorecard shows missing data — missing data is itself a fail signal.
- Recommending Omri stay on the agent build past the cap.
