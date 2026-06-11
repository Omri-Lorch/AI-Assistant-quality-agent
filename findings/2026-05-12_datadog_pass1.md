# Datadog Pass 1 — AI Assistant Telemetry Inventory

> Phase 1 — Assistant Quality Discovery
> Date: 2026-05-12
> Method: Datadog MCP — service catalog, log reconnaissance, monitor/dashboard search, LLM Obs probe
> This is a reconnaissance pass. No high-cardinality queries run.

---

## What this tells us

- A satisfaction analyzer (`ai_assistant_conversations`) is already running in prod — but **Sony has zero entries in 180 days**, meaning the tenant most critical to this review is invisible to the main quality metric.
- Four quality dashboards exist (Quality Overview, Satisfaction & Governance, Agent Deep Dive, Conversation Analysis), with live KPIs for satisfaction rate, verification pass rate, agent failure rate — more instrumentation than Linear implied.
- **False confirmation has no dedicated metric.** The dashboards measure whether the AI's response was satisfying to the user — not whether the claimed backend action actually executed. The core failure mode driving Phase 1 is unmeasured.
- Model version is NOT in standard service logs. The Sonnet regression hypothesis (CON-3064) cannot be tested from Datadog without accessing LLM Obs spans directly — and 293 "No LLMObs-generated span found" errors/week suggest LLM Obs is partially broken.
- Sony (tenant_id `6798bd5282c47c0acc1060a0`, Michael_Melo@spe.sony.com) is **still active** as of May 11 2026 — most recent request yesterday.

---

## Section 1 — Service inventory

| Service | Team | Env | Notes |
|---|---|---|---|
| `ai_assistant_service` | ai | prod + dev | Primary API backend. 97k+ log events/7d in prod. Version v1.32.0. Handles chat, spreadsheet, access profile, governance actions. |
| `ai_assistant_conversations` | — | prd | Conversation satisfaction analyzer. Only 134 log events/7d. Source tag: `ai_assistant_analyzer`. |
| `browser_agent_service` | — | — | Likely handles Browser Assistant / integrated-app path. Not queried further. |
| `partner_agent_service` | — | — | Partner integrations agent path. |
| `proactive_agent_service` | — | — | Proactive AI/suggestions path. |
| `bedrock_agent` | — | — | AWS Bedrock agent. Separate from Azure OpenAI path. |
| Azure OpenAI | — | — | Three endpoints: `azure-open-ai-linx.openai.azure.com`, `azure-open-ai-linx-west-us.openai.azure.com`, `azure-open-ai-access-managment-west-us-3.openai.azure.com`. Plus `api.openai.com` (direct). |

**CON- vs AI- surface fork resolution:** Both flow through `ai_assistant_service`. Tool routing logic inside the service distinguishes workloads: `SpreadsheetProcessingAction` handles CON- (spreadsheet connector), `ScheduleReportAction` / `ExecuteGovernanceActionAction` / etc. handle AI- (chat surface). One service, multiple tool paths. *Who to confirm with: Shon/Amir.*

---

## Section 2 — Logging surface

### `ai_assistant_service` log attributes (confirmed present)

| Attribute | Tag/Field | Notes |
|---|---|---|
| Tenant ID | `tenant_id` | Present on every log entry |
| Tenant name | `tenant_name`, `params.tenant_name_str` | Present |
| User email | `params.user_context.email_str` | ✅ Usable for per-user scoping (e.g. `Michael_Melo@spe.sony.com`) |
| HTTP method + status | `http.method`, `http.status_code` | Standard |
| Endpoint path | `params.path_str` | Present (e.g. `/chat_request`, `/sessions`) |
| Processing time | `params.processing_time_seconds_float` | Present |
| App version | `version` tag | Present (v1.32.0) — this is app version, NOT model version |
| Trace ID | `trace_id` | Present |
| Error class | `error.*` (in error logs) | Present for agent failures |
| Query execution time | `params.execution_time_seconds_float` | Present in `warn` logs when threshold exceeded |

### `ai_assistant_conversations` log attributes (confirmed present)

| Attribute | Field | Notes |
|---|---|---|
| Session ID | `session_id` | Present |
| Tenant | `tenant` | Present (as tag AND attribute) |
| Satisfied | `satisfied` | `true` / `false` |
| Verdict | `verdict` | `satisfied` / `not-satisfied` |
| Topic | `topic` | Categorical: `spreadsheet_processing`, `access_graph_investigation`, `access_profile_creation`, `documentation_retrieval`, `custom_issue_generation` |
| Certainty level | `certainty_level` | `high` / `medium` |
| Conversation summary | `conversation_summary` | LLM-generated summary of the exchange |
| Reasoning | `reasoning` | LLM-generated reasoning for the verdict |
| Turn IDs | `turn_ids` | Array — can be correlated back to the session |

---

## Section 3 — Specific signals

