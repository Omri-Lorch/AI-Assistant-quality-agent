# Loop 0 — Existing Eval Inventory (Pre-Inspection)

> Date: 2026-05-24
> Purpose: gate Phase 2 of the Quality Agent build. Produce a candid record of what we know about existing evals from repo evidence alone, plus the methodology to confirm or refute it via code inspection (PMs agent, Datadog, internal repos).
> Owner: Omri
> Source plan: `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md`
> Charter: `context/07_Quality_Agent_Charter.md`

---

## What this tells us

- One Grain quote (Niv to Mike Melo, Apr 9) is the only source for "we run evals that run on a daily basis"; coverage, format, and result location are undocumented in this repo.
- Five quality KPIs exist in production Datadog dashboards (satisfaction rate, first-pass resolution, verification pass rate, agent failure rate, step error rate); none confirmed as a domain-concept eval.
- `ai_assistant.agent.verification{verdict:valid/invalid}` is the closest thing to a verification metric, but ownership and semantics (backend vs. format) are unconfirmed.
- AI-572 ("Assistant improved understanding of 'Dormant' meaning") was a tech task — implies engineering touched Dormant semantics, but not necessarily a regression-test eval.
- Default assumption until inspection proves otherwise: the agent owns the gold set for all 10 candidate domain concepts. Integration with existing infra is upside, not baseline.

---

## 1. Single-source claim

> *"We run evals that run on a daily basis. Also on the models, we compare to different models, whether it is the new Opus, whether it was when Sonnet came out."*
> — Niv Goldenberg (CPO), Apr 9 2026, Grain call with Mike Melo (Sony).
> Source: `findings/2026-05-12_grain_sony.md:179`.

That sentence is the entire evidence base for "Niv has daily evals." It does not specify:
- What concepts or query types are tested.
- Where results are stored.
- What triggers a regression alert.
- Whether the cadence is per-model-version or per-data-model-change.
- Whether output is consumed by anyone other than Niv.

**Status:** single-source, unconfirmed. Treat as a hypothesis until code inspection produces second-source evidence.

---

## 2. What's visible in this repo about eval-adjacent infrastructure

From `findings/2026-05-12_datadog_pass1.md`:

| Signal | Status | Notes |
|---|---|---|
| `ai_assistant.agent.verification{verdict:valid/invalid}` | Live metric | Verification pass rate KPI. Unclear if it verifies backend execution or LLM response format. Owner question: Shon. |
| `ai_assistant.agent.success` / `ai_assistant.agent.failure{exception_type}` | Live metric | Agent-level outcome, not backend. |
| Satisfaction rate (`ai_assistant.conversations{satisfied:true/false}`) | Live metric | Per-tenant. Sony invisible (zero entries 180d). |
| First-pass resolution rate (≤2 iterations) | Live metric | Derived from `ai_assistant.agent.success{iterations:1+2}`. |
| Step error rate (timeout + content_violation) | Live metric | Aggregate. |
| Quality dashboards (4) | Live | "Quality Overview", "Satisfaction & Governance", "daily Conversation Analysis", "Agent Deep Dive". |
| `ai_assistant_conversations` analyzer | Live, partial coverage | Source tag `ai_assistant_analyzer`. 134 events / 7d. Sony excluded. |
| LLM Obs (`@ml_app:ai_assistant`) | Live, partial coverage | 681 "no LLMObs-generated span found" errors / 7d. Coverage gap. |
| `model_provider` dashboard variable | Visible | Suggests model captured in LLM Obs traces; unconfirmed. |

From `findings/2026-05-15_consolidated_issues_full.md`:

- AI-572: "Assistant improved understanding of 'Dormant' meaning" — Done, Mar 25. Tech task, owner `dudi@`. Implies a manual fix to Dormant semantics, not a recurring eval.
- AI-553: "ArangoDB returning excluded schema fields" — Done. Owner Shawn Shchory. Schema-validation work, not eval.

From `findings/2026-05-12_synthesis.md`:

- "Niv confirmed daily evals exist; their coverage is unknown — confirm at review."
- Treated throughout as an extension target, never as confirmed coverage.

From `findings/2026-05-13_q2_goals.md`:

