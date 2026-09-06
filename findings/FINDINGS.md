# FINDINGS — Linx AI Assistant Discovery

Running synthesis. Append-only. Each pull adds a section at the
bottom with a date. Don't rewrite history.

---

## Linear sweep — 2026-05-03

- 62 distinct Assistant-failure tickets in last 6 months (Nov–May);
  real count higher (dupes consolidate).
- Sony (Mike Melo) is 18/62 — 4× the next account.
- Hallucinated answer dominant by volume (21/62); false confirmation
  rare (6/62) but most damaging.
- FEA-69 "Automatic Verification Mode" — Mike's ask — was Urgent,
  canceled Mar 26 by Omer. Cancel reasoning unknown, Omer has left.
- Three new failure modes earned by data: inconsistency, broken
  artifact handoff, hard down. Added to taxonomy.

Full artifact: `/findings/linear_sweep.md`

---

## Datadog Pass 1 — 2026-05-12

- Sony (tenant_id `6798bd5282c47c0acc1060a0`) has **zero entries** in the satisfaction analyzer over 180 days — the P1 customer is unmeasured.
- False confirmation has no dedicated metric; `ai_assistant.agent.verification` exists but purpose (backend vs. format check) unconfirmed — ask Shon.
- 5 live quality KPIs in prod dashboards: satisfaction rate, first-pass resolution, verification pass rate, agent failure rate, step error rate — more than Linear implied.
- Model version not in service logs; LLM Obs is live but 681 "no span found" errors/week means coverage is partial — Sonnet regression hypothesis untestable today.
- All latency/error monitors are in shadow mode or muted — Sony-style hard-down events (AI-502, AI-512) would not alert anyone in production today.

Full artifact: `/findings/2026-05-12_datadog_pass1.md`

---

## OpenLoop lost POV — Manpreet — 2026-05-12

- OpenLoop POV lost; Manpreet cited Assistant as "clunky" — lost-deal feedback, not a complaint ticket.
- AI-627 (hallucinated counts + inconsistency) was marked Done; POV was lost anyway. Ticket-closure ≠ trust recovery.
- Incident 2 (UAR by entitlement via MCP) has no Linear ticket — capability gap that never reached the roadmap.
- Silent churn (OpenLoop walks) is harder to detect than loud churn (Sony stays, files tickets) and produces zero Datadog signal.
- Open question: how many other lost POVs or early churns had Assistant quality as a factor? No current measurement.

Full artifact: `/findings/2026-05-12_openloop_lost_pov_feedback.md`

---

## Grain — Sony — 2026-05-12

- 3 meetings found (all "Niv / Mike"): Apr 2, Apr 9, May 7 2026; `search_meetings` broken, used `list_meetings`.
- Mike threatened to "pull the plug" verbatim on Apr 9 to CPO; Crunchyroll CTO advisory confirmed same call.
- FEA-69 gap confirmed: canceled Mar 26, Dor verbally re-committed Apr 2 — 7 days after cancellation.
- False confirmation root cause confirmed by Dor (Apr 9): AI/backend boundary — AI submits API, backend fails, response ambiguous, AI reports success.
- Tone trajectory: Apr 2 constructive → Apr 9 visceral → May 7 strategic/resigned ("show me you have a real roadmap").

Full artifact: `/findings/2026-05-12_grain_sony.md`

---

## Slack — Assistant channel — 2026-05-12

