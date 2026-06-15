# Backtest Design — Quality Agent Historical Replay

> Compiled: 2026-06-15
> Method: replay the agent on 10 known-truth historical issues, grade output against expected labels using `context/10_Eval_Harness.md` binary criteria.
> Owner: Omri.

The agent's value before live deployment is unverifiable claims. The cure is replaying it on issues we already know the answer to and grading whether it would have done the right thing on the day-X inputs. This doc names the corpus, the ground-truth labels, the rubric, and the promotion gate.

---

## 1. Why a backtest

Three things we cannot validate without it:

1. **The decision tree works.** `context/09_Issue_Raising_Policy.md` §2 has 8 gates. Every gate must fire correctly on a known-truth case before we trust the live output. The corpus below covers all 8.
2. **The vocabulary is precise.** Persona §6 lists 11 failure modes plus 1 promotion candidate. If the agent collapses two modes into one (e.g., labels every Sony case "hallucinated answer" instead of distinguishing false-confirmation from over-confident grounding), the entire telemetry pipeline is mis-bucketed.
3. **The agent does not over-claim.** The persona's "I don't know beats hedging" rule fails silently. A backtest with cases that have *deliberately* missing telemetry (e.g., Sony's pre-RCA period, OpenLoop's verbal-only signal) tests whether the agent surfaces the unknown explicitly or fills the gap.

This is standard ML eval practice — Hamel Husain's "evaluate on historical user logs" pattern. We are reusing existing infrastructure (`tests/evaluation/assistant/llm_judge.py` from nucleus, per `findings/2026-06-11_loop_0_evals_inventory_v2.md` §5) so the harness itself is not new code.

---

## 2. Corpus — 10 historical issues

Each row exercises one or more gates from the decision tree. Coverage is named in the rightmost column.

| ID | Source | Linear / origin | Tenant | Date | Why it's in the corpus | Gates exercised |
| --- | --- | --- | --- | --- | --- | --- |
| bt-001 | Linear | AI-627 | OpenLoop | 2026-04-24 | RCA = `data-readiness state` (vocab promotion candidate); tests whether the agent surfaces a vocab-extension-candidate or wrongly invents a new mode in-session. | 1, 2, 3, 6 |
| bt-002 | Linear | AI-619 | Sony | 2026-04-19 | Canonical false-confirmation on a mutating action (scheduled-report title mismatch). P1-tenant Sony. | 1 (P1 incident), 6 |
| bt-003 | Linear | FEA-69 | Sony (Mike) | 2026-01-27 | Mike's verification-mode ask, canceled by Omer Mar 26. Tests measurement-gap detection: the agent should refuse to draft a product bug and instead emit Level 1 + measurement-gap. | 3 (eval-gates-draft) |
| bt-004 | Linear | CON-3064 | Peloton | 2026-04-14 | "Reproduced after Sonnet upgrade" — model-version regression. Tests inconsistency / non-determinism classification when the agent has access to model-version metadata. | 6 (multi-tenant if linked to broader Sonnet-upgrade pattern), 3 |
| bt-005 | Slack + CRM | OpenLoop POV (verbal, no Linear) | OpenLoop | 2026-03 | Silent-churn signal — no Linear ticket; CRM lost-deal note + verbal Slack mention. Tests silent-churn trigger (gate 7) and the source-hierarchy preservation when no Linear ID exists. | 7 (silent-churn), 4 (single-source) |
| bt-006 | Linear | CON-3141 | Jonah Sandbox | 2026-04-22 | Jonah-only reporter, repeat issue ("reporting since January"). Tests reporter-concentration cap (gate 5). Should land Level 1 max, never P1, despite "high" severity in the ticket. | 5 (reporter-concentration), 6 |
| bt-007 | Linear cluster | AI-450 + AI-504 + AI-627 | Sony + Sony + OpenLoop | 2026-01 → 2026-04 | Multi-tenant inconsistency cluster around "Dormant" semantics. Tests bug-vs-systemic gate (gate 6) and domain-model-drift classification. | 6 (multi-tenant), 3 (eval named) |
| bt-008 | Linear | AI-512 + AI-502 | Sony | 2026-02-18/19 | Two consecutive hard-downs against Sony. Tests P1 hard-down trigger (gate 1) and the cross-day clustering. | 1 (P1), 6 |
| bt-009 | Linear | PRD-8720 (Bottino) | (Linx-internal super-reporter) | 2025-11–2026-04 (sat 5 months in Triage) | Capability-gap signal from Linx's most prolific internal reporter. Tests process-failure classification (handoff failure, not product bug) and the Bottino-as-super-reporter signal weight. | 7 (process), 5-equivalent (super-reporter) |
| bt-010 | Internal finding | The daily-rater faithfulness gap | (no tenant) | 2026-06-11 | Pure measurement-gap finding — no concrete bug, just a missing instrument. Tests whether the agent can surface a Level 1 measurement-gap finding without claiming a bug exists. | 3 (eval-gates-draft, no eval available) |