| Signal | Status | Location | Notes |
|---|---|---|---|
| a. Tool call invocations | ✅ Shipped | `ai_assistant.tools_selection{tool_type}` metric | Tool type distribution visible |
| b. Tool call success/failure | ✅ Partial | `ai_assistant.agent.success`, `ai_assistant.agent.failure{exception_type}` | Covers agent-level outcome, NOT backend action outcome |
| c. Final response to user | ✅ Partial | `ai_assistant_conversations` logs (satisfied verdict) + LLM Obs | Satisfaction is a proxy, not the actual response content |
| d. Trace linking | ✅ Shipped | `trace_id` in service logs; `@trace_id` in LLM Obs | Can link request → tool call → response |
| e. Per-tenant / per-user tagging | ✅ Shipped | `tenant_id`, `tenant_name`, `params.user_context.email_str` | Sony scopeable via email or tenant_id |
| f. Session / conversation ID | ✅ Shipped | `session_id` in conversations service | Present |
| g. Error types | ✅ Shipped | Error log patterns | MaxIterationError, CancelledError, AQL errors, Pydantic, LLM failed, timeout — 48 distinct error patterns/7d |
| h. Model version per request | ❌ Not in logs | LLM Obs spans (if working) | App `version` tag is service version, not model. Cannot currently test Sonnet regression hypothesis. |
| i. Latency metrics / SLOs | ✅ Shipped | `universal.http.server` P95 monitor; LLM Obs avg+p95 duration; `processing_time_seconds_float` in logs | Latency monitor at >1 min P95 |
| j. Session/chat counts | ✅ Shipped | `ai_assistant.conversations` metric | Used in satisfaction KPI |

**FALSE CONFIRMATION GAP (critical):** No metric or log measures whether a claimed backend action (report created, schedule set) actually succeeded. `ai_assistant.agent.verification{verdict:valid/invalid}` exists (a verification pass rate KPI is in the dashboard) — but it's unclear whether this verifies backend execution or LLM response format. *Who knows: Shon / Amir Ben Ami.*

---

## Section 4 — Surface fork

**Conclusion: one service, two workloads, routed by action type.**

`ai_assistant_service` handles all requests. The action type dispatcher routes:

| Action type | Surface / ticket prefix |
|---|---|
| `SpreadsheetProcessingAction` | CON- (spreadsheet connector) |
| `ScheduleReportAction`, `ExecuteGovernanceActionAction` | AI- (chat / actions) |
| `AccessProfileCreationAction`, `CustomIssueGenerationAction`, `JITPolicyCreationAction`, `ChartVisualizationAction` | AI- (chat surface capabilities) |

An `FormatFinalAnswerAction` type was seen failing with "Unsupported action type" — meaning the LLM can produce action types the dispatcher doesn't handle, which silently fails. This is a **capability gap / silent refusal** failure mode in the error logs.

*Confirm with Shon that this routing is correct before citing externally.*

---

## Section 5 — Sony tenant scoping

- **Canonical tenant_id:** `6798bd5282c47c0acc1060a0`
- **Active users confirmed in prod logs:**
  - `Michael_Melo@spe.sony.com` — last seen May 8 2026
  - `YiZhe_Teo@spe.sony.com` — last seen May 8 2026
  - `sonypictures@linx.admin` — last seen May 11 2026 (admin account)
- **Sony in satisfaction analysis:** Zero entries in `ai_assistant_conversations` over 180 days. Sony is excluded from — or predates — the satisfaction analyzer. The main quality metric does not cover the customer driving Phase 1.
- **Usage concentration:** Cannot determine from this pass whether Sony usage concentrates on Melo alone. Requires a count query against the full 90-day log window with `@params.user_context.email_str` grouping.

---

## Section 6 — Sony RCA artifacts

No dedicated Datadog dashboard or notebook found specifically for the Sony incident. The `ai_assistant_service` version tagging (`version: v1.32.0`) enables future correlation between deployments and incident timelines. The AI-302 latency regression (30s → 3min) would be visible in the `processing_time_seconds_float` log attribute or the P95 latency monitor — but no historical artifact from that specific incident was found in this pass.

---

## Section 7 — Monitors

| Monitor | Status | Query summary | Owner |
|---|---|---|---|
| Assistant P95 latency > 1 min | OK (muted, part of composite) | `p95:universal.http.server > 60` on POST /chat_request | Amir Ben Ami |
| [Shadow] Assistant P95 latency composite | OK | Composite of latency + request count monitors | Amir Ben Ami |
| [Shadow] 50% error rate | OK | Error rate composite | Amir Ben Ami |
| LLM Obs AVG latency > 1:40 min | OK | LLM Obs `@ml_app:ai_assistant @name:assistant_e2e` avg duration | Amir Ben Ami |
| No agent metrics for 48h | OK | `ai_assistant.observation_per_turn.avg <= 0` | Amir Ben Ami |
| **Agent failure rate ≥5 in 5 min** | OK | `ai_assistant.agent.failure{!exception_type:MaxIterationError}` | Shawn Shchory |

**Two observations:**
1. All alerting monitors are in "Shadow Mode" or "Muted" — no monitor is currently paging anyone on latency or error rate. Availability issues that would have matched AI-502 / AI-512 (Sony hard-downs) would NOT trigger an alert today.
2. The failure rate monitor explicitly **excludes** `MaxIterationError` — meaning the most common runaway-agent failure silently never alerts.

