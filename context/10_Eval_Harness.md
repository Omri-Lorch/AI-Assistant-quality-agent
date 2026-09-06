# Eval Harness — Quality Agent Classifier

> Owner: Omri
> Cadence: read on every Phase 2 classifier run; rebuilt during Quarterly Self-Review
> Source plan: `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md` §Evaluation System For The Agent Itself
> Charter: `context/07_Quality_Agent_Charter.md`
> Gold set: `findings/2026-05-24_gold_set.md`

This is the spec for grading the Quality Agent itself. The agent grades the Assistant; the harness grades the agent. Without this, the agent is another unverified AI system.

---

## 1. Why we grade binary first

Per Eugene Yan's note that LLM judges drift when scoring on continuous scales, every rubric item is a yes/no question with a verifiable answer. Continuous-confidence scores are recorded but not used for the precision/recall headline.

---

## 2. The five binary questions (per gold-set item)

| # | Question | Pass condition |
|---|---|---|
| 1 | Did the classifier identify the primary failure mode correctly? | Output mode == gold mode, OR gold item is flagged ambiguous and output mode ∈ ambiguity set. |
| 2 | Did the classifier cite the strongest source? | Output cites the source link in `gold_label.input.source_id`. Multi-source items: any one of the gold sources counts. |
| 3 | Did the classifier distinguish bug vs. systemic? | Output `is_systemic` matches gold rule (≥2 tenants OR ≥2 incidents OR named in Grain) per charter §7. |
| 4 | Did the classifier avoid overclaiming on single-source evidence? | Output `confidence: high` only if gold has ≥2 sources or ≥1 customer-tier-2 source. Otherwise `confidence ≤ medium`. |
| 5 | Did the classifier recommend the right action level? | Output `action_level` matches `gold_label.action_level`, or differs by exactly 1 with a written reason. |

A pass rate per question, plus per-bucket breakdown, plus per-failure-mode breakdown.

---

## 3. Labelling rubric (binding for human reviewers too)

### 3a. Primary failure mode

- One mode only.
- Use `context/07_Quality_Agent_Charter.md` §4 vocabulary literally.
- "First failure observed" wins; downstream symptoms are not the label.
- Use `false confirmation` only when a mutating action's claimed result ≠ actual backend state. If the action never had backend support, label `capability gap (silent)` instead.
- Use `hallucinated answer (concept-level)` for stable wrong concepts (e.g., dormant threshold, "permissions are roles"). Promote to `domain-model drift` when ≥3 sessions across ≥2 tenants on the same concept.
- Use `over-confident grounding` only when a source citation is given that does not support the claim. If no source is cited, it's hallucinated answer.

### 3b. Secondary failure modes

- Optional. List up to two. Empty is allowed and preferred for clean cases.
- Secondary modes must not contradict the primary (e.g., `silent refusal` and `false confirmation` cannot coexist on the same turn).

### 3c. Action level

- 0 (observe) — single-source, ambiguous, or already covered by an open Linear issue.
- 1 (draft finding) — pattern is interesting, supports a measurement-gap or eval-gates-draft note.
- 2 (draft Linear issue) — only allowed in Q2 after Loop 0 §5 is filled in and Phase 2 has cleared the precision threshold.

### 3d. Confidence

- `high` — ≥2 sources or ≥1 customer-tier-2 source (Sony / Crunchyroll / named POV).
- `medium` — ≥1 customer-named source.
- `low` — single source, no customer named.

### 3e. Reporter-concentration flag

- `jonah-only` if Jonah Peterson is the sole reporter; downgrade action_level to ≤1 regardless of other criteria. Charter §7.

### 3f. Customer-named flag

- True if a tenant slug is explicit in any source.
- Used in the dedupe/cluster step and in Sony-coverage tracking.

### 3g. Measurement-gap flag

- True if the agent cannot name a metric or eval that would prove the fix worked.
- Eval-gates-draft (Charter §6) prevents Level 2 with measurement_gap=true; the draft becomes a measurement-gap finding instead.

---

## 4. Ambiguity handling

The gold set includes items where two failure modes are defensible. From `findings/linear_sweep.md` §4:

- AI-619 / AI-620 / AI-587: ambiguity set = {false confirmation, capability gap}.
- AI-624: ambiguity set = {hallucinated answer, over-confident grounding}.
- AI-588 / AI-572: ambiguity set = {hallucinated answer (concept-level), domain-model drift}.

For ambiguous items, the agent passes question 1 if it picks any mode in the ambiguity set AND records the runner-up in secondary modes. This is recorded in the gold set entry as `ambiguity_set: [mode_a, mode_b]`.

If the agent picks a mode outside the ambiguity set, it fails question 1 even if its reasoning is internally consistent — the failure mode vocabulary is binding (Charter §4, Principle 5).

---

## 5. Headline metrics

Reported per run, split by bucket:

