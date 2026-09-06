# Evidence Pipeline — Quality Agent

> Owner: Omri
> Cadence: read on every Loop 1 / Loop 2 run
> Source plan: `/Users/omrilorch/.cursor/plans/quality-agent-plan_15f17652.plan.md` §Data Flow
> Charter: `context/07_Quality_Agent_Charter.md`

This document specifies the agent's intake. Eight first-class sources, one normalized evidence record schema, two dedupe passes, and a binding cluster step before any volume number is reported.

---

## 1. Sources (binding, in priority order)

| # | Source | Cadence | Why first-class |
|---|---|---|---|
| 1 | Linear | Daily | Primary work-tracking surface; `findings/2026-05-15_consolidated_issues_full.md` is built on it. |
| 2 | Slack | Daily | Real-time customer escalations and SE/CS observations; `findings/2026-05-12_slack_ai_agent_questions.md` shows live signal. |
| 3 | Datadog | Daily | Production telemetry; the only quantitative truth surface. |
| 4 | Grain | Weekly | Customer call transcripts; `findings/2026-05-12_grain_sony.md` is the strongest single piece of evidence in this repo. |
| 5 | CON spreadsheet surface | Daily | 17/108 known issues are CON; treated as separate failure surface in synthesis. |
| 6 | MCP capability gaps | Weekly | OpenLoop UAR-by-entitlement gap was MCP-only and never reached Linear. |
| 7 | Notion | Monthly | Durable docs (PRDs, internal eval notes); rare but high-signal. |
| 8 | CS / CRM lost-deal notes | Monthly | OpenLoop's "lost POV" originated as a verbal Manpreet account; silent-churn detection requires this surface. |

The order matters: a single Slack permalink that names a Linear ID downgrades to "echo of Linear evidence", not a separate source.

---

## 2. Normalized evidence record schema

Every signal — regardless of source — is normalized into the schema below before any classification or aggregation. Storage: dated YAML or JSON-lines file in `findings/agent_queue/raw/<date>.jsonl`.

```yaml
evidence_id: <stable hash of source + source_id>
source: linear | slack | datadog | grain | notion | con | mcp | crm
source_id: <Linear-ID | Slack-permalink | Datadog-query-hash | Grain-call-id+ts | Notion-page-id | CON-row-ref | MCP-tool/capability | CRM-account-id>
captured_at: <ISO timestamp when the agent saw it>
event_at: <ISO timestamp when the failure or signal happened>
tenant: <tenant slug>          # "unknown" allowed; "n/a" if not tenant-scoped
account: <named customer>      # "unknown" allowed
reporter:
  name: <if available>
  role: SE | CS | PM | Eng | Customer | Unknown
  is_jonah: true|false         # for the reporter-concentration guard
inferred_failure_mode: <vocab>
secondary_failure_modes: []
confidence: high | medium | low
confidence_reason: <one line>
verbatim_quote: <≤200 chars, no new PII>
verbatim_source_ref: <where to look it up; not the quote itself if licensing is unclear>
related_evidence_ids: []        # populated in dedupe step §4
in_scope: true | false          # Charter §2; out-of-scope items still recorded but not classified
action_level_recommendation: 0 | 1 | 2
notes: <one paragraph max>
```

Schema rules:
- `inferred_failure_mode` must be from the vocabulary in `context/07_Quality_Agent_Charter.md` §4. New modes are not invented at intake.
- `confidence: high` requires ≥2 sources or ≥1 customer-tier-2 source (Sony/Crunchyroll/named POV).
- `verbatim_quote` is ≤200 characters. Anything longer is summarized; the source link is the source of truth.
- `is_jonah` is computed because the Jonah guard depends on it (Charter §7).

---

## 3. Source-specific intake rules

### 3a. Linear

- Boards: AI, CON, MCP, FEA. Add boards on demand if a new product surface produces Linear signal.
- Filters: labels containing `ai-assistant`, `assistant`, `quality`, `eval`; customer names in title/description.
- Pull cadence: daily delta vs. last run.
- Map: `Linear-ID → source_id`; reporter from `assignee` and `creator`; tenant from labels or description regex.
- Dedupe note: a Linear comment that links a Slack permalink is *not* a separate source; the Linear issue stays the source of record.
- Out-of-scope items (e.g., Autopilot internals) are recorded with `in_scope: false` and no further classification.

### 3b. Slack

- Channels: `#ai-agent-questions`, plus any channel surfaced in `findings/2026-05-12_slack_ai_agent_questions.md` and weekly Loop 1 sweeps.
- Keywords: AI Assistant, "wrong," "clunky," "dormant," "scheduled report," "timeout," "Sonnet," "model upgrade," ❌, "no answer," tenant slugs (sony, crunchyroll, openloop, achieve, peloton, discount tire), customer names from POV cohort list.
- Pull cadence: daily delta. Slack permalinks are stable; use them as `source_id`.
- Echo rule: if a Slack message links a Linear ID, the evidence record's `source_id` is still the Slack permalink, but `related_evidence_ids` references the Linear ID and the dedupe step (§4) marks the Linear record as primary.
- PMs Agent posts: tagged `is_pm_agent: true`; treated as derived signal, never as primary.

### 3c. Datadog