- Q2 Goal 3 commits to "extend, don't replace" — explicitly leaves coverage as an open question (open question #2).

From `.claude/commands/q2-goals.md` and `.claude/commands/q3-goals.md`:

- Both list "Eval infrastructure: where do daily eval results live? (Niv: 'we run evals daily')" as an open question.

**Net:** repo treats "Niv has evals" as hypothesis since May 12. No source has tightened it.

---

## 3. The 10 candidate domain concepts the gold set must cover

Drawn from `findings/2026-05-12_synthesis.md` and `findings/2026-05-15_consolidated_issues_full.md` Categories 3 and 4. These are the concepts where the agent has produced confident wrong output across months and tenants.

| # | Concept | Strongest evidence | Why it's domain-model drift, not random hallucination |
|---|---|---|---|
| 1 | Dormant NHI threshold | AI-436 / AI-437 / AI-450 / AI-572; Sony Jan 22–Mar 25; Crunchyroll Jan 22, Mar 17 | Recurring across tenants and months on the same numeric threshold. |
| 2 | `updated_at` / `last_updated` field existence | AI-550 / AI-569; Mike Melo May 7 Grain | Stable wrong claim about field semantics. Recurred months apart. |
| 3 | Permissions vs. roles vs. groups | AI-588 | Counted 139 permissions; failed to traverse roles/groups. |
| 4 | Dormancy semantics for human identities | AI-550 (extension of #1) | Same threshold confusion applied to humans. |
| 5 | Filter availability per surface | AI-628 / AI-429 / AI-636 | Recommended filters that don't exist; named UI elements that aren't there. |
| 6 | Integration coverage (Sage People, less common) | AI-301 | Stale model of supported integrations. |
| 7 | Cross-system query semantics (Okta ↔ ServiceNow) | AI-87 / AI-201 | Cross-system join logic produces wrong unions/orphans. |
| 8 | Capability awareness boundary | AI-150 / AI-485 / AI-524 | Self-model of what the agent can do is wrong. |
| 9 | Data readiness state | AI-627 / AI-630 / AI-635 (OpenLoop RCA) | Confident answers on immature pipeline data. |
| 10 | Action verification semantics | AI-587 / AI-619 / AI-620 / AI-521 / CON-3141 | False confirmation: the failure that triggered Phase 1. |

These 10 concepts are the gold-set surface. The question Loop 0 must answer for each: covered, partial, or not covered.

---

## 4. Inspection methodology (no socializing required)

This methodology produces second-source evidence by reading code, dashboards, and PM agent outputs — not by scheduling meetings.

### 4a. Codebase search (PMs agent or direct repo access)

Search the Linx product repos for these tokens. Each hit is a candidate eval-adjacent code path.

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

For each hit: capture file path, owner (`git blame`), last-modified date, what it tests.

### 4b. Datadog search

Search dashboards, monitors, and notebooks for "eval", "verification", "golden", "domain". Already partially done in `findings/2026-05-12_datadog_pass1.md`. Outstanding:

- Click into `ai_assistant.agent.verification` definition. Is `verdict:valid` set by a code-based check or an LLM-as-judge? Source code tag the metric was emitted from.
- Check if any monitors fire on a "regression on concept X" pattern.
- Check the "Agent Deep Dive" dashboard (id `uip-ses-mw6`) — not pulled in Datadog Pass 1.

### 4c. PMs Agent inspection

The PMs Agent (Slack user `U0AJPHWJABX`) posts daily summaries in `#ai-agent-questions` per `findings/2026-05-12_slack_ai_agent_questions.md`. Inspect:

- What does it consume to generate its summaries? If it reads `ai_assistant_conversations` plus session content, it has access to the same data Loop 1 needs.
- Does it ever reference an eval result, model version, or regression?
- Is there an internal repo for the PMs Agent? If yes, that's a starter template for the quality agent.

### 4d. Notion search

Search Notion workspace for "eval", "evaluation", "regression test", "golden set", "ground truth", "domain concept". Capture page titles, owners, last-edit dates.

### 4e. Linx product repo for `ai_assistant_service`

The service is named in `findings/2026-05-12_datadog_pass1.md`. Find its repo. Look for:

- `tests/` directory contents.
- Any `evals/`, `golden/`, `regression/` directory.
- CI configuration: does any test job run on model version change?

---

## 5. Output of the inspection

For each of the 10 concepts above, a one-row entry in this table after inspection:

| Concept | Coverage | Where results live | Cadence | Owner | Gap the agent fills |
|---|---|---|---|---|---|
| 1. Dormant NHI threshold | TBD | TBD | TBD | TBD | TBD |
| ... |

If a concept has covered=yes, the agent integrates with the existing eval and reports regressions through the same channel.

If covered=partial, the agent fills the named gap.

If covered=no, the agent owns the eval until existing infrastructure absorbs it.

---

## 6. Default assumption pending inspection

Until §5 is filled in, the agent assumes:

- The 5 production KPIs are infrastructure metrics, not domain-concept evals.
- `ai_assistant.agent.verification` is response-format verification, not backend-action verification (per Datadog Pass 1 unconfirmed status).
- Daily evals (per Niv quote) exist but cover none of the 10 concepts. This is the worst-case planning assumption; reduces risk of duplicating work the agent doesn't see.
- The agent owns the gold set for all 10 concepts as the gold-set delta.

Revise this section as inspection produces evidence.

---

## 7. What this is NOT

- Not a meeting prep document. Loop 0 produces an artifact via code inspection, not a conversation.
- Not a critique of Niv's eval work. The repo records his Apr 9 statement and treats it as an unconfirmed hypothesis. The agent extends, never replaces.
- Not a blocker on Phase 1. Phase 1 (scheduled pulls) starts in parallel; Phase 2 (classifier) waits on §5 being filled in.
- Not a permanent inventory. Updated whenever new evidence about the eval surface is produced.

---

## 8. Stress test

Weakest assumption: that the 10 concepts is the right granularity. Could be wrong if Linx's existing evals are organized by query pattern (e.g., "list dormant accounts") rather than by concept ("dormancy threshold"). Confirm or refute in §5 — if the existing evals are query-pattern-based, the gold set should be re-shaped to match, not to fight that organization.

Second weakest: that code inspection produces enough signal without a follow-up conversation. Mitigation: §4 is the first pass; if inspection produces less than 50% coverage on the 10 concepts, schedule a 30-minute conversation as a follow-up — but only after the inspection has been completed and gaps are named precisely.