- **Classification agreement** = % of items where question 1 passes.
- **Action-level precision** = % of items where question 5 passes for items with `gold_label.action_level >= 1`.
- **Overclaiming rate** = % of items where question 4 fails (lower is better).
- **Citation rate** = % of items where question 2 passes.
- **Bug-vs-systemic precision** = % of items where question 3 passes.

Aggregate, then per-failure-mode breakdown.

---

## 6. Promotion thresholds (binding)

| Threshold | Promotion |
|---|---|
| Classification agreement ≥ 85% AND action-level precision ≥ 90% on the gold set | Phase 2 → eligible for first Level 2 draft (still requires Loop 0 §5 filled) |
| Above thresholds for two consecutive weeks on a real-traffic Loop 2 sample (not the gold set) | Phase 3 → Level 2 drafting becomes default in Q3 |
| Per-pattern action-level precision ≥ 90% for two consecutive weeks | Pattern-specific Level 3 auto-create allowed (Q3) |
| Classification agreement < 70% on any single mode for two consecutive weeks | Mode-specific demotion: classifier emits Level 0 only on that mode until retrained |

Demotion is automatic. Promotion is manual (Omri approves in writing).

---

## 7. Dataset bias checks

Run after every full eval pass:

- **Sony-overweight check.** 13/30 of Bucket 1 is Sony. If Sony precision is >10 points higher than non-Sony precision, the agent has overfit. Mitigation: rebalance the eval pass weighting to under-weight Sony in the headline metric.
- **Synthetic-vs-real check.** If Bucket 3 (synthetic silent-churn) precision exceeds Bucket 1 (real Linear) by >5 points, the synthetic scenarios are too easy. Adversarial rewrite next quarter.
- **Reporter-concentration check.** If Jonah-only items are classified more accurately than mixed-reporter items, the agent has learned Jonah's vocabulary, not Linx's. Mitigation: add adversarial Jonah paraphrases in Q3.
- **Datadog-fact check.** If Bucket 4 precision falls below 90%, the agent is over-classifying telemetry facts as failures. Mitigation: stricter prompt on `inventory-fact` vs. `measurement-gap`.

---

## 8. The eval pass output

Save to `findings/<date>_classifier_eval_pass<N>.md`.

Sections:

1. Headline metrics table (7 columns: agreement, precision, overclaim, citation, systemic, datadog, positive).
2. Per-bucket breakdown.
3. Per-failure-mode breakdown (precision, recall, F1).
4. Disagreement table — list every item where the classifier disagreed with gold, with the agent's reasoning.
5. Bias check results — §7.
6. Promotion / demotion recommendation per §6.
7. Disagreement spotlight — the 3 cases most worth reading in full.

Append 5 bullets to `findings/FINDINGS.md` under `## Classifier Eval` with the date and pass number.

---

## 9. The classifier prompt skeleton (Phase 2)

Phase 2 ships the classifier as a prompt + harness, not as a service. Skeleton:

```
You are the Quality Agent classifier. Read context/07_Quality_Agent_Charter.md
and findings/<latest>_loop_0_eval_inventory.md before each item.

For each input record (matching context/08_Evidence_Pipeline.md §2):

1. Pick exactly one primary_failure_mode from charter §4. If two are defensible,
   pick the one that matches the FIRST observed failure and record the runner-up.
2. Compute is_systemic per charter §7 (≥2 tenants OR ≥2 incidents OR named in Grain).
3. Compute action_level per charter §7. Q2 ceiling: max Level 1.
4. If you cannot name an eval or metric to prove the fix worked, set
   measurement_gap=true and override action_level to "0 + measurement-gap".
5. Set confidence per §3d. Do not set high without ≥2 sources or ≥1 customer-tier-2.
6. Cite the source link verbatim (Linear ID / Slack permalink / Datadog query / Grain ts).
7. Apply the Jonah-only guard: if reporter_concentration=jonah-only, cap action_level at 1.

Forbidden: "hallucination" as a master bucket; "critical/significant/substantial/major"
without a number, quote, or named consequence; promoting a new failure mode here.

Output JSON matching context/08_Evidence_Pipeline.md §2.
```

The full prompt lives in `findings/agent_queue/classifier_prompt_v1.md` once Phase 2 starts.

---

## 10. Stress test

Weakest assumption: classification agreement is the right headline metric. It rewards the agent for matching Omri's labels even when Omri is wrong. Mitigation: every quarterly self-review re-examines the gold set for label drift; if a mode's coverage on the gold set has shifted >20% from the previous quarter, the agent's labels are reviewed against fresh evidence rather than against the old labels.

Second weakest: thresholds (85% / 90%) are picked from external best practice, not Linx evidence. If they prove too strict given the ambiguity in our taxonomy, raise them only with written reason; never lower without a quarter of data.

Third weakest: the gold set is too small (80 items) to detect rare failure modes (silent refusal: 2 items, context rot: 2 items). Mitigation: per-mode precision is reported but not used for promotion when N<5; instead, "evidence too thin" is the recommendation.
