# Linx Security — Product Profile

> Last updated: 2026-04-19 (Notion source); naming updated 2026-05-03 — "Co-Pilot" → "AI Assistant" per current team direction. Notion source may still reflect older naming.
> Source: Notion extraction (13 pages) via Linx Claude.

## Company

- **Pitch:** Next-gen Identity Security & Governance — unified graph + autonomous remediation.
- **Stage:** Post-Series B. Focus: execution, market position, path to next round.
- **Leaders:** CEO Israel Duanis · CPO Niv Goldenberg · VP Product Dor Renert · CTO Sarit · Head of AI Amir Ben Ami · AI TL Shon.
- **Public positioning (Mar 2026, Autopilot launch):** *"from AI assistance to continuous and independent AI execution"* — responsible autonomy.

## Core Capabilities

1. Identity data ingestion + normalization (unified graph)
2. Contextualized insights (risk-aware, not raw)
3. Workflow automation (remediation + governance)
4. Continuous posture management (not point-in-time)
5. Compliance gap identification

## AI Architecture (6 layers)

1. **AI Assistant (Linx agent)** — orchestrator. All agent interactions go through the Assistant. Manual-trigger only. Single user-facing surface; autonomous agents do NOT talk to humans directly.
2. **Proactive agents** — OOTB + custom. Per-agent: triggers (manual/scheduled/event/external), instructions, knowledge sources, tools, monitoring, RBAC.
3. **Agentic interfaces** — outbound integrations: MCP, n8n, Microsoft Security Skills, Claude, GPTs. Powered by OpenAPI service.
4. **Product AI capabilities** — (a) AI Enhancements (classification/generation/correlation on shared prompt infra, tunable via Assistant evals); (b) Organizational Knowledge (Custom Skills + Personalization/Memory).
5. **AI Backbone** — "Linx Graph-Based Identity Fabric should be AI Native and AI friendly." Data is visible, queryable, self-explainable for agents.
6. **AI Infra** — Browsing Agent, Investigation Agent, Query Builder Agent, Integration Code Builder, Browser-Based Connector (for API-less apps).

## AI Maturity Model (4 tiers)

1. **Investigation** (assistive search)
2. **Recommendation** (decision support)
3. **Generation On-Demand** (action prep, e.g. UAR campaign from NL)
4. **Autonomous Execution** (human-in-loop governance)

Self-assessment Aug 2025: *entering phase 3 while still completing phase 2.*

## Autopilot (launched Mar 19, 2026)

Brand rollup of Multi-Agent System + specialized autonomous agents.

### Six built-in agents
Security Guardian · UAR Reviewer · Access Request Approver · Access Architect · Knowledge Guide · Task Orchestrator.

### Agent status
| Agent | Status | Owner | Next step |
|---|---|---|---|
| Drifter (privileged drift detection) | In Product Design → rollout Cycle 78-79 | Omer Efroni | Rollout Plan active |
| Profile Tuner | In Product Design | Omer Efroni | Shawn starts next month |
| Reviewer Agent (UAR + access requests) | In Product Design | Omer Efroni | Has strongest testing section of any PRD |
| AI governance-Agent (taking actions) | Ready for Dev | Omer Efroni | P0 = single + bulk remediation |
| Multi-Agent System (epic) | In Product Design | Omer Efroni | MVP — 6 agents + Assistant orchestration |

### Marketing-reality gap
Press release implies Autopilot is live. Underlying epics are still "In Product Design." Drifter is the first to roll out.

## Roadmap Operating Model

- **Cadence:** 2-week cycles. Currently in Cycle 79.
- **Allocation (Q4 2025):** 60% roadmap / 30% customer commitments + on-call / 10% buffer.
- **AI team capacity:** 16 weeks/qtr — smallest allocation. Tension with "every team does AI" mindset.
- **Three-interface mandate:** every capability ships GUI + API + AI-agent.

### Cycle 79 AI priorities
- Drifter rollout
- Tuner kickoff (Shawn, next month)
- MCP gateway POC (Sarit + Amir Ben Ami)
- Taking-actions expansion to UAR (Dror)
- Assistant quality push: investigation tool DB→API, scheduled-reports caching fix, loading/reasoning UX
- Portuguese support
- Smart navigation from Agent

## Known Gaps in Strategic Artifacts

- No written AI POV / strategy doc. Closest = Sep 2025 Orchestration (stale) + Mar 2026 press release.
- No 2026 OKRs doc.
- AI Workshop Feb 8 NYC page returns 404.
- No AI reliability/quality dashboard. Sony RCA is one-off Draft.
- Most PRDs missing success metrics.

## PRD Standards

- No Linx-customized template. De-facto structure: Objective → Business justification → Non-goal → User scenario → Functional requirements (P0-P3) → Definition of done → Design → Relevant resources.
- Often empty: Crawl/Walk/Run, Open Questions, Risks, Testing, Example queries.
- Reusable patterns: Reviewer Agent PRD (testing section). AI governance-Agent PRD (18 example queries).
- Style: practical, granular, dry. Actual UI copy, char limits, button labels. First-name personas.
- Quality bar to raise: success metrics + testing sections mandatory.

## Reliability — Sony RCA (Aug 27, 2025)

- **Status:** Draft 7 months later. Action items never formally tracked.
- **Root cause:** deployment-process failure. Service deploy skipped, manual HiBob tenant config added, AI service raised Pydantic validation error. 19-min fix.
- **NOT an AI quality issue.** Separate from Michael Melo's 6-month accuracy escalation.
- **Systemic:** no AI incident tracker, no SLA doc, no eval results page.

## Open Questions

1. 2026 OKRs — do they exist?
2. AI team capacity vs "every team does AI" — how does this scale?
3. Autopilot pricing/packaging — separate SKU or bundled?
4. PRD template formalization — mandate success metrics + testing?
