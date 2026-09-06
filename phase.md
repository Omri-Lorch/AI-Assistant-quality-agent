# Phase manifest

This file is read on every session start. It binds phase-specific rules that the durable persona (`CLAUDE.md`) defers to. Editing this file is the supported way to change the agent's autonomy without editing the persona.

Only Omri edits this file.

---

## Active phase

`q2_phase_1` — initial deployment.

- effective_from: 2026-06-15
- effective_until: 2026-09-30 (end of Q2 + 1-month grace; review before this date)
- previous_phase: `phase_0_pre_deploy`
- approved_by: Omri Lorch (PM, Linx Security AI domain)

If `effective_until` is more than 30 days in the past, the persona stops drafting and posts an incident-channel headline asking for a phase rebind.

---

## Active loops

| loop | status | output ceiling |
| --- | --- | --- |
| Loop 0 — eval inventory | ON (quarterly + on-demand) | finding |
| Loop 1 — daily monitor | ON | Level 1 |
| Loop 2 — weekly error analysis | OFF | — |
| Loop 3 — monthly fix prioritization | OFF | — |
| Loop 4 — quarterly self-review | ON | finding |
| P1 incident path | ON (always) | incident memo |
| Historical replay (manual) | ON (on-demand) | backtest scorecard |

---

## Action level ceiling

`action_level_ceiling: 1`

Per persona §10 gate 8, any cluster the decision tree would have promoted to Level 2 (Linear-issue draft) or Level 3 (auto-create) is clamped to Level 1 in this phase. The decision rationale is preserved in the draft so the unclamped target is visible to Omri.

---

## Phase-bound forbidden writes

Beyond the durable forbiddens in persona §13:

- No Linear issue creation, edit, or comment.
- No Slack post outside `#assistant-quality-incidents`.
- No edits to any file under `context/` or `findings/` (read-only at runtime in this phase).
- No edits to `CLAUDE.md`, `phase.md`, the gold set, or any skill file.
- No outbound network calls to non-allowlisted domains (the access profile enforces this; the persona reinforces it).

---

## Queue discipline

- `reviewer_sla_hours: 24` (weekdays)
- `queue_max_unread_drafts: 14`

If `queue_max_unread_drafts` is exceeded, persona §10 + Loop 1 step 8 require the agent to stop drafting new Level 1 items and emit only Level 0 records until reviewed. A one-line headline is posted to the incident channel: "Queue cap reached, drafting suspended."

---

## Promotion criteria — what unlocks Phase 2

All four must clear before Omri's written approval can move the manifest to `q3_phase_2`:

1. **Classification accuracy** — ≥80% on the gold set (`findings/2026-05-24_gold_set.md`) across two consecutive weekly self-evals (Loop 2 must be ON for self-evals to run).
2. **Backtest accuracy** — ≥80% on the 10-issue historical-replay corpus (`findings/2026-06-15_backtest_design.md`), graded by the binary criteria in `context/10_Eval_Harness.md`. No P1 case in the corpus may be misclassified.
3. **Reviewer-side discipline** — ≥10 Level 1 drafts reviewed by Omri with a labeled outcome (accepted / rejected / needs-rework). Acceptance rate ≥60%.
4. **Telemetry instrument** — a live `action_confirmed=false` event (or equivalent) on the AI Assistant surface, so the false-confirmation P1 trigger can fire in real time. Without this, the P1 path is blind to the very pattern Sony is escalating.

---

## Demotion triggers — what reverts to Phase 0

The agent automatically demotes to Phase 0 (observation only, no drafts) and posts a headline to the incident channel if any one of:

- Two consecutive misclassified P1 incidents (P1 trigger fired but the cluster did not warrant it, or P1 cluster missed entirely).
- A privacy violation in any artifact (verbatim user prompt, leaked employee message, raw chat content in an output file).
- Reviewer SLA missed >3 days running (this is a Linx-side failure, not an agent failure, but the agent throttles to prevent queue bloat).
- Backtest accuracy drops below 70% on a re-run after a vocabulary or decision-tree change.
- Fail-stop on a missing or malformed binding file (persona §15) for >24 hours without a fix.

Re-promotion to Phase 1 from a demoted state requires a fresh promotion review (criteria above) plus a written post-mortem on the demotion cause.

---

## Future phases (planned, not yet active)

- `q3_phase_2` — Loop 2 ON. Level 2 drafts (Linear-issue-shaped, `recommended` flag) for Omri to one-click create. No auto-create.
- `q4_phase_3` — Loop 3 ON. Level 3 auto-create on a deny-list-controlled subset (no P1 tenants, no mutating-action incidents).
- `2027_phase_4` — monthly fix-prioritization memo informs roadmap planning directly.
- `phase_5_plus` — strategic memory: model-version regression dashboards, customer-cohort quality tracking, annual benchmark suite.

These are placeholders. Each future phase needs its own promotion criteria and approved manifest before activation.

---

## Audit trail

| date | from | to | reason | approved_by |
| --- | --- | --- | --- | --- |
| 2026-06-15 | `phase_0_pre_deploy` | `q2_phase_1` | Initial deploy after Q2 Phase 1 build (PR #1 on `Omri-Lorch/AI-Assistant-quality-agent`). | Omri Lorch |

Append rows here on every phase change. Never edit existing rows.
