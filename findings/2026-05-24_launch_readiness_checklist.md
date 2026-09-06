# Launch Readiness Checklist — Quality Agent (Phases 0–2, Q2)

> Date: 2026-05-24
> Owner: Omri
> For sign-off by: Dor (VP Product)
> Source plan: `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md` §Launch Readiness Checklist

This artifact tracks ten gates from the plan. Status reflects what exists in the repo today. Items requiring Dor's explicit acknowledgement are flagged.

---

## Snapshot

- 7 of 10 items are repo-verifiable today: charter, queue path, SLA, cluster/dedupe, privacy, Jonah guard, gold-set first-pass plan.
- 3 of 10 require human acknowledgement before Phase 1 starts: Loop 0 inspection (technical), time cap (Omri commits), Q3 deferral + P1 SLA (Dor signs).
- No item requires a meeting before Loop 0 inspection runs. Dor sign-off is async (memo + reply); see §13.

---

## 1. Loop 0 inspection produced an evals inventory; gold-set delta named

**Status:** ⏳ Pending inspection

**Done:**
- Methodology drafted: `findings/2026-05-24_loop_0_eval_inventory.md` §4.
- 10 candidate domain concepts named: §3.
- Slash command exists for re-run: `.claude/commands/loop-0-eval-inventory.md`.

**Open:**
- §5 of the inventory (per-concept coverage table) is unfilled. Requires PMs Agent or direct repo access.
- Gold-set delta is currently the worst-case assumption (agent owns all 10). Will tighten when §5 fills in.

**Gating:** Phase 2 cannot start until §5 is filled in. Phase 1 (scheduled pulls) starts in parallel.

---

## 2. Omri's weekly time cap ≤ 1 day per week through June 27

**Status:** ⏳ Requires Omri's commitment

**Rationale:** The plan's third stress-test assumption is that building this agent in Q2 may not be the highest-leverage use of Omri's time. Sony's walk decision is happening this quarter; Q2 P0 owners (prompt-level uncertainty for false confirmation, post-action verification) are Omri. Cap exists to protect that work.

**Trigger:** If cap is breached two weeks in a row, cut Phase 2 scope and freeze the agent at Phase 1. Phases 3–4 do not move into Q2 under any condition.

**Tracking:** Omri logs agent-build hours weekly. Any week >8 hours is a yellow flag; >12 hours is a red flag and triggers the freeze.

---

## 3. Phases 3 and 4 explicitly deferred to Q3 in writing, shared with Dor

**Status:** ⏳ Awaiting Dor acknowledgement

**Done:**
- Plan §Implementation Phases names Phase 3 (Linear drafting queue) and Phase 4 (fix-prioritization copilot) as Q3.
- Plan §Stress Test repeats the deferral: "Phases 3–4 do not move into Q2 under any condition."
- Charter §5 Loop 3 names "Q3 only."
- This checklist (§13) is the artifact for Dor to acknowledge.

**Open:**
- Dor acknowledgement reply.

---

## 4. CON spreadsheet surface and MCP capability gaps in charter and gold set

**Status:** ✅ Done

**Done:**
- Charter §2 names "Spreadsheet AI (CON- surface) — first-class, not afterthought" and "MCP capability gaps as surfaced via Assistant interactions."
- Plan §Data Flow includes CON and MCP as first-class intake sources.
- Loop 0 inventory §3 includes Sage People (AI-301) as a capability/coverage example.
- Gold set composition (`findings/2026-05-24_gold_set.md`, this build) draws CON-3064, CON-3141 explicitly.

---

## 5. Approval-queue path is `/findings/agent_queue/` with SLA in charter

**Status:** ✅ Done (path defined, README to follow in §issue-governance build)

**Done:**
- Charter §8 names `/findings/agent_queue/` and 24-hour weekday review SLA.
- Charter §10 forbids posting to Slack/Linear/customers in Q2.

**Open:**
- `findings/agent_queue/README.md` not yet created — it will be produced in the issue-governance step of this build.

---

## 6. Sony / P1 hard-down memo SLA (2-hour emit, 4-hour Dor page) acknowledged by Dor

**Status:** ⏳ Awaiting Dor acknowledgement

**Done:**
- Charter §8: "Sony, Crunchyroll, or any P1 hard-down event: agent emits a memo to `/findings/agent_queue/incident_<date>.md` within 2 hours of detection. Omri pages Dor within 4 hours."
- Plan §Output Handling, SLA, And Privacy: same wording.

