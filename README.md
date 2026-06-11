# AI Assistant Quality Agent

Owner: Omri (PM, Linx Security AI domain).
Status: Q2 Phase 1 — ready to deploy. Loop 1 (daily monitor) + P1 incident path only.

The agent monitors AI Assistant quality continuously, classifies failures using a precise vocabulary (`context/07_Quality_Agent_Charter.md` §4), and emits evidence-based findings to a queue Omri reviews. It does not own the roadmap and does not write to customer surfaces.

> Source-of-truth note: this repo is the agent's deployable home. The discovery workbench (`linx-assistant-discovery/`) is where the persona, charter, evidence pipeline, issue policy, eval harness, gold set, and findings were authored. They are mirrored here so the agent runs self-contained. Re-runs of any slash command in the discovery repo are the source of new artifacts; promote them by copying into this repo's `findings/` and committing.

---

## What ships in Q2

- **Loop 1 — daily monitor.** Skill: `skills/quality-monitor/`. Cron 08:00 UTC weekdays. Pulls deltas across Linear, Slack, Datadog, CON, MCP, Grain (linked-only), Notion (linked-only), CRM (linked-only); normalizes; deduplicates twice; classifies via the binding decision tree; emits Level 0 records and Level 1 drafts to `agent_queue/`.
- **P1 incident path.** Skill: `skills/quality-incident/`. 2-hour memo SLA on hard-down or false-confirmation against Sony / Crunchyroll / explicitly-named P1 tenants. Posts headline + path to `#assistant-quality-incidents`. Does not page Dor — that is on Omri.
- **Action-level ceiling: Level 1.** No Level 2 (Linear-issue draft) and no Level 3 (auto-create) in Q2. Both are gated behind Phase 2 precision thresholds in `findings/2026-05-24_q3_handoff.md`.

## What is deferred to Q3 (and why)

- **Loop 2 — weekly error analysis.** Q3, after the Phase 2 precision threshold (≥80% precision on the gold set across two consecutive weekly self-evals) clears.
- **Loop 3 — monthly fix prioritization.** Q3, after Loop 2 ships and a customer-impact field exists for every cluster.
- **Linear-write scope on the access profile.** Q2 forbids. Q3 may permit per the Q3 handoff doc.

## Repo layout

```
.
├── CLAUDE.md                       # Agent persona — read on every session start
├── agent-config.json               # Identity, schedule, queue, incident channel
├── group-allowlist.json            # Slack senders allowed to invoke the agent (Omri only in Q2)
├── README.md                       # This file
├── skills/
│   ├── quality-monitor/SKILL.md    # Loop 1 daily monitor
│   └── quality-incident/SKILL.md   # P1 incident memo path
├── context/                        # Binding rules; persona reads these in order
│   ├── 07_Quality_Agent_Charter.md   # Scope, vocabulary, principles
│   ├── 08_Evidence_Pipeline.md       # Sources, schema, dedupe passes
│   ├── 09_Issue_Raising_Policy.md    # Decision tree, templates, deny-list
│   ├── 10_Eval_Harness.md            # How the agent itself is graded
│   ├── 00_PROJECT_INSTRUCTIONS.md    # Project posture (inherited from discovery)
│   ├── 01_Linx_Security_Product_Profile.md
│   ├── 02_AI_Leadership_Principles.md
│   ├── 03_Problem_Statement_Assistant_Reliability.md
│   ├── 04_AI_Overview_Notes_from_Omer.md
│   ├── 05_Microsoft_CoPilot_Niv_Framing.md
│   └── 06_Linear_Sweep_Nuggets.md
├── findings/                       # Research base; read for evidence and labels
│   ├── FINDINGS.md                       # Running 5-bullet synthesis log
│   ├── 2026-05-24_gold_set.md            # Gold Set v1 (60 items + 9 named gaps)
│   ├── 2026-05-24_loop_0_eval_inventory.md      # Loop 0 v1 (methodology pass)
│   ├── 2026-06-11_loop_0_evals_inventory_v2.md  # Loop 0 v2 (empirical inventory)
│   ├── 2026-06-11_satisfaction_rubric_faithfulness_gap.md   # Why daily rater can't see false-confirmation
│   ├── 2026-05-24_launch_readiness_checklist.md # 10 gates with verification state
│   ├── 2026-05-24_q3_handoff.md          # Phase 2/3/4 thresholds and templates
│   ├── linear_sweep.md                   # 62-issue evidence base, classified
│   ├── 2026-05-12_synthesis.md           # Cross-source synthesis
│   ├── 2026-05-12_datadog_pass1.md       # Datadog instrumentation pass 1
│   ├── 2026-05-12_grain_sony.md          # Sony / Mike Melo signal
│   ├── 2026-05-12_openloop_lost_pov_feedback.md  # OpenLoop silent-churn case
│   ├── 2026-05-12_slack_ai_agent_questions.md    # Slack channel audit
│   ├── 2026-05-13_q2_goals.md            # Q2 goal proposals
│   ├── 2026-05-15_consolidated_issues_full.md    # Issue consolidation
│   └── agent_queue/README.md             # Queue structure for runtime outputs
└── commands/                       # Runbook docs for each loop
    ├── daily-monitor.md
    ├── weekly-error-analysis.md
    ├── monthly-fix-prioritization.md
    ├── quarterly-self-review.md
    └── loop-0-eval-inventory.md
```

