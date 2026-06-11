# Problem Statement: AI Assistant Reliability

## The Problem

Linx's AI Assistant produces false confirmations — telling users an action was completed (e.g., "report created") when it was not. Reported by Sony Pictures (Michael Melo) over a 6+ month escalation period. Michael is actively advising internal stakeholders, including Crunchyroll's CTO, against using the Linx AI Assistant.

For a security product, false confirmations are the worst failure mode. An answer that *looks right and isn't* creates a false sense of security — the opposite of what customers pay for.

## What We Know

- **Who:** Sony Pictures, contact Michael Melo. Unclear if other customers experience this silently.
- **What:** Assistant confirms task completion when the underlying action failed or never executed.
- **Root cause (per leadership):** Sits at the AI/backend data boundary. AI layer believes it succeeded when backend did not, or generates responses not grounded in actual system state.
- **Customer ask:** User-configurable accuracy guardrails — "prioritize accuracy over helpfulness." "I'd rather hear 'I can't do that' than get a confident wrong answer."
- **Internal response:** Dor + Niv committed to stricter QA, less "appeasing" personality, twice-daily eng status reports.

## Research Questions

### Product & Engineering
1. Technical architecture of the Assistant? Where does the AI layer interface with the backend? What validation exists between "AI says done" and "backend confirms done"?
2. Is the prompt/system design explicitly optimized to sound confident? Any "never say I don't know" instruction?
3. What telemetry exists? Can we measure: (a) claimed success vs. actual success, (b) which task types fail most, (c) which customers are affected?
4. What has engineering shipped since the commitment?

### Customer Impact
5. Is Sony alone, or others silently affected? Usage data?
6. Churn risk timeline for Sony — has Michael set a deadline?
7. Other segments where false confirmations cause regulatory/audit exposure?

### Strategic
8. How central is the Assistant to Linx's value prop and GTM? Does the core product stand without it?
9. How do competitors handle AI reliability (SailPoint, CyberArk, ConductorOne, Lumos)?
10. Is "accuracy mode" a product feature or a band-aid for a deeper architectural problem?

## Framing

This is not a feature request. This is a trust crisis in a security product. The question isn't "how do we make the assistant better" — it's "how do we make the assistant honest."

Three possible responses, in order:
1. **Fix root cause** — close the gap between what AI reports and what backend actually did. Verification loops.
2. **Degrade gracefully** — if verification isn't possible, the assistant says so explicitly.
3. **User control** — Michael's guardrails. Let users set accuracy/helpfulness tradeoff.

All three should ship. #1 is engineering. #2 is prompt/product design. #3 is a feature.

## Success Criteria

- Zero false confirmations on security-critical actions (reports, remediations, access changes)
- Michael Melo moves from "advising against use" to "cautiously re-engaging"
- Telemetry in place to measure assistant accuracy across all accounts
- Proactive outreach to other customers to surface silent failures
