# Loop 0 §5 — Existing Evals Inventory (Empirically Filled)

> Date: 2026-06-11
> Owner: Omri
> Supersedes: `findings/2026-05-24_loop_0_eval_inventory.md` §5 default assumption
> Source: PMs Agent inspection of nucleus repo, 2026-06-11 (Tasks A, B, G + orchestrator + topic classifier extension)
> Status: empirically grounded. Two questions still open (marked TBD). Phase 2 unblocked.

---

## What this tells us

- The default worst-case assumption ("agent owns all 10 concepts") is wrong. Linx has a real eval framework at `nucleus/segments/backend/ai_assistant_service/tests/evaluation/` covering ~15 evaluators across query extraction, schema selection, schedule report, export, multi-app classification, plus a production LLM judge in `investigation_agent/judge/judge.py` and a daily satisfaction rater.
- No nightly LLM regression CI exists. The eval suite runs on demand only. The Sonnet upgrade Dec 10 (CON-3064) shipped without any automated regression test against fixtures. Same for any future model bump.
- The "daily evals" Niv referenced is `util_run-ai-assistant-execution-analysis.yml` (cron 0 0 * * *) — an offline sentiment analyzer, not a regression eval. See `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md` for the rubric problem.
- Concept coverage estimate: 3 of 10 concepts have plausible existing eval coverage; 7 of 10 are not covered. Phase 2 gold-set delta is the 7 uncovered concepts plus the false-confirmation faithfulness gap.
- Two follow-up questions are deferred to a future Phase 2 sprint, not blocking: which specific evaluators map to concepts 1, 3, 7 (Prompt E), and what `investigation_agent/judge/judge.py` actually verifies (Prompt F). Best-effort estimates below.

---

## §5 The 10 candidate domain concepts — coverage table

