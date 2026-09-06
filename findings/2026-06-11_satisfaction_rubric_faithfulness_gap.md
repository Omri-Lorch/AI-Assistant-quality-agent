# Daily Satisfaction Rubric Cannot See False Confirmation

> Date: 2026-06-11
> Owner: Omri
> Action level: 1 — measurement-gap finding (Q2 ceiling)
> Failure mode mapped: false confirmation (Sony's named failure) — and the broader "loud customer signal vs. silent quality bug" trust dynamic
> Source: empirical PMs Agent inspection, June 11
> Eval / metric mapping: none exists today; this finding IS the gap

---

## What this tells us

- The daily LLM-as-judge job grades user satisfaction, not assistant faithfulness; the rubric has no criterion for "did the claimed action actually happen" or "did the cited source support the claim."
- The rubric explicitly counts user silence as satisfaction, which is exactly the false-confirmation pattern: assistant says "I scheduled the report," user trusts it, conversation ends, score = satisfied.
- The `ai_assistant.conversations` GAUGE metric is silently filtered to `certainty_level == "high"`, biasing the headline number away from the ambiguous cases that include false confirmation.
- `jonah_sandbox` is on the prod exclude-list of the daily analyzer, so ~45% of Linx's known issue volume is structurally outside the only daily LLM-grading job.
- Net: the daily analyzer is technically correct ("we run evals daily" — Niv, Apr 9) and substantively misleading. It cannot detect the failure that lost Sony's trust.

---

## 1. The rubric

Source: `tools/scripts/ai_assistant_analyzer/prompts/sentiment_rating_prompt.j2` (PMs Agent inspection, 2026-06-11).

System prompt: *"You are an expert at analyzing conversational AI interactions to determine user satisfaction."*

Grading axes (the rubric, verbatim):
- "Indicators of Satisfaction" — assistant addresses the request, provides actionable info, conversation concludes naturally, user expresses acceptance, **"Sometimes also a lack of response, while the assistant seemed to answer the question is an indicator of satisfaction."**
- "Indicators of Dissatisfaction" — user repeats request, assistant misunderstands intent, incomplete info, abrupt ending, user expresses frustration, assistant apologizes.

Output: `verdict ∈ {satisfied, not-satisfied, unclear}`, `certainty_level ∈ {low, medium, high}`, free-text reasoning, free-text summary.

Triggered: GitHub Actions cron `0 0 * * *` (daily at 00:00 UTC), entry point `analyze_ai_assistant_tool_executions.py`, against prod Doppler config, with `--send-datadog` always on. Outputs land in Datadog logs (`ddsource: ai_assistant_analyzer`), Datadog metrics (`ai_assistant.conversations`), and Slack `#ai-agent-questions`.

---

## 2. Why this cannot detect false confirmation

False confirmation per the charter §4: *"claimed action ≠ actual action."*

Walk Sony's AI-587 through the rubric:

- Mike asks for 6 GitHub scheduled reports.
- Assistant confirms all 6 are created.
- Mike doesn't push back in-session — he checks later.
- Conversation ends.

Apply the rubric:
- "The assistant directly addresses the user's request, even if the user don't further respond" → satisfied.
- "The conversation naturally concludes without repeated requests" → satisfied.
- "Sometimes also a lack of response, while the assistant seemed to answer the question is an indicator of satisfaction" → satisfied.

**Verdict: satisfied. Probably high certainty.** Mike's actual experience that day: assistant claimed success, none ran. He filed the ticket later — outside the 24h pull window for that conversation.

The rubric is structurally blind to in-conversation false confirmation. Faithfulness (did the claimed action actually happen?) is not part of the criteria. Per Eugene Yan's framing in `context/07_Quality_Agent_Charter.md` lineage, faithfulness and helpfulness are separate; this rubric measures only the latter.

---

## 3. The certainty filter compounds the problem

`tools/scripts/ai_assistant_analyzer/metrics_reporter.py` ships the `ai_assistant.conversations` GAUGE metric only when `certainty_level == "high"`. Logs are not filtered. Per PMs Agent inspection (2026-06-11).

Implications:
- Dashboards that read the metric (likely most KPI widgets) under-represent the ambiguous and low-certainty cases.
- False-confirmation conversations tend to be ambiguous from the rater's seat: assistant claims success, user trusts it, no resistance, no apology. The rater's prompt itself instructs "If the conversation is ambiguous, use the 'unclear' verdict" — which then gets filtered if certainty is anything but high.
- Net: Sony-class failures, even if the rater encountered them, would tend to be filtered out before reaching the satisfaction-rate KPI on dashboard `5d8-ncz-wzb`.

This is independent of the rubric problem. Both stack.

---

## 4. The Jonah Sandbox exclusion compounds it again

`analyze_ai_assistant_tool_executions.py` excludes the following tenants in prod (PMs Agent inspection, 2026-06-11):

- `linx`
- `nickel__test_tenant`
- `test_tenant_prod`
- `jonah_sandbox`

Plus a user-level filter: any session where `user_id` is null OR contains the substring `linx` is dropped.

Jonah Sandbox is ~45% of Linear signal in the consolidated issue list (`findings/2026-05-15_consolidated_issues_full.md`). Every CON ticket Jonah filed — including CON-3141 ("Hallucinates fixed conversion, didn't change anything — reporting since January") — is filed FROM jonah_sandbox tenant. The daily rater never sees those conversations.

Implications:
- The agent charter's reporter-concentration guard (Jonah-only ⇒ cap at Level 1) was framed as "amplification risk." It's worse: Jonah Sandbox is Linear-only signal. Datadog has no satisfaction or sentiment data on it.
- ~45% of our known failure surface cannot be measured by the only daily LLM-grading job.
- Any agent (including this one) that uses the satisfaction analyzer as ground truth structurally cannot cover this surface.

---

## 5. Three stacked reasons, one finding

| Layer | Effect | Severity |
|---|---|---|
| Rubric grades helpfulness, not faithfulness | False confirmation is invisible by design | High |
| GAUGE metric filters to `certainty_level == "high"` | Ambiguous cases (where false confirmation lives) are filtered out before dashboards | Medium |
| `jonah_sandbox` and `linx*` user filters drop ~45% of known failure surface | The job has no signal on a major reporter cluster | High |

Each layer alone is a Level 1 measurement-gap finding. Together they explain — at the prompt level, not the architecture level — why Sony false confirmations went unmeasured for 6+ months despite a daily LLM-as-judge job running the entire time.

---

## 6. What would prove a fix worked

Three independent measurements, one for each layer:

| Layer | Measurement | Threshold |
|---|---|---|
| Rubric | Add a faithfulness criterion: when the assistant claims a mutating action succeeded, the rater checks (or flags as unverifiable) whether the backend state matches | Faithfulness verdict on ≥80% of mutating-action conversations |
| Metric filter | Either drop the `certainty_level == "high"` filter on the GAUGE metric, OR emit a parallel un-filtered metric, OR rebuild dashboards on the log facet | All four AI Assistant dashboards reading the un-filtered surface |
| Tenant filter | Either include `jonah_sandbox` (and explicitly tag it `internal:true`) OR build a parallel sandbox-only analyzer | Jonah Sandbox conversations appear in Datadog with verdict + topic, even if separated by tag |

The first one is the highest leverage. It is a prompt change to one Jinja template (`sentiment_rating_prompt.j2`) plus one orchestrator change to either run the rater twice (helpfulness + faithfulness) or to extend the JSON output format. No architecture change. No new infrastructure.

---

## 7. Suspected owner

The `tools/scripts/ai_assistant_analyzer/` path has no CODEOWNERS entry per PMs Agent inspection (2026-06-11). The only CODEOWNERS rule that touches the surface is `/.github/ @linx-security/devops`, which covers the workflow YAML — not the Python.

Owner candidates:
- Niv (CPO) — implicitly owns "we run evals daily." If the rubric ships under that name, his organization is the natural home.
- Shawn — corrective owner on the AI-627 OpenLoop RCA (`findings/FINDINGS.md`), already named for AI-behavior-on-immature-data work.
- The AI team broadly — if no one is named, the missing CODEOWNERS entry is itself a Level 1 governance finding.

The agent does not assign the owner. It surfaces the gap and the owner candidates; Omri owns the conversation.

---

## 8. Decision path

Per `context/09_Issue_Raising_Policy.md` §2:

1. Not a P1 hard-down, no incident memo.
2. Not synthetic.
3. Eval-gates-draft check: this finding IS a measurement-gap. Action level forced to "1 + measurement-gap" by the rule. ✓
4. Multi-source: Datadog Pass 1 + PMs Agent inspection + Sony Linear cluster + Slack channel finding. Not single-source. ✓
5. Reporter concentration: not Jonah-only (Sony, Mike Melo, plus telemetry) → no guard. ✓
6. Bug-vs-systemic: ≥2 tenants (Sony + Crunchyroll silent + OpenLoop) AND named in Grain (`findings/2026-05-12_grain_sony.md`) → systemic. ✓
7. Silent-churn trigger fired? OpenLoop pattern matches, but this finding is broader than silent-churn — it's a structural measurement gap.
8. Loud-signal auto-create candidate? Telemetry-coverage gap qualifies. Q2 ceiling: Level 1.

Decision: Level 1 (draft finding). No Level 2 in Q2 even if the threshold cleared, because this is a process/measurement question, not a single-bug fix.

---

## 9. Stress test

Weakest assumption: that adding a faithfulness criterion to the rubric is technically simple. The rater currently has no access to backend-action verification — it reads conversation text. To grade faithfulness on a mutating action, it would either need to check Arango for the claimed action's backend state (e.g., did the `ScheduleReport` row appear?), or it would need a separate post-action verifier. That's not a one-PR change. Realistic shipping shape: a v1 that grades faithfulness on `unverifiable` for mutating actions (better than scoring them satisfied), and a v2 that adds backend checks per action type.

Second weakest: that ~45% of the surface being outside the analyzer is decisive. Jonah Sandbox is internal — filtering it has a defensible reason (don't grade Linx employees against Linx employees). The more honest framing: Linx has no production-quality signal from any internal-eval surface, and Jonah's Linear-filed issues from Sandbox are exactly the canary cohort that would have caught CON-3141 four months earlier than it was caught.

Third weakest: that the GAUGE metric filter is the dashboard data source. Confirmed pending: a 30-second Datadog UI click on `5d8-ncz-wzb` to read the verification pass rate widget query. If the dashboards read the log facet, the metric filter doesn't bite the headline number; the bias is then only in alerts and downstream consumers.

---

## 10. What this is NOT

- Not a critique of Niv personally. The Apr 9 Grain quote ("we run evals daily") was technically accurate. The rubric pre-dates the Sony trust crisis and was not designed to catch false confirmation.
- Not a request to remove the daily analyzer. It's useful for what it measures (helpfulness). The fix is additive (faithfulness criterion), not subtractive.
- Not a Phase 2 deliverable. This is an evidence artifact for the Q2 false-confirmation P0 work owned by Omri. The Quality Agent's own Phase 2 classifier work continues separately.