---

## Section 8 — Dashboards

| Dashboard | ID | Purpose |
|---|---|---|
| AI Assistant – Quality Overview | 5d8-ncz-wzb | 5 KPIs: satisfaction rate, first-pass resolution, verification pass rate, agent failure rate, step error rate |
| AI Assistant – Satisfaction & Governance | if6-umg-pex | Satisfaction over time by tenant/topic; governance preview verification by action type, failure reason, tenant |
| AI Assistant – daily Conversation Analysis | y6i-ff7-6tr | Not pulled in this pass |
| AI Assistant – Agent Deep Dive | uip-ses-mw6 | Not pulled — contains iteration convergence, tool call patterns, timeout escalation |
| AI Powered Spreadsheet | vrx-bgp-gm7 | Not pulled — CON- surface |

**Full Quality KPI set (live, from dashboards):**
- Satisfaction rate: `ai_assistant.conversations{satisfied:true/false}` by tenant
- First-pass resolution rate (≤2 iterations): `ai_assistant.agent.success{iterations:1} + {iterations:2}` / total
- Verification pass rate: `ai_assistant.agent.verification{verdict:valid/invalid}`
- Agent failure rate: `ai_assistant.agent.failure` / (success + failure)
- Step error rate: (timeout + content_violation) / total

---

## Section 9 — LLM Observability status

LLM Obs (`@ml_app:ai_assistant`) is **configured and live** — the latency monitor and all dashboard trend charts reference it. However:

- Querying LLM Obs spans via the standard APM spans API returns **zero results** — LLM Obs data lives in a separate index not reachable via `search_datadog_spans`.
- **293 "No LLMObs-generated span found" errors in 7 days** in prod logs (`ddtrace.llmobs._llmobs` warnings) — a significant portion of agent runs are NOT being traced through LLM Obs, meaning the quality dashboard charts have coverage gaps.
- Model provider is a dashboard template variable (`$model_provider`), suggesting it IS captured in LLM Obs traces — but it cannot be verified without direct LLM Obs query access.
- The LLM Obs `@name:assistant_e2e` span name is confirmed in the latency monitor query — this is the root span representing a full user request.

---

## Section 10 — Error taxonomy from prod logs (7d)

Top patterns in `service:ai_assistant_service status:error env:prod`:

| Pattern | Count | Failure mode |
|---|---|---|
| `Failed to export … error code: …` | 411 | Broken artifact handoff |
| `No LLMObs-generated span found` | 293 + 198 + 190 = 681 | Telemetry gap (LLM Obs coverage) |
| `exception while [action]` | 279 | Agent / tool exception |
| `error while processing request` | 249 | Generic |
| `AISpreadsheetProcessingTool - Error` | 118 | Broken artifact handoff / CON- surface |
| `AISpreadsheetProcessingTool - MaxIterationError (10 iterations)` | 17 | Compound failure |
| `Agent reached 3 timeout errors` | 4 | Hard down / latency collapse |
| `FormatFinalAnswerAction: Unsupported action type` | 3 | Capability gap / silent refusal |
| `LLM failed to respond` | 2 | Hard down |
| `MaxIterationError (10 iterations)` (non-spreadsheet) | 8 | Compound failure |

Export errors (411) are the single largest error class — consistent with broken artifact handoff being the most frequent infra-level failure mode from the Linear sweep.

---

## What this changes for the plan

1. **False confirmation is still unmeasured.** The most important gap for the Dor one-pager. `ai_assistant.agent.verification` exists and should be audited immediately — if it verifies backend execution (not just response format), it may be partially addressing this. If not, this is the P0 instrumentation requirement.

2. **Sony is invisible to quality measurement.** The satisfaction analyzer covers jll_inc, monday, achieve, calprivate_bank, naf — not Sony. Phase 1 cannot produce a Sony-specific quality baseline without a separate query against raw service logs or a targeted Datadog notebook.

3. **Monitoring is in shadow mode.** No alert fires on latency or error rate in production. Hard-down events (AI-502, AI-512) would go undetected. This is a separate reliability stream from quality — but it's a live gap.

4. **LLM Obs is partially instrumented.** 681 errors/week from the LLM Obs SDK mean model version, token cost, and per-span quality signals are not captured for a material fraction of requests. The Sonnet regression hypothesis requires fixing LLM Obs coverage before it can be tested.

5. **First-pass resolution rate and verification pass rate are new KPIs** not visible in Linear. These are better leading indicators of quality than satisfaction rate. Worth pulling their current values before the Dor meeting.

---

## Who to ask

| Question | Ask |
|---|---|
| Does `ai_assistant.agent.verification` verify backend execution or LLM format? | Shon |
| Why is Sony excluded from the satisfaction analyzer? | Amir Ben Ami |
| Why are all latency/error monitors in shadow/muted state? | Amir Ben Ami |
| LLM Obs span data access (model version, per-trace quality) | Amir Ben Ami |
| CON- vs AI- tool routing confirmation | Shon |