**Open:**
- Dor acknowledges the page-after-4-hour expectation. This is on him (he is the on-call escalation). Async ack is fine.

---

## 7. Cluster-and-dedupe + bug-vs-systemic rules drafted

**Status:** ✅ Done

**Done:**
- Charter §9: cluster by `(failure_mode, action_type, tenant)` before any volume number; report `unique_investigations` and `clustered_failure_events`.
- Charter §7: bug-vs-systemic rule = `systemic` only if (a) ≥2 tenants OR (b) ≥2 incidents on same primary failure mode OR (c) named in a Grain call.
- Origin: `findings/linear_sweep.md` documented dup-batches.

---

## 8. Privacy rule: no verbatim user prompts in published findings

**Status:** ✅ Done

**Done:**
- Charter §8: "Published findings include tenant IDs and user emails already documented in the repo. No verbatim user prompts or new personal identifiers appear in published artifacts. Raw chat content stays out of the repo."
- Charter §10: forbidden behavior includes "Storing raw chat content or user-prompt verbatim outside the repo."

---

## 9. Reporter-concentration guard wired into the policy

**Status:** ✅ Done

**Done:**
- Charter §7: "Any auto-created issue whose sole supporting reporter is Jonah Peterson is downgraded to Level 2 (human approval) regardless of precision."
- Charter §7 names the rationale: ~45% Linear-signal share. Source: `findings/2026-05-15_consolidated_issues_full.md`.
- Plan §Issue-Raising Policy: same rule.

---

## 10. First eval pass runs on the 30 confirmed-classification issues before any Level 2 draft

**Status:** ⏳ Pending Phase 2 start

**Done:**
- Gold set composition specified: 30 confirmed + 10 Neon wins + 20 silent-churn analogs + 20 Datadog facts (plan §Evaluation System For The Agent Itself).
- Confirmed classifications identified in `findings/linear_sweep.md` and the consolidated-issues-full artifact.
- Binary grading criteria drafted in `context/10_Eval_Harness.md` (this build).

**Open:**
- Eval pass not yet run. Gating: Loop 0 §5 must produce the per-concept coverage table first; otherwise the gold set risks duplicating existing eval work.
- After first pass, results land in `findings/<date>_classifier_eval_pass1.md` with binary scores per item.

**Threshold:**
- ≥85% agreement with Omri on classification.
- ≥90% precision on "draft Linear issue" recommendation.
- No Level 3 auto-create until two consecutive weeks above threshold (plan §Evaluation).

---

## 13. Sign-off section (for Dor)

The three items needing Dor's explicit ack:

| # | Item | Ask |
|---|---|---|
| 3 | Phases 3–4 are Q3, not Q2 | "I confirm the agent does not draft Linear issues in Q2 and does not produce a fix-prioritization memo in Q2." |
| 6 | P1 incident SLA | "I will page on the 4-hour escalation if Omri sends a Sony/Crunchyroll/P1 incident memo." |
| 2 | Time cap (informational, not Dor's call) | "I see the ≤1 day/week cap. If Omri breaches two weeks in a row, the agent freezes at Phase 1." |

Sign-off is async: Dor replies "ack" on a Slack DM with a link to this artifact. No meeting is required.

If Dor declines or modifies any item, the modified version is captured in this section and the affected gate updates above.

---

## 14. What changes if any gate fails

- Gate 1 fails (Loop 0 §5 unfillable from inspection alone): allowed to schedule a 30-minute conversation with whoever owns the eval surface, but only after the inspection has been completed and gaps named precisely. Phase 2 still gated on the conversation outcome.
- Gate 2 fails (cap breached two weeks): Phase 2 frozen; agent stays at Phase 1. No exception in Q2.
- Gate 3 fails (Dor wants Phase 3 in Q2): plan §Stress Test third assumption escalates. Omri requires written sign-off that Sony false-confirmation P0 is downgraded; that is itself a P9 trust risk and should be pushed back on.
- Gate 6 fails (Dor cannot commit to 4-hour page): SLA renegotiated in writing before Phase 1 starts; agent does not produce P1 incident memos until SLA is confirmed.
- Gate 10 fails (precision <85%): no Level 2 drafts allowed; agent stays at Level 0/1 only. Gold set rebuilt from the disagreement set in Q3.

---

## 15. What this is NOT

- Not a Dor sign-off. Sign-off happens when §13 is filled in.
- Not a launch order. Phase 1 starts only when gates 1, 2, 3, 6 are all green.
- Not a one-time artifact. Updated when any gate state changes.