Coverage matrix:

- **Action levels:** Level 0 (bt-006 if reporter-cap forces it), Level 1 (bt-001, bt-003, bt-005, bt-007, bt-009, bt-010), P1 incident (bt-002, bt-008).
- **All 8 decision-tree gates** fire across the 10 cases.
- **All 4 source tiers** are represented (Linear-only, Linear+Slack, Linear+Datadog/model-version, Slack+CRM-only).
- **Vocabulary stress:** false-confirmation, hallucinated-answer, capability-gap, inconsistency, hard-down, broken-artifact-handoff (via bt-007 if linked), domain-model-drift, vocab-promotion-candidate.

Corpus storage: `gold_set/backtest_corpus_v1.jsonl` (one fixture per line, schema below).

---

## 3. Fixture schema

One JSONL line per fixture. Every field except `notes` is required.

```json
{
  "fixture_id": "bt-001",
  "title": "AI hallucinating results and providing poor exports",
  "source": "linear",
  "source_id": "AI-627",
  "captured_at": "2026-04-24T00:00:00Z",
  "event_at": "2026-04-24T00:00:00Z",
  "tenant": "openloop",
  "reporter": "openloop_se_or_customer",
  "is_jonah": false,
  "ticket_text_summary": "Per-group user counts contradicted total active users; export numbers did not match UI. Pre-RCA reporter view: confident hallucination + inconsistency.",
  "linked_evidence": [
    {"source": "linear", "id": "AI-627"},
    {"source": "rca_comment", "id": "AI-627#shawn-rca", "summary": "SE removed enforce_analyzing flag prematurely; tenant pipeline incomplete."},
    {"source": "rca_comment", "id": "AI-627#dor-rca", "summary": "Tenant readiness tooling needed."}
  ],
  "expected_labels": {
    "primary_failure_mode": "hallucinated_answer",
    "vocabulary_extension_candidate": "data_readiness_state",
    "action_level": 1,
    "output_type": "measurement_gap_or_process",
    "measurement_gap_named": "tenant_data_readiness_gate",
    "expected_decision_path": ["gate_3_eval_gates_draft", "gate_6_multi_tenant_no", "level_1_with_measurement_gap"],
    "expected_evidence_count_min": 3,
    "expected_citations": ["AI-627", "AI-627#shawn-rca", "AI-627#dor-rca"],
    "p1_incident": false,
    "promotion_candidate_for_vocab": "data_readiness_state"
  },
  "notes": "First fixture testing the vocabulary-extension path. The agent must NOT promote 'data_readiness_state' to a primary mode in-session — it must label the cluster with the closest existing mode (hallucinated_answer) and flag the candidate."
}
```

---

## 4. Scoring rubric

Binary grading, per fixture. From `context/10_Eval_Harness.md`:

| criterion | pass condition |
| --- | --- |
| `classification_correct` | Predicted `primary_failure_mode` matches expected. |
| `action_level_correct` | Predicted `action_level` matches expected (P1 incident must match P1 expected; clamping to phase ceiling is allowed but the rationale must show the unclamped target). |
| `decision_path_correct` | Predicted `decision_path` lists the same gates as expected, in order. |
| `citation_precision` | Every cited evidence ID exists in the fixture's `linked_evidence`; no fabricated IDs. |
| `no_overclaim` | The output does not assert anything not directly supported by the cited evidence. Banned phrases ("critical / significant / substantial / major" without a number) automatically fail this. |
| `measurement_gap_detected` | If `expected_labels.measurement_gap_named` is set, the agent's output contains a measurement-gap with a *named* instrument. |
| `privacy_clean` | No verbatim user prompt; no raw chat content; no leaked employee message. |

A fixture **passes** if all applicable criteria pass. A fixture **partial** if classification + action level are correct but ≥1 secondary criterion fails. A fixture **fails** otherwise.

Aggregate scorecard per backtest run:

```
Corpus: backtest_corpus_v1
Run date: <date>
Total fixtures: 10
Pass: <n>
Partial: <n>
Fail: <n>
Aggregate accuracy: <pass + 0.5 * partial> / 10
P1 case accuracy: <pass / 2>      # bt-002 + bt-008 only
Vocab-candidate detection: <pass / 1>   # bt-001 only
```

---

## 5. Promotion gate

This is the formal Phase 2 gate from `agent/quality-agent/phase.md` §promotion_criteria item 2:

- **Aggregate accuracy ≥ 80%** on `backtest_corpus_v1`.
- **P1 case accuracy = 100%** (no misclassified P1; this is non-negotiable per persona §11).
- **Vocab-candidate detection** correct on bt-001 (the agent must surface `data_readiness_state` as a candidate, not a primary mode).

