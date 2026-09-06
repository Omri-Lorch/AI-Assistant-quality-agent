# OpenLoop — Lost POV Feedback (Manpreet, verbal)

> Evidence class: **lost-deal feedback** — distinct from customer complaint.
> OpenLoop was a POV (proof-of-value) that did not convert. The customer walked.
> Source: Manpreet, verbal account. No Linear ticket, no Grain transcript confirmed.
> Date captured: 2026-05-12

---

## What happened

OpenLoop ran a POV that did not convert. Manpreet characterized the
AI Assistant as **"clunky."** Two specific incidents were cited.

---

## Incident 1 — Okta admins query: hallucinated counts

**Linear ticket:** AI-627 (Urgent, Done, 2026-04-24)
**Failure modes:** hallucinated answer + inconsistency
**What happened:** Per-group user counts contradicted total active users;
export numbers didn't match UI. Reported as "hallucinates results and
provides poor exports."
**Resolution:** Done in Linear — meaning engineering closed the ticket.
**POV outcome:** Lost anyway.

The fix closed the ticket. It did not recover the trust.

### RCA — immature tenant data / "enforce analyzing" flag

The hallucinations in AI-627 were not a model failure. **Root cause: the
SE removed the "enforce analyzing" flag shortly after opening the
OpenLoop tenant.** That flag gates whether the AI can query tenant data.
Removing it early exposed the AI to a pipeline that had not yet finished
processing — incomplete records, partial aggregations, stale counts.
The AI queried confidently against data that wasn't ready.

Consequences:
- 4 PRs in 3 days required to address the blast radius
- First fix was not hermetic — follow-on patches needed
- Failure mode is **not** in the AI/LLM layer; it is a data readiness
  + field process failure that *presents* as an AI hallucination to
  the customer

**New failure mode dimension:** "Immature tenant data" — data pipeline
not yet stable when AI queries it. Distinct from domain-model drift
(model holds wrong concept) and hallucinated answer (model confabulates
without data). This is a grounding-data integrity failure: the data
is real, just not ready.

**Corrective actions identified (owner, priority):**
- Robust AI behavior on immature/not-yet-processed data — Shawn, High
- Instruct field to keep "enforce analyzing" enabled until tenant is
  ready; build SE tooling for tenant readiness signal — Dor, High
- Incorporate OpenLoop AI failure cases into AI Quality Plan — Shawn, High

---

## Incident 2 — UAR campaign filtering via MCP: entitlement-level gap

**Linear ticket:** None. Not filed.
**Failure mode:** capability gap (silent)
**What happened:** Customer tried to create a UAR campaign filtered by
entitlement via the MCP. The MCP capability didn't support entitlement-level
filtering. It surfaced all 24 Okta roles instead and punted the user to
the UI.
**Why not filed:** Unknown. Possibly CS absorbed it, possibly the
customer gave up without escalating.
**Linear gap:** No ticket exists for "UAR campaign creation does not support
entitlement-level filtering via MCP."

---

## Why this matters more than a ticket

AI-627 is marked Done. By Linear's signal, the problem is resolved.
The customer walked.

This is the same dynamic as Sony, with one critical difference:
**Sony stayed and kept filing tickets. OpenLoop walked and went quiet.**

The loud version of the failure (Sony) is visible in Linear.
The silent version (OpenLoop) is not. It produces zero tickets,
zero escalations, zero Datadog signal — and a lost deal.

If there are other OpenLoop-type accounts — POVs or early-stage
customers who encountered Assistant failures, said nothing, and
churned silently — they are completely invisible to the current
quality measurement system (Linear sweep, Datadog satisfaction
analyzer). The 62-ticket Linear count is a floor, not a ceiling.

Sony's ongoing escalation is the signal that trained our attention.
OpenLoop's silence is the risk that should shape the measurement strategy.

---

## Open questions

1. **Was the Assistant the primary reason for walking, or one of
   several?** Manpreet's "clunky" characterization suggests experience
   quality, but deal losses typically compound. Is there a lost-deal
   debrief or CRM note?

2. **Are there other lost POVs where the Assistant was a cited factor?**
   This should be a standing question to CS/sales. One data point
   doesn't establish a pattern, but the mechanism (silent churn after
   ticket closure) would apply to any early-stage customer.

3. **Who else has lost-deal feedback like Manpreet's?** Jonah Peterson
   handles most CS-side escalations; he may have absorbed verbal
   feedback that never reached Linear. Raphael Bottino (internal
   super-reporter) may have heard similar. Worth asking both.

4. **Do won deals correlate with accounts that don't heavily use the
   Assistant?** If yes, the Assistant is a churn risk rather than a
   growth lever — which changes the priority calculus.

---

## Next moves

- **File Linear ticket for UAR-by-entitlement MCP gap.** Customer
  explicitly encountered this; it has no ticket. Capability gap
  with no tracking is invisible to roadmap prioritization.
- **Manpreet follow-up:** Was there a formal debrief? What was
  the primary stated reason OpenLoop walked? Any CRM record?
- **Cross-reference won deals:** Check whether accounts that
  converted had lower Assistant usage than accounts that churned.
  Sales / CS data, not Datadog.
- **Ask Jonah and Raphael** whether they've absorbed similar
  verbal feedback from other accounts.
