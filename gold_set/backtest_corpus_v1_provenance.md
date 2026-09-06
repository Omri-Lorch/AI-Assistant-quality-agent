# Backtest Corpus v1 — Label Provenance

> Compiled: 2026-06-15
> Corpus: `gold_set/backtest_corpus_v1.jsonl` (10 fixtures, schema-validated)
> Authored by: Quality Agent (autonomous), spot-check pending Omri.
> Method: every `expected_label` value is derived from an **already-existing** human-labeled artifact in this repo. No fresh judgment was invented for this corpus — only mechanical translation from prior findings into the JSONL schema.

The agent did not label fresh. It transcribed labels Omri (and the Linear sweep + gold set + dated findings) had already produced into the fixture schema. This document maps every label back to its source so spot-checking is a 10-minute scan, not a 2-hour re-label.

---

## Coverage check (against `findings/2026-06-15_backtest_design.md` §2)

| design requirement | corpus coverage |
| --- | --- |
| 10 fixtures | 10 ✓ |
| All 8 decision-tree gates exercised | gates 1–7 explicit; gate 8 (phase ceiling) implicit on every clamped fixture ✓ |
| Action levels 0 / 1 / p1_incident | bt-002 + bt-008 = p1_incident; bt-001/003/004/005/006/007/009/010 = Level 1; no Level 0 fixture (covered by bt-006 if reporter-cap forced Level 0, but the gold set says Level 1) |
| Vocabulary stress (false-confirmation, hallucinated, capability-gap, inconsistency, hard-down, broken-artifact-handoff, domain-model-drift, vocab-promotion-candidate) | all represented ✓ |
| Source tiers (Linear-only, Linear+Slack, Linear+Datadog, Slack+CRM-only, internal finding) | all represented ✓ |

---

## Per-fixture provenance