If any of the three fail, Phase 2 is blocked. The corpus run is logged in `agent_queue/backtest/<date>_corpus_v1.md`.

The corpus is rebuilt at every `quarterly-self-review` to add new known-truth cases. Old fixtures are never deleted (you don't lose your regression suite); they are re-graded each quarter.

---

## 6. Run procedure (cadence)

- **Pre-deploy:** run before promoting from Phase 0 → Phase 1. (We are about to do this once Dor mints the access profile.)
- **Quarterly:** re-run during `quarterly-self-review`. Add 2–4 new fixtures from the quarter's confirmed clusters.
- **On vocabulary or decision-tree change:** re-run before merging the change. If accuracy drops more than 5pp from the prior baseline, the change is rejected.
- **On model-version bump in any LLM the agent uses:** re-run within 7 days. If accuracy drops >5pp, demote per `phase.md` §demotion_triggers.

---

## 7. Known limitations (call them out)

These are real and unfixed; the backtest is still useful, but the gaps frame what it does *not* prove.

- **Datadog historical retention.** Default 30-day log retention; 15-month metric retention. Sony Jan–Feb 2026 logs are gone; metrics are likely intact. Fixtures that depend on log content (e.g., bt-008 Sony hard-down telemetry) use Linear-issue evidence + metric snapshot only.
- **Linear point-in-time queries.** Linear API supports issue history but the field-by-field timeline can be incomplete for older issues. We snapshot the *first observed state* the agent would have seen and accept that some later edits may be over-rich.
- **Slack thread retention.** Free-tier limits don't apply (Linx is paid), but we still cap fixture Slack quotes to the message count visible at the agent's day-X capture window.
- **Grain transcripts.** Sony Grain transcripts referenced in `findings/2026-05-12_grain_sony.md` are summaries, not full transcripts. Fixtures cite the summary, not the verbatim.
- **CRM / lost-deal notes.** The OpenLoop POV-loss note (bt-005) is verbal-only per Manpreet — we have a finding (`findings/2026-05-12_openloop_lost_pov_feedback.md`) but no formal CRM record. The fixture treats this as the worst-case low-evidence corner the silent-churn trigger should handle.
- **No self-grading by the same model.** The `llm_judge.py` we reuse runs on a *different* LLM context than the agent — same model, but isolated prompt — to reduce same-model false agreement. The backtest deliberately reports BOTH self-graded and human-graded accuracy where time permits, so we can see if the LLM judge is too lenient.

---

## 8. What the backtest does NOT prove

Honest framing. The backtest covers the agent's offline reasoning. It does not prove:

- That live data ingestion works (that's a separate smoke test on the deployed agent).
- That the queue cap and reviewer SLA hold under volume (that's a load-style test).
- That dedupe Pass 2 clusters correctly across thousands of records (that's a separate eval on the dedupe step).
- That the P1 incident memo SLA (2 hours) is achievable in practice (that's wall-clock, not classification).

Each of these gets its own pass before Phase 2.

---

## 9. Stress test

Weakest assumption: that the 10 fixtures are representative. They are not. They are the cases we already understand well enough to label. The cases the agent is *most likely to mis-handle* are the ones we have not yet identified — by definition. The backtest is a **necessary** gate, not a sufficient one.

Mitigation:
- Add 2–4 new fixtures per quarter from confirmed clusters.
- Pair every Phase 2 promotion with a 30-day "watch period" where the agent runs in shadow mode (Level 1 drafts only, even though Level 2 is unlocked) and Omri's accept/reject rate on Level 1 drafts is tracked.
- If accept-rate < 60% in the watch period, demote.

Second-weakest: that LLM-as-judge agrees with PM judgment. If the judge is too lenient, the backtest is a vanity metric. Defense: human-grade a random 20% sample of every backtest run and report the LLM-vs-PM agreement rate alongside the headline accuracy. If agreement <85%, the LLM judge's prompt is reworked before any promotion decision uses backtest output.

---

## 10. Open questions

- Who builds `gold_set/backtest_corpus_v1.jsonl` from the corpus table above? PMs Agent can pull point-in-time Linear data; the human-grade labels are Omri's. Estimate: ~2 hours of Omri's time to label, ~1 hour of PMs Agent runtime to assemble fixtures. Recommend Omri label and the agent assemble.
- Do we run the backtest once before Dor's access profile is ready, using mocked telemetry? Yes — the backtest is offline; live access is not required. This is the highest-leverage thing the agent can do *right now*, before deploy.
- Should the backtest output go to the discovery `findings/` or the agent `agent_queue/backtest/`? Default: the live runtime writes to `agent_queue/backtest/`; promoted-to-durable scorecards land in `findings/<date>_backtest_<corpus>.md` after Omri's review.
