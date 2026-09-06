# AI Overview — Notes from Omer Efroni (Leaving PM)

> Date: 2026-04-19
> Source: Omri ↔ Omer Efroni, AI onboarding session
> Naming note: original notes referenced "Assistant" and "CoPilot" interchangeably. Standardized to "Assistant" per current direction.

## The AI Layers (canonical architecture)

1. Investigation
2. Analytics (classifier, Suggestions)
3. Configuration (or recommendation — verify from recording)
4. Actions
5. Autonomous agents

## Competitive Read (Omer's view)

- **Lumos** — fierce competitor on AI offering
- **ConductorOne** + **Veza** — play at layers 1 and 2 (Investigation, Analytics)

## Current Technical State

- MCP exists but doesn't cover all actions yet
- **No context management** — significant gap
- **No API querying** — currently running via SQL scripts
- Learning customer setups (proactive or from data + learning loops) — partial
- Assistant is **admin-only today** — gated

## Strategic Open Questions

- How can we make Assistant the main UI for (some) users?
- Assistant also orchestrates AI Agents — but agents have no learning loops yet
- What does end-user Assistant unlock vs. admin-only?

## Roadmap — Priorities as of Feb 8

1. Drifter Agent + Assistant alignment
2. Taking action — 100% operation coverage (provision, deprovision, etc.)
3. Quality
4. Tuner Agent
5. RBAC — Definition + Architecture
6. Taking Action — 100% configuration coverage (create UAR, reports, etc.)
7. UAR Reviewer Agent
8. UX Richness + Artifact view
9. Access Graph Creation

## Directional Ideas Discussed

- Integrated apps without APIs → **Browser Assistant**
- Support all Linx features — Assistant covers the whole dashboard
- Proactiveness + AI insights for CX
- Future: **users create their own Autonomous Agents**

## Tips from Omer

- Sit with Uri (architecture, likely = "Ori" in stakeholder map)
- Think of another Agent to add to the list
- Better visibility on customer usage and behaviors

## Strategic Signals

1. "No context management" = root cause of AI Assistant reliability issues (Sony). Context engineering is the first-order problem, not model tuning.
2. SQL scripts instead of API querying = scaling bottleneck.
3. Admin-only gating is a category question, not a config toggle.
4. Lumos = fierce AI competitor — hands-on Lumos recon matters more than ConductorOne this week.
5. "Think of another agent" = invitation to shape the roadmap.

## Open Whitespace (brainstorm)

- **Reliability / QA Agent** — monitors other agents' outputs, catches false confirmations. Addresses Sony.
- **Onboarding Agent** — learns a new customer's setup. Fills the context gap.
- **Migration Agent** — ties to SailPoint/Saviynt idea.
- **Context / Memory Agent** — addresses "no context management" directly.