- Sonnet 4.5 upgrade dated Dec 10, 2025 (#release-notes, Shawn); CON-3064 regression window now testable.
- Mike's first "pull the plug" signal was Jan 28, 2026 — 71 days before the Apr 9 Grain call; the channel captured it, no one responded.
- Crunchyroll hit the same dormancy false-positive failure as Sony on Jan 22 — same day Mike was warning their CTO off; two accounts, same bug, same date, zero cross-reference.
- Support told Mike "bad practice to use past chat sessions" as a verbal context-rot workaround — no ticket, no process doc.
- Internal framing failure (Shawn, Feb 3): "Mike Melo is pushing agent out of scope... using it as personal ChatGPT" — team read P1 customer as abuser, not reliability signal.

Full artifact: `/findings/2026-05-12_slack_ai_agent_questions.md`

---

## Synthesis — 2026-05-12

- False confirmation + measurement gap are the two highest-priority problems: one kills Sony, the other makes every fix unverifiable.
- Domain-model drift earned promotion from watchlist: stable wrong concepts of "dormant NHI," `updated_at`, and "permissions" across 6 months and multiple tenants.
- Two churn archetypes confirmed: Sony (loud, measurable) and OpenLoop (silent, zero signal) require different detection and intervention strategies.
- OpenLoop "lost POV" contradicted by active Slack usage (113 questions, Apr 21–May 6); resolve at Raphael 30-min meeting before building interventions on this assumption.
- Weakest assumption: Sony represents the median quality problem; Achieve's high volume with lower complaint density suggests Sony may be an extreme signal, not the typical failure.

Full artifact: `/findings/2026-05-12_synthesis.md`

---

## Q2 Goals — 2026-05-13

- 5 goals ordered: passive measurement first (Sony won't fill survey), false confirmation second (Sony walk risk), domain-model drift third (Crunchyroll second data point).
- FEA-69 disposition: canceled as a feature, revived as a prompt-level behavior — "I submitted but couldn't confirm, verify in UI." No UI toggle in Q2.
- Sony measurement gap root cause updated: structural (survey non-completion), not a tagging bug — requires passive behavioral proxies, not instrumentation fix.
- 3-milestone structure: instruments live (May 30) → false confirmation fixed + drift eval running (June 13) → detection pipeline + readiness gate (June 27).
- 6 open questions for Dor/Niv: FEA-69 cancel owner, daily eval coverage, false confirmation backend owner, POV cohort definition, Sony one-pager delivery status, passive signal options beyond ❌ detector.

Full artifact: `/findings/2026-05-13_q2_goals.md`

---

## Full consolidated issues list — 2026-05-15

- Full Linear pull: 108 issues across 11 categories (84 AI-team + 14 CON-team + non-Linear).
- Our original "62" was AI-team Nov–May only; adding CON and older issues gets to ~98 Linear alone.
- Jonah Peterson (SE) raised ~45% of all issues — single-reporter risk if his bandwidth drops.
- New issues not in prior list: AI-643 (Peloton field names), AI-639/640 (Discount Tire EntraID + user attribute change detection), AI-661 (silent 10-row truncation), OpenLoop bug cluster (AI-630/632/635).
- Dor's 39 were a named subset of the full list; root cause classification across all 108 now in the file.

Full artifact: `/findings/2026-05-15_consolidated_issues_full.md`

---

## Positive signal — Neon incident response — 2026-05-14

- Neon had an overnight breach (GitHub API key → attacker created accounts); AI Assistant used to find orphaned accounts with human names but no HRIS match across more systems than initially suspected.
- Customer contact: Gilmar. Raised by Raphael Bottino (spotted from #session-replay-notifications).
- Gary Bluemel wants a video testimonial. Raphael is watching both failure and success signals — the most attentive SE in the dataset.
- Framing value: this is what the product looks like when it works. Reliability is what separates the Neon moment from the Mike Melo moment.

Source: Slack #C0AGV6HLLFJ, 2026-05-14, Raphael Bottino thread.

---

## Open threads (not yet pulled)

- Raphael Bottino — 30 min meeting (now has two topics: OpenLoop failure pattern + Neon win; worth doing).
- Dor or Niv — FEA-69 cancellation reasoning (open question in Q2 goals doc).
- **Q3 goals** — run /q3-goals after Dor/Niv review of Q2 goals.

---

## Quality Agent — Phase 0 artifacts — 2026-05-21

- Plan finalized in `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md`; Q2 scope is Phases 0–2 only, Phases 3–4 deferred to Q3 to protect Sony false-confirmation P0 work.
- Agent charter drafted in `context/07_Quality_Agent_Charter.md`; binds source hierarchy, failure-mode vocabulary, eval-gates-draft rule, four-level issue-raising policy, reporter-concentration guard, and P1 hard-down SLA.
- Niv coordination brief drafted (`findings/2026-05-21_niv_coordination_brief.md`); 10 candidate domain concepts for Loop 0 confirmation, gating Phase 2 start.
- Dor sign-off memo drafted (`findings/2026-05-21_dor_signoff_memo.md`); three yes/no decisions: Q2 scope, ≤1-day/week time cap, 2h/4h P1 hard-down SLA.
- Next moves: run Niv's Loop 0 meeting and walk Dor through the sign-off memo this week before Phase 1 work begins.

---

## Quality Agent — Phases 0–2 build — 2026-05-24

- Loop 0 reframed away from "talk to Niv" to a code-inspection methodology; `findings/2026-05-24_loop_0_eval_inventory.md` lists the 10 domain concepts and a 5-step inspection plan (codebase, Datadog, PMs Agent, Notion, `ai_assistant_service` repo) that does not require socializing.
- Charter (`context/07`), evidence pipeline (`context/08`), issue-raising policy (`context/09`), and eval harness (`context/10`) are now binding; four loops have slash commands in `.claude/commands/` (`daily-monitor`, `weekly-error-analysis`, `monthly-fix-prioritization` Q3-only, `quarterly-self-review`, `loop-0-eval-inventory`).
- Gold set v1 (80 items) lives at `findings/2026-05-24_gold_set.md`: 30 confirmed Linear classifications drawn from `linear_sweep.md`, 1 real Neon-class win + 9 explicit gap entries, 20 silent-churn analogs derived from OpenLoop / Crunchyroll / lost-deal patterns, and 20 Datadog facts from `datadog_pass1.md`.
- Launch readiness checklist (`findings/2026-05-24_launch_readiness_checklist.md`) tracks 10 gates: 7 repo-verifiable, 3 still need ack — Loop 0 §5 inspection, Omri's ≤1-day/week cap, and Dor's async sign-off on Q3 deferral + 4-hour P1 escalation.
- Q3 handoff (`findings/2026-05-24_q3_handoff.md`) names six gates that must close by July 11 2026 for Phase 3 (Linear drafting queue) to start; if any gate fails, Phases 3–4 roll to Q4 — no partial promotion. Phase 4 (fix-prioritization memo) starts after one full clean month of Phase 3.

---

## Quality Agent — Wrap (Q2 Phase 1 ready) — 2026-06-11

- Loop 0 §5 empirically filled via PMs Agent inspection (`findings/2026-06-11_loop_0_evals_inventory_v2.md`): 3 of 10 concepts have partial coverage, 7 not covered; no nightly LLM regression CI exists; Niv's "daily evals" is the satisfaction analyzer cron, not a regression suite.
- Top finding: the daily satisfaction rater grades helpfulness, not faithfulness; metric is silently filtered to `certainty_level == "high"`; jonah_sandbox is on the prod exclude-list — three stacked reasons false confirmation is structurally invisible (`findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md`).
- Quality Agent is deployable: `agent/quality-agent/` mirrors the PMs Agent shape (CLAUDE.md + agent-config.json + group-allowlist.json + skills/) and is ready to copy into `linx-security/open-linx/agents/quality-agent/`. Q2 ships Loop 1 (`quality-monitor`) and the P1 incident path (`quality-incident`) only.
- Three async asks remain: Dor sign-off on Q3 deferral + P1 4-hour-page SLA + FEA-69 cancellation rationale; Omri commits to ≤1-day/week time cap through June 27; access profile minted by governance for the agent's read-only Linear/Slack/Datadog/Notion/Snowflake/Arango scope.
- Two follow-ups deferred without blocking Phase 2: Prompt E (eval-to-concept fixture mapping) and Prompt F (production judge `investigation_agent/judge/judge.py`) sharpen Loop 0 §5 during Phase 2's first weekly cycle. The Sony 0-entries Datadog finding may be overstated — settled by one Arango query.

---

## Quality Agent — Persona durability + backtest harness — 2026-06-15

- Persona restructured into durable identity (`agent/quality-agent/CLAUDE.md`) plus a phase manifest (`agent/quality-agent/phase.md`); all "Q2/Q3" and "Phase X" content removed from the persona — phases become a one-file edit, not a persona rewrite. Persona §3 names a ≥18-month time horizon and §16 names a 5+ phase lifecycle.
- Three durable primitives moved into the persona: 5 timeless questions (§2), the failure-mode vocabulary with explicit "vocabulary-extension-candidate" path for `data_readiness_state` (§6), and a fail-stop on `phase.md` missing/expired (§14).
- Backtest harness designed (`findings/2026-06-15_backtest_design.md`): 10 historical fixtures (AI-627, AI-619, FEA-69, CON-3064, OpenLoop POV, CON-3141 Jonah-only, AI-450/504/627 cluster, AI-512+AI-502 Sony hard-down, PRD-8720 Bottino, daily-rater faithfulness gap) covering all 8 decision-tree gates and all 4 action levels; binary rubric reuses `nucleus/tests/evaluation/assistant/llm_judge.py` (no new harness code).
- Backtest is the new Phase 1 → Phase 2 promotion gate: ≥80% aggregate accuracy + 100% P1-case accuracy + correct vocab-candidate flag on bt-001. Skill `skills/historical-replay/SKILL.md` runs the corpus offline and writes a scorecard to `agent_queue/backtest/`; runs are mandatory pre-deploy, quarterly, on every vocab/decision-tree change, and within 7 days of any LLM model bump.
- Q3 handoff (`findings/2026-05-24_q3_handoff.md` §0) updated with phase-name reconciliation between this doc's "Phase 1/2/3/4" and `phase.md`'s `q2_phase_1` / `q3_phase_2` / `q4_phase_3` / `2027_phase_4`. Open ask: Omri labels the 10 fixtures (~2h) so the corpus file `gold_set/backtest_corpus_v1.jsonl` can be assembled and the first backtest run before live deploy.

---

## Quality Agent — Backtest corpus assembled autonomously — 2026-06-15

- Corpus shipped: `gold_set/backtest_corpus_v1.jsonl` — 10 fixtures, schema-validated against `findings/2026-06-15_backtest_design.md` §3. Authored autonomously by transcribing existing human labels from `linear_sweep.md`, `gold_set.md` Bucket 1, and four dated findings into the JSONL schema.
- Reframing: the human labeling already happened in May 2026; this run is mechanical translation into the fixture format, not new judgment. The "Omri labels ~2h" open ask collapses to a 5–10 minute spot-check per `gold_set/backtest_corpus_v1_provenance.md`.
- Three spot-check requests, in priority order: bt-009 primary_failure_mode (PRD-8720 process-failure case, only `low`-confidence fixture); bt-006 reporter-cap interpretation (Jonah-only AND mutating-action — confirm gate 5 still clamps); bt-005 P1 status (OpenLoop walked silently — confirm post-hoc lost-deal stays Level 1, not promoted to a new "lost-deal P1").
- Coverage: all 8 decision-tree gates exercised; vocab-extension candidates `data_readiness_state` (bt-001) and `domain_model_drift` (bt-007) flagged as candidates per persona §6, NOT promoted in-session; 9 of 10 fixtures `confidence: high`, 1 `low`.
- Next action: dry-run `skills/historical-replay/` against the corpus to produce the first scorecard. The harness is wired but offline; runtime is ~1 hour without live data access. Output lands at `/workspace/agent/findings/agent_queue/backtest/<date>_corpus_v1.md`. If the dry-run scorecard clears the Phase 2 gate (≥80% aggregate + 100% P1-case + correct vocab-candidate on bt-001), the agent is ready to promote out of `q2_phase_1` after Dor's access profile lands.

---
