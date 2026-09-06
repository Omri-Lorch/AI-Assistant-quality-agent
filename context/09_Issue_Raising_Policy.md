# Issue-Raising Policy — Quality Agent

> Owner: Omri
> Read on: every Loop 1 / Loop 2 run
> Source plan: `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md` §Issue-Raising Policy
> Charter: `context/07_Quality_Agent_Charter.md` §7 (binding parent)
> Pipeline: `context/08_Evidence_Pipeline.md`

This document specifies the four levels, the decision rules, the templates, and the deny-list. Charter §7 is the binding parent; this document elaborates without overriding.

---

## 1. The four levels

| Level | Action | Q2 status | Output landing |
|---|---|---|---|
| 0 | Observe only | Always allowed | `findings/agent_queue/raw/<date>.jsonl` |
| 1 | Draft finding (markdown, no Linear) | Default for the first month and the only level allowed in Q2 for systemic patterns | `findings/agent_queue/drafts/<date>_<failure_mode>_<tenant>.md` |
| 2 | Draft Linear issue for human approval | **Forbidden in Q2.** Q3 only after Phase 2 thresholds clear. | `findings/agent_queue/drafts/<date>_LEVEL2_<failure_mode>_<tenant>.md` |
| 3 | Auto-create Linear issue | **Forbidden in Q2.** Q3 only after two consecutive weeks ≥90% per-pattern precision. | `findings/agent_queue/auto_created/<date>_LEVEL3_<failure_mode>_<tenant>.md` |

P1 incident memos are a separate path (see §5) and are not Levels 0–3.

---

## 2. The decision tree (binding)

Run for every cluster after dedupe Pass 2 (`context/08_Evidence_Pipeline.md` §4):

```
1. Is the cluster a P1 hard-down or false-confirmation event on Sony / Crunchyroll / a P1 tenant?
   YES → Emit P1 incident memo per §5. Skip levels.
   NO  → continue.

2. Is the cluster `synthetic: true` (gold-set or test data)?
   YES → Level 0 always. Synthetic items never reach drafts in production.
   NO  → continue.

3. Did the cluster pass the eval-gates-draft check
   (i.e., is there a metric or eval that would prove a fix worked)?
   NO  → Level 1 with output type = "measurement-gap finding". Skip the rest.
   YES → continue.

4. Single-source AND no customer named?
   YES → Level 0. Record the cluster but do not draft.
   NO  → continue.

5. Reporter-concentration guard: is Jonah Peterson the SOLE supporting reporter?
   YES → Cap at Level 1. Do not advance to Level 2 even if other criteria pass.
   NO  → continue.

6. Bug-vs-systemic test (charter §7): does the cluster meet
   ≥2 tenants OR ≥2 incidents OR named in a Grain call?
   NO  → Level 0 with output type = "bug" (passes to engineering as standard bug; not the agent's territory).
   YES → continue.

7. Silent-churn trigger fired?
   - POV tenant (0–30 day cohort) with >2 sessions ended without resolution on the same topic, OR
   - CRM lost-deal note citing the Assistant.
   YES → Level 1 with output type = "capability-gap-or-process draft" (NOT a bug).
        In Q3 with thresholds met: Level 2 default. Never Level 3 in Q2.
   NO  → continue.

8. Loud-signal auto-create candidate met (charter §7 list)?
   - ≥3 ❌ sessions in 7 days on same inferred topic for a POV tenant
   - Mutating action with action_confirmed=false + assistant claims success
   - Sony/Crunchyroll/P1 hard-down or >1-min P95 latency breach
   - New domain-model drift regression on a covered top-10 concept eval
   - LLM Obs / model-version telemetry missing above threshold after deploy
   YES + Q2  → Level 1.
   YES + Q3 with two weeks ≥90% per-pattern precision  → Level 3 (auto-create).
   YES + Q3 below threshold → Level 2 (human approval).
   NO  → Level 1 if all prior gates passed; else Level 0.
```

The agent records the decision path in the draft output as a rationale block (§3 template). Reviewers must be able to retrace.

---

## 3. Output templates (binding)

### 3a. Level 0 — observe only

JSONL line in `findings/agent_queue/raw/<date>.jsonl` matching `context/08_Evidence_Pipeline.md` §2 schema. No additional file.

### 3b. Level 1 — draft finding

Markdown file at `findings/agent_queue/drafts/<date>_<failure_mode>_<tenant>.md`:

```markdown
# Draft Finding — <one-line headline>

> Date: <YYYY-MM-DD>
> Failure mode: <vocab>
> Tenant: <slug or "unknown">
> Confidence: <high | medium | low>
> Action level: 1
> Eval/metric mapping: <name or "measurement-gap">

## What happened
<2–4 sentences, evidence-first>

## Evidence
- <source>: <link>
- <source>: <link>

## Why this is not just a one-off bug
<one paragraph; cite the bug-vs-systemic test (≥2 tenants OR ≥2 incidents OR Grain mention)>

## What would prove a fix worked
<eval name + threshold; OR "measurement gap — no eval exists">

## Suspected owner
<eng | product | process | measurement>

## Decision path
<numbered list from §2 showing why this landed at Level 1>

## Stress test
<one sentence: weakest claim in this finding>
```