| # | Concept | Coverage | Where results live | Cadence | Owner | Gold-set role |
|---|---|---|---|---|---|---|
| 1 | Dormant NHI threshold | Partial | `common/tests/evaluations/nhi_classifier_evaluator.py` + `evaluate_non_human_custom_dataset.py`; Datadog dashboard `g9b-qme-3sx` ("NHI Classifier - monitor + eval") | On demand (no scheduled run) | No CODEOWNERS named | Confirm via Prompt E whether dormancy threshold is in fixtures; otherwise agent owns concept-level eval |
| 2 | `updated_at` / `last_updated` field semantics | Not covered | None found | n/a | n/a | Agent owns gold set |
| 3 | Permissions vs. roles vs. groups (counting) | Partial | `nucleus/segments/backend/access_management_service/tests/evaluations/access_request_recommendation_evaluator.py` plausibly covers; `graph_analyzer/tests/ai_evaluations/access_privilege_level/` is adjacent | On demand | No CODEOWNERS named | Confirm scope via Prompt E; likely partial fixture coverage, no domain-concept assertion |
| 4 | Dormancy semantics for human identities | Not covered (NHI suite is non-human only) | None found | n/a | n/a | Agent owns gold set |
| 5 | Filter availability per surface | Not covered | None found | n/a | n/a | Agent owns gold set |
| 6 | Integration coverage (Sage People, less common integrations) | Not covered | None found | n/a | n/a | Agent owns gold set |
| 7 | Cross-system query semantics (Okta ↔ ServiceNow) | Partial (likely) | `nucleus/segments/backend/ai_assistant_service/tests/evaluation/assistant/arango_direct_evaluator/arango_direct_evaluator.py` covers Arango query correctness; cross-system join semantics specifically: TBD | On demand | No CODEOWNERS named | Agent owns gold set on cross-system join until Prompt E confirms otherwise |
| 8 | Capability awareness boundary (assistant's self-model of what it can do) | Not covered | None found; `tests/evaluation/multi_app_classification/` is the closest but tests classification not capability claims | n/a | n/a | Agent owns gold set |
| 9 | Data readiness state (immature pipeline data, OpenLoop RCA) | Not covered | None found | n/a | n/a | Agent owns gold set; Shawn named as corrective owner per `findings/FINDINGS.md` |
| 10 | Action verification (false confirmation, Sony's failure) | Effectively not covered | `tests/evaluation/schedule_report/tool_execution_selector_evaluator.py` tests *tool selection*, not backend-execution verification. Daily satisfaction rater scores helpfulness, not faithfulness (see `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md`) | On demand (selector); daily (rater, but rubric-blind) | No CODEOWNERS named | Agent owns gold set; this is the Q2 P0 surface |

**Coverage tally:** 3 concepts partial, 7 not covered (effective). The gold-set delta the agent owns: concepts 2, 4, 5, 6, 8, 9, 10 in full; concepts 1, 3, 7 as concept-level extension on top of existing fixture coverage.

---

## §6 Default assumption — replaced

The May 24 inventory's §6 said:

> *Default assumption pending inspection: the agent owns the gold set for all 10 concepts as the gold-set delta.*

That was conservative and is now wrong. Replaced with:

**Default assumption (June 11, post-inspection):** existing eval infrastructure covers ~30% of the 10 concepts at the fixture level, but no infrastructure runs evals on a regression schedule (no nightly, no model-bump trigger). The agent's gold-set delta is 7 concepts in full plus an integration layer with the existing `eval_runner_base.py` framework for the 3 partial-coverage concepts.

---

## §7 New findings the inventory surfaced

These are not in the May 24 §3 list; they are additional artifacts the inspection produced that change the agent's plan.

1. **Production LLM judge** — `nucleus/segments/backend/ai_assistant_service/src/investigation_agent/judge/judge.py`. In product code, not test code. Likely powers the "Investigation Quality KPIs" Datadog dashboard (`fcn-9ad-3sw`). Function and metric emission are TBD pending Prompt F. The agent integrates with this rather than rebuilding judge infrastructure.
2. **Topic classifier** — `tools/scripts/ai_assistant_analyzer/conversation_topic_classifier.py`. Closed-list 9-topic LLM classifier (Access Graph Investigation, Documentation Retrieval, Custom Issue Generation, Access Profile Creation, JIT Policy Creation, Spreadsheet Processing, Save Query, Schedule Report, Other). Turn-level grouping with certainty scores. The agent uses this to route evidence records to the correct evaluator surface.
3. **Daily satisfaction rater** — `tools/scripts/ai_assistant_analyzer/conversation_sentiment_rater.py`. The structural measurement gap is documented in `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md`. The rater outputs are useful intake (sentiment by tenant by topic) but cannot be used as ground truth for false confirmation.
4. **Tenant exclude-list in prod analyzer:** `linx, nickel__test_tenant, test_tenant_prod, jonah_sandbox`. Combined with the `linx` substring user-id filter, this drops ~45% of known issue volume from any Datadog satisfaction signal. Documented in `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md` §4.
5. **Sony 0-entries explanation:** the analyzer reads from Arango `ai_assistant_sessions` per tenant on a 24h rolling window. Sony's 180-day zero may simply mean Sony users haven't created a chat session in any 24h window during that period. A 30-second Arango query (`db.ai_assistant_sessions.aggregate([{ $count: "n" }])` against Sony's tenant DB) settles "no usage" vs "silent skip" vs "filter dropping data." Until that runs, the prior Datadog Pass 1 framing ("Sony invisible to satisfaction analyzer") is overstated.

---

## §8 Outstanding questions (deferred, not blocking)

| Q | What it would resolve | Effort | Defer to |
|---|---|---|---|
| Prompt E | Map each evaluator file to one or more of the 10 concepts; confirm partial-coverage estimates for concepts 1, 3, 7 | 30 min PMs Agent | First Phase 2 sprint week |
| Prompt F | Read `investigation_agent/judge/judge.py`; identify what it verifies, whether it emits a metric, and whether it's the source of the "verification pass rate" KPI | 20 min PMs Agent | Same sprint |
| Datadog UI click on `5d8-ncz-wzb` | Settle whether the verification pass rate KPI is metric-based (filtered) or log-facet-based (unfiltered) | 30 sec Omri | This week |
| Sony Arango query | Settle "Sony 180-day zero is no-usage vs silent-skip" | 30 sec PMs Agent or Omri | This week |

None gate Phase 2 launch. They sharpen the gold-set composition during Phase 2's first weekly cycle.

---

## §9 Cluster and dedupe (binding before any count)

Per `context/08_Evidence_Pipeline.md` §4 and `context/07_Quality_Agent_Charter.md` §9:

This inventory is one investigation (not a cluster). The five new findings in §7 are evidence records under that investigation, source-of-record `findings/2026-06-11_loop_0_evals_inventory_v2.md`. They are not separate Linear-eligible issues; they collectively support one finding (this artifact).

---

## §10 Stress test

Weakest assumption: that the 10 candidate concepts are the right granularity. The existing eval framework is organized by data-shape category (Resources, Accounts, Humans, Groups, Roles, Applications, NHI, Issues per Task B) and by flow (schedule report, export, query extraction). My 10 concepts are organized by failure pattern. The two organizations don't align cleanly. Post-Phase 2, a re-shape may be warranted; for now, the gold set stays concept-organized so it remains adversarial relative to the existing evals.

Second weakest: that "no model-bump CI trigger" is a Linx-engineering ask, not an agent-build ask. It is — but the agent's job is to surface this as a Level 1 finding when a model deploy lands without an eval pass. The first time CON-3064-class regression appears post-deploy with no pre-deploy eval signal, that's the agent's evidence record.

Third weakest: `g9b-qme-3sx` ("NHI Classifier — monitor + eval") proves the architecture pattern works for one classifier but doesn't prove it generalizes. Replicating it for the AI Assistant requires an eval surface to point at; the gold set is that surface, but the dashboard side is engineering work. Not blocking; flagged.