- Dashboards: per `findings/2026-05-12_datadog_pass1.md`. Add the "Agent Deep Dive" dashboard on the next pull.
- Metrics: not-satisfied rate per tenant, agent failures by `exception_type`, latency P95, export errors, `ai_assistant.agent.verification` pass rate, LLM Obs coverage gap rate, model-version coverage.
- Pull cadence: daily delta. `source_id` = stable hash of `(metric_name, tag_set, window)`.
- A Datadog signal is `event_at: yesterday` even when captured today; do not backdate the spike date.
- Telemetry-gap signals are themselves evidence (Charter §6 eval-gates-draft). Example: "model_version coverage <50% after deploy on date X" is a Level 1 finding.

### 3d. Grain

- Pull cadence: weekly. Customer-call transcripts are not high-volume.
- Source_id: `(grain_call_id, segment_start_timestamp)`.
- Tenant: from call metadata.
- Verbatim_quote: ≤200 chars, customer-attributed only (e.g., Mike Melo). Internal quotes from Linx employees are summarized, not quoted, unless they appear in a published artifact already.

### 3e. CON spreadsheet surface

- Watched range: tabs and columns specified in CON ticket bodies that the agent has access to. If access is gated, `findings/agent_queue/raw/<date>.jsonl` records the access gap as evidence in itself.
- Source_id: `(CON-ticket-id, tab, column)`.
- Failure modes most common on CON: false confirmation (CON-3141), inconsistency (CON-3064 attributes a regression to "the Sonnet upgrade"), broken artifact handoff.
- Pull cadence: daily.

### 3f. MCP capability gaps

- Detection rule: a customer asks for capability X via MCP, the MCP server does not expose X, and the Assistant either silently refuses or fabricates. Source signals come from Slack and Grain references, not MCP itself (MCP doesn't emit a "capability gap" event).
- Source_id: `(mcp_tool_name | mcp_capability_string, tenant)`.
- Pull cadence: weekly. Combined with the OpenLoop pattern: any POV tenant referencing a capability the MCP doesn't expose is a Level 1 finding immediately.

### 3g. Notion

- Watched workspaces: Linx product, Linx engineering, AI domain pages.
- Pull cadence: monthly. Look for new PRDs, eval notes, postmortems.
- Source_id: `(notion_page_id, last_edit_ts)`.

### 3h. CS / CRM lost-deal notes

- Watched: closed-lost opportunities in the past 90 days where the deal notes mention "AI Assistant", "Assistant", "Linx AI", or any specific failure mode.
- Source_id: `(crm_opportunity_id)`.
- Pull cadence: monthly (silent-churn detection is the primary use case; daily is overkill).
- This is the only source that catches OpenLoop-class events.

---

## 4. Dedupe — two passes (binding before counting)

### Pass 1: identity-level dedupe

Same `source_id` collapses to one evidence record. The latest `captured_at` wins; previous fields are kept in a `history` field but not exposed in counts.

### Pass 2: investigation-level cluster

Cluster evidence records by `(primary_failure_mode, action_type, tenant)`. Each cluster is one investigation. The Charter §9 wording is binding:

> Counts are always reported with both `unique_investigations` and `clustered_failure_events`.

A Linear sweep dup-batch (e.g., two CON rows with the same wrong sum on the same tenant on the same day) is one investigation, two events.

### Tenant aliasing

Maintain a tenant alias table. Initial entries (drawn from the repo):

| Canonical | Aliases |
|---|---|
| sony | sony pictures, SPE, sony-pictures-entertainment, mike melo |
| crunchyroll | cr, crunchy |
| openloop | open loop, open-loop, openloop-health |
| achieve | achieve.com |
| peloton | peloton-interactive |
| discount-tire | discount tire, discounttire |

Aliases are added as new tenants enter the repo. Never delete an alias retroactively (a stale alias is safer than a missed dedupe).

---

## 5. The cluster step is gating on counts

The agent never reports a count without explicitly running §4 first. If the agent says "12 false-confirmation events this week," the message must specify `unique_investigations` and `clustered_failure_events`. This rule exists because the original Linear sweep produced "62 unique investigations" but the cluster math made the real failure-event count higher; the agent does not repeat that ambiguity.

---

## 6. Storage

```
findings/
  agent_queue/
    raw/
      <date>.jsonl                # one evidence record per line
    drafts/
      <date>_<failure_mode>_<tenant>.md   # Level 1/2 drafts
    incidents/
      incident_<date>_<tenant>.md         # P1 hard-down memos
    README.md                              # how to read this folder
```

Raw JSONL is durable; drafts and incidents move to permanent `findings/` files when accepted by Omri.

---

## 7. Out-of-scope handling

- Autopilot internals, AI Governance, MCP Gateway architecture, AI Enhancement, internal-Linx AI: recorded with `in_scope: false`, no classification, included in a monthly cross-reference appendix.
- Customers not on the radar list: still recorded; cluster step naturally surfaces if a new tenant produces ≥2 events.

---

## 8. Stress test

Weakest assumption: that all eight sources produce reliable text the agent can read. If CON access is gated, MCP signal lives in transcripts not logs, or CRM is closed to PM, intake is partial. Mitigation: a partial-source month is itself a Level 1 finding (the agent surfaces "missing source coverage" as a measurement gap, not as confidence loss).

Second weakest: tenant aliasing depends on a hand-maintained table. Mitigation: any unrecognized tenant string with ≥2 evidence records is flagged for alias review in the next Loop 2.

Third weakest: PMs Agent posts could double-count Linear evidence the Quality Agent already saw. Mitigation: §3b echo rule + `is_pm_agent: true` tag.