### 3c. Level 2 — Linear issue draft (Q3 only)

Same as 3b plus:

```markdown
## Proposed Linear payload (for human review)
- Title: <≤80 chars>
- Team: AI | CON | MCP | FEA
- Severity: <Urgent | High | Medium | Low>
- Labels: <list>
- Description: <full Linear description with all evidence>
- Suggested assignee: <name or "Triage">
- Why not just a bug: <one sentence>
```

### 3d. Level 3 — auto-create (Q3, narrow patterns)

Level 2 template plus:

```markdown
## Auto-create rationale
- Pattern: <named pattern from charter §7>
- Two-week precision: <%>
- Last regression on this pattern: <date or "first time">
- Linear issue ID created: <ID>
```

The Linear API call is recorded; if it fails, the file remains as Level 2 and Omri is notified.

---

## 4. Deny-list (binding)

The agent NEVER drafts at any level on:

- Items with `in_scope: false` (Charter §2 out-of-scope surfaces).
- Items where the only evidence is a verbatim user prompt the agent extracted itself (privacy violation; Charter §10).
- Items where the failure mode would require inventing a new vocabulary entry (must go through Loop 2 promotion process first).
- Items where the source is a single Slack thread by Jonah and no other source confirms (Jonah-only ⇒ Level 1 cap, but in this case the agent emits Level 0 with a "needs second source" note).
- Items contradicted by another more authoritative source within the same week (e.g., Datadog says no error, Slack rumor says outage — agent investigates, not drafts).
- Customer requests that look like feature requests, not failure modes (those go to product backlog, not the agent's surface).

---

## 5. P1 incident memo path (separate from Levels 0–3)

Triggered by: Sony / Crunchyroll / P1 tenant hard-down OR a confirmed false-confirmation on a mutating action for a P1 tenant OR ≥2 false-confirmation clusters across different tenants in 24 hours.

SLA (Charter §8):
- Memo emitted within 2 hours of detection to `findings/agent_queue/incidents/incident_<date>_<tenant>.md`.
- Omri pages Dor within 4 hours.

Memo template:

```markdown
# P1 Incident — <tenant> — <YYYY-MM-DD HH:MM>

## What is broken
<one sentence>

## When detected
<timestamp; how long since first observed event>

## Evidence
- <Datadog query>: <metric + window>
- <Slack permalink>
- <Linear ID if exists>

## Customer impact
<who is affected; mutating actions involved; data-integrity risk>

## What is unmeasured
<the eval or metric that is missing; named gap>

## Recommended next action
<one sentence>

## Forbidden in this memo
- Speculation about root cause beyond what the evidence supports
- "Critical / significant / major" without a numeric or named consequence
```

A P1 memo never auto-files a Linear issue and never posts to Slack. Omri does both.

---

## 6. Reviewer SLA (Omri-side)

- Level 1 drafts: review within 24 hours on weekdays, 48 hours over weekends.
- Level 2 drafts (Q3): review within 24 hours; uncrossed drafts after 72 hours roll back to Level 1 with a "stale-draft" note.
- P1 incident memos: page Dor within 4 hours of receipt.
- Quarterly: archive any draft that has been at Level 1 unreviewed for >30 days as `cancelled-stale`.

Missing the SLA does not lower the agent's level cap; it raises a self-finding ("reviewer-bandwidth gap") in the next Loop 2.

---

## 7. Promotion / demotion (binding)

Promotion requires (per `context/10_Eval_Harness.md` §6):
- Phase 2 → Level 2 eligibility: ≥85% classification agreement AND ≥90% action-level precision on the gold set.
- Phase 3 → Level 2 default in Q3: two consecutive weeks above thresholds on real-traffic Loop 2 sample.
- Pattern-specific Level 3: two consecutive weeks of ≥90% precision on the specific pattern.

Demotion is automatic when:
- Mode-specific classification agreement <70% for two consecutive weeks → that mode emits Level 0 only until retrained.
- An auto-created issue is rejected by a Linear assignee with cause "wrong classification" → that pattern's Level 3 permission is suspended for one quarter.
- Time-cap breach (>8 hours of Omri's time on agent-build) two weeks running → freeze at current level, Phase 2 work pauses.

Promotion is manual. Omri signs off in writing in the relevant `findings/<date>_classifier_eval_passN.md`.

---

## 8. Stress test

Weakest assumption: that the four-level structure is the right shape. A simpler observe-vs-draft binary may serve better in Q2. Mitigation: Q2 only uses Levels 0 and 1 in practice; Levels 2 and 3 are documented but inert. If by end of Q3 the agent has not used Level 2 productively, collapse the model to two levels in the Q4 self-review.

Second weakest: the Jonah guard relies on a single human's name. If Jonah's role changes or another reporter develops the same concentration, the rule becomes stale. Mitigation: the guard is restated as "any reporter whose share of total signal exceeds 30% in a 90-day window" in the Q3 self-review; the Jonah name stays as the literal trigger for Q2.

Third weakest: the silent-churn trigger requires CRM lost-deal access. If CRM access is gated, the silent-churn signal is invisible to the agent. Mitigation: the agent surfaces "CRM access gap" as its own Level 1 measurement-gap finding the first time it tries to read CRM and is denied.