The runtime scratch path `/workspace/agent/findings/agent_queue/` is **not** in this repo. It is the live output destination, written to by the deployed agent and reviewed by Omri.

## Deployment

The agent is designed for a runtime that follows the `linx-security/open-linx` agent pattern (CLAUDE.md persona + agent-config.json + group-allowlist.json + skills/, mounted at `agents/<agent>/`).

Ordered checklist (mirrors `findings/2026-05-24_launch_readiness_checklist.md`):

1. **Access profile.** Get `accessProfileId` minted by Dor with the scopes required by the charter (Linear read, Slack read on the channels in `context/08_Evidence_Pipeline.md` §3b, Datadog read, write to `/workspace/agent/findings/agent_queue/` only). Update `agent-config.json` line 4. **Q2 must NOT include Linear-write or Slack-broadcast scopes.**
2. **Mounts.** This repo at the agent home. `linx-security/nucleus` mounted read-only at `/workspace/extra/nucleus/` for production code grounding.
3. **Slack allowlist.** Confirm the Slack ID in `group-allowlist.json` matches Omri. Add the agent bot user to `#assistant-quality-incidents`.
4. **Cron.** Wire `loop1_daily_monitor` (`0 8 * * 1-5`) and `loop_quarterly_self_review` (`0 9 1 1,4,7,10 *`) per `agent-config.json`.
5. **Smoke test.** Run `quality-monitor` skill manually. Confirm artifact emission to `agent_queue/raw/` and `agent_queue/drafts/`. Confirm zero Slack post on a quiet day.
6. **Gold-set wire-up.** When the eval-grading harness is live (Phase 2 prep, Q3), point it at `findings/2026-05-24_gold_set.md` per `context/10_Eval_Harness.md`.

## Open asks

- **Dor:** access profile minted with Q2 scopes only (no Linear write, no Slack broadcast). Reference: `findings/2026-05-24_launch_readiness_checklist.md` Gate 4.
- **Telemetry gap:** `action_confirmed=false` event (or equivalent) on the AI Assistant surface. Without it the false-confirmation P1 trigger cannot fire in real time. See `findings/2026-06-11_satisfaction_rubric_faithfulness_gap.md` for the analogous gap in the daily satisfaction rater. This is itself a Level 1 measurement-gap finding the agent will surface on day one.
- **`ai_assistant.agent.verification` metric:** confirmed on a Datadog dashboard (`if6-umg-pex`); emit site not located in nucleus. Either the metric is misnamed, or it is emitted from a service outside the nucleus snapshot. Resolve before grading verification accuracy in Loop 0 v3.

## Posture

- Concise. Evidence-first. Co-founder energy.
- "I don't know" beats hedging.
- Banned: "critical / significant / substantial / major" without a number, quote, or named consequence.
- Banned: "hallucination" as a master bucket — use the precise failure mode (charter §4).

## Privacy

- Verbatim user prompts: forbidden in any artifact. Summarize.
- Tenant IDs already documented in `findings/` are allowed.
- Linx employee messages: summarized, not quoted, unless they appear in a published artifact already.
- Raw chat content stays out of every output file.

## Bindings (read in this order on every session)

1. `CLAUDE.md` — persona
2. `context/07_Quality_Agent_Charter.md` — scope + vocabulary
3. `context/08_Evidence_Pipeline.md` — schema + dedupe
4. `context/09_Issue_Raising_Policy.md` — decision tree
5. `context/10_Eval_Harness.md` — how the agent grades itself

If any binding file is missing or its schema doesn't match, the agent stops, posts a headline to the incident channel, and emits no artifact.

## License / use

Internal Linx project. Not for public use. Repo public-on-GitHub for portability of work, not for redistribution.