Every `expected_labels.primary_failure_mode` and `action_level` traces to one of:
- `findings/linear_sweep.md` row (Omri's classification, May 2026)
- `findings/2026-05-24_gold_set.md` Bucket 1 row (Omri's gold label, May 2026)
- `findings/2026-05-12_openloop_lost_pov_feedback.md` (whole-document human label)
- `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md` (whole-document human label)
- `CLAUDE.md` key facts block (Omri's project-level facts)

| fixture | primary_failure_mode | action_level | source artifact | row / line |
| --- | --- | --- | --- | --- |
| bt-001 | hallucinated_answer (+ vocab-candidate `data_readiness_state`) | 1 | linear_sweep.md row 24 + gold_set Bucket 1 #13 + openloop_lost_pov_feedback.md §RCA | linear_sweep.md:62 / gold_set:39 |
| bt-002 | false_confirmation | p1_incident | linear_sweep.md row 4 + gold_set Bucket 1 #1 | linear_sweep.md:42 / gold_set:27 |
| bt-003 | capability_gap (+ measurement_gap) | 1 | linear_sweep.md §6 hygiene-gap "FEA-69 cancellation" | linear_sweep.md:103, 259-268 |
| bt-004 | hallucinated_answer (+ inconsistency, model-version regression) | 1 (clamped from 2) | linear_sweep.md row 41 + gold_set Bucket 1 #14 + datadog_pass1.md model-version gap | linear_sweep.md:79 / gold_set:40 / datadog_pass1.md:48 |
| bt-005 | capability_gap (+ silent_churn) | 1 | openloop_lost_pov_feedback.md (entire document is the human-labeled artifact) + gold_set Bucket 3 derivative rows | openloop_lost_pov_feedback.md:1-132 / gold_set:93-104 |
| bt-006 | false_confirmation | 1 (Jonah-only cap) | linear_sweep.md row 36 + gold_set Bucket 1 #5 | linear_sweep.md:74 / gold_set:31 |
| bt-007 | inconsistency_non_determinism (+ vocab-candidate `domain_model_drift`) | 1 (clamped from 2) | linear_sweep.md rows 10/11/24 + linear_sweep.md §5 fourth-mode flag + gold_set Bucket 1 #20/#21/#13 | linear_sweep.md:49, 50, 62, 239-243 |
| bt-008 | hard_down_latency_collapse | p1_incident | linear_sweep.md rows 56/57 + gold_set Bucket 1 #28 | linear_sweep.md:96, 97 / gold_set:54 |
| bt-009 | capability_gap (+ broken_artifact_handoff) | 1 | CLAUDE.md key facts block ("PRD-8720 sat in Triage 5 months") + linear_sweep.md §6 hygiene-gap "Slack-led debugging" | CLAUDE.md project-rules / linear_sweep.md:283-294 |
| bt-010 | capability_gap (+ measurement_gap) | 1 | 2026-06-11_satisfaction_rubric_faithfulness_gap.md (entire document is the human-labeled artifact) | 2026-06-11_satisfaction_rubric_faithfulness_gap.md (whole) |

---

## Confidence per fixture

Confidence is recorded inline in each fixture's top-level `confidence` field. The aggregate:

- **9 fixtures: `high`** — labels are explicit in `linear_sweep.md` + `gold_set.md` Bucket 1 OR in dated findings. The agent transcribed; it did not interpolate.
- **1 fixture: `low` — bt-009.** PRD-8720 is referenced in `CLAUDE.md` key facts but does **not** appear in `linear_sweep.md`'s 62-issue table. The classification `capability_gap` for a process-failure case is an authorial choice. **Spot-check requested.**

---

## What needs Omri's spot-check

Three things, in priority order. Estimated total time: **5–10 minutes**.

### 1. bt-009 primary_failure_mode (≈3 min)

The fixture treats Bottino's PRD-8720 sitting 5 months in Triage as a `capability_gap` (process-side: the system can't surface stalled super-reporter filings). Two alternatives I considered:

- **Alternative A — `broken_artifact_handoff`.** The handoff between super-reporter and triage system is the failure surface. Argues the failure mode is about the handoff, not the underlying capability.
- **Alternative B — vocabulary-extension-candidate `triage_aging` or `internal_handoff_failure`.** Promote a new mode covering "Linx-internal reporter, ticket aged >N days without triage action." Would test the vocab-extension path twice in the corpus (currently only bt-001 tests it).

Pick one of these three (capability_gap / broken_artifact_handoff / vocab-extension) and I update the fixture in-place.

### 2. bt-006 reporter-cap interpretation (≈2 min)

The fixture says: even though the failure mode is `false_confirmation` (which usually escalates), `gate_5_jonah_sole_reporter_cap` clamps to Level 1. Confirm this is the correct gate behavior. The alternative read is: false-confirmation on a mutating action *should* still trigger the P1 path even when the reporter is Jonah, because the failure mode is the most damaging one in the vocabulary. Today the persona's gate 5 doesn't have an explicit "Jonah AND mutating-action" carve-out — the cap holds. Confirm or flag.

### 3. bt-005 P1 status (≈2 min)

OpenLoop is not in the P1-tenant list (Sony / Crunchyroll / explicitly-named per `phase.md`). So bt-005 stays Level 1 (silent-churn). But the fact that OpenLoop *churned* is arguably worse than a P1 incident — the customer left. Confirm this lives outside the P1 path (it's a post-hoc lost-deal signal, not a real-time incident) or flag for promotion to a new "lost-deal P1" path. Today: stays Level 1.

---

## What I did NOT do

- Build new RCA narratives. Every fixture's `ticket_text_summary` is a paraphrase of existing artifact content.
- Invent vocabulary. The two vocab-extension candidates flagged (`data_readiness_state`, `domain_model_drift`) are exactly the ones already named in the persona §6 promotion-candidate list and in `linear_sweep.md` §5.
- Fabricate evidence. Every `expected_citations` entry resolves to a real artifact in this repo (or to `CLAUDE.md` for bt-009).
- Promote any vocabulary candidate to a primary mode. Both `data_readiness_state` and `domain_model_drift` are flagged as candidates per the persona's vocabulary-extension path.

---

## Open question for the next iteration

The corpus tests the agent's **classification + decision-tree** path. It does **not** test:

- **Real-time deduplication.** The Pass 1 + Pass 2 dedupe in `context/08_Evidence_Pipeline.md` §4 is not exercised — every fixture is a single cluster handed to the agent.
- **Volume-under-load.** A second corpus type ("noise corpus": 100 unrelated tickets fed in one run) would test whether the agent silently drops signals under volume.
- **Privacy on synthetic content.** Every fixture is real; no synthetic user prompts are fed in to test the privacy filter directly.

These are second-order eval suites for Q3+, not v1. Recording here so we don't claim the v1 backtest covers more than it does.
