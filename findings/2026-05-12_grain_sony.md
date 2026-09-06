# Grain sweep — Sony customer voice

> Phase 1 — Assistant Quality Discovery
> Date: 2026-05-12
> Source: Grain MCP — meetings filtered by company (SPE / spe.sony.com) and person (Michael Melo)
> Method: list_meetings with Sony company IDs + person filter; full transcripts fetched for all 3 matches

---

## What this tells us

- Mike Melo threatened to "pull the plug" in the Apr 9 call — verbatim. This is not hyperbole in a ticket; it's spoken to the CPO and VP Product.
- The root cause of false confirmations was confirmed by Dor on the call: AI/backend boundary. AI submits the API call, backend fails, response is ambiguous, AI reports success. Engineering, not prompt.
- FEA-69 ("Automatic Verification Mode") was canceled Mar 26, but Dor told Mike on Apr 2 — 7 days later — "we're working on that." The feature was removed from the roadmap while still being verbally committed in customer meetings. Mike still doesn't have it as of May 12.
- Mike is actively advising the Crunchyroll CTO not to use the product. Verbatim, Apr 9: "I told him, stop, don't use it... it will lie to you."
- As of May 7, Mike has escalated to requesting a multi-year plan and tangible QA/regression process — the framing has shifted from "fix this bug" to "prove to me this is a real product."

---

## Meetings found

3 meetings with Michael Melo (michael_melo@spe.sony.com), all titled "Niv (Linx) / Mike (Sony)".
No matches found via `search_meetings` (MCP error on that tool); used `list_meetings` with company/person filters.
Sony Pictures Entertainment company ID: `152aa32c-9b31-4e88-a8f9-df48737a40e2`
SPE (spe.sony.com) company ID: `80c7d88e-fda6-4d1b-9626-86be41b48d63`
Both returned the same 3 meetings.

---

## Meeting 1 — May 7, 2026 | 46 min | Dor, Niv, Mike

**Severity: Escalation to leadership. Strategic trust review.**

**Summary (from notes + meeting summary):**
Mike opened with an operational request (Okta identity segregation, outdated docs). Then escalated to a full strategic review. He presented a deck proposing Linx evolve into a *risk computation engine* with identity confidence scoring and lateral movement metrics. He cited the AI assistant's continued inaccuracy as blocking him from endorsing the product to 12 incoming threat intel users. He requested a 1–3 year roadmap and a one-page executive summary for his CISO and Ezio. Dor committed to a strategic briefing and an executive document.

**Key quotes (verbatim, from notes — transcript in Grain):**
- Mike described two recent failed report-generation attempts in the AI assistant and said he ended up creating reports manually.
- Mike: specific recall of AI asserting a database field (`updated_at`) didn't exist when it did — recurrence of the hallucinated answer / domain-model drift failure mode.
- Sony raised "strong concerns about reliability after inaccurate assistant/tag outputs and requested a multi-year plan plus tangible QA and regression testing improvements to rebuild trust."
- Dor committed to "a strategic briefing and a one- to three-page executive summary for Sony leadership."
- Identiverse in-person meeting planned.

**Failure modes visible:** hallucinated answer (false field), false confirmation (report not created), capability gap (manual workaround required).
**Tone:** Resigned, strategic. Mike is no longer fighting bugs — he's deciding whether the relationship has a future.

---

## Meeting 2 — April 9, 2026 | 44 min | Dor, Niv, Israel, Mike

**Severity: PULL-THE-PLUG THREAT. Most critical escalation on record.**

**Verbatim quotes:**

**On false confirmations:**
> [6:50] "I look at them going, it's not there. I said, oh, you know... It's not just me, right? I'm for better or for worse, I'm used to the inaccuracy. So I double check."

> [6:50] "What runs through in my head is what other things have I relied on from a security perspective? And this thing has lied to me. I said, I have to go back and redo all my work."

> [6:50] "I'm afraid to give it three hours of work and then it says it's done and then I have to go redo it all over again. I just can't do that right now."

> [12:57] "The tool is still lying to me."

**On Crunchyroll advisory:**
> [6:50] "Our CTO at Crunchyroll — he's starting to get into this and I told him, stop, don't use it. I said, if you use the AI, I said, heads up, it will lie to you. And he goes, no, it won't. I go, I'm serious, it will."

> [6:50] "I have to tell [threat intel people] that they want to use the [assistant]. Pull back. I said, I cannot promise you the results on it."

**On the plug:**
> [13:43–ish] "I need to. The plug on this because it is not reliable. And I've waited... Israel said to wait 45 days to provide assurance. It's not, we're not there. We're not even close to being fixed from what I see."

**On the "I'd rather hear I can't do that" ask:**
> [27:05] "I'd rather have it not waste time spinning cycles... if it just says, I don't know. Or so I can't do this — because even that would be a huge help."

> [27:05] "I'm going, okay, I know that it's in a place where it will not come back. We'll come back with the wrong answer. Can I stop it from getting through that third iteration? Just say, I don't know, I'm in a bad state. Send this to support."

**On QA:**
> [16:28] "I'm willing to give you pro bono two hours of my time each day so I can try and break the AI."

> [17:38] "For all the resources you've thrown in this, which I'm sure is hundreds of thousands of US dollars, they're not doing a good job. I seem to break it every other week."

> [17:38] "You need a better QA team, whoever you have on them."

**On grading the product:**
> (Said across Apr 2 and Apr 9) Before: "C." After Dor joined: "B minus." Target: "three nines comfortable" / "95 or 99."

**On timeline expectations:**
> [35:07] "When will we get to a point where at least I'm three nines comfortable of using the AI tool. I don't know if we're going to get there yet, you know, in April, maybe May."

**Internal confirmation of root cause (Dor, Niv):**

Niv at [14:37]:
> "The AI assistant did create the report. It submitted the API. It's called the right API. The backend had some issue and then it's about how do we surface the data... This was a candid issue that we're also working on."

> "I know that we do not expose to the AI what is the version."

Dor at [22:47]:
> "The AI broke down your query into single report creation API calls, started calling the API and getting answers. Some of them succeeded, some of them did not... it got confused because of wrong messages from the backend about whether things were created or not."

Dor at [24:56]:
> "They all sit exactly on the border between what the AI does and what the backend data provides it. Those are really the areas where LLMs struggle the most."

**Failure modes visible:** false confirmation (dominant), compound failure (loops), capability gap (stop condition absent), context rot (long sessions).
**Tone:** Visceral frustration, explicit pull-the-plug threat to CPO. Mike is at the end of his rope after Feb 5 commitment showed no visible progress by Apr 9 (day 63).

---

## Meeting 3 — April 2, 2026 | 31 min | Dor, Niv, Mike

**Severity: Escalation + co-development offer. Constructive but urgent.**

**Verbatim quotes:**

**On the accuracy guardrail ask (= FEA-69, canceled Mar 26, 7 days before this call):**
> [7:24] "The strongest feature that I think that they could give us... is our ability to set up our own guardrails for the AI that we can say for all sessions. I find myself cutting and pasting the same statement every time I go into the session. I keep on asking, can you prioritize accuracy over helpfulness? I think I've condensed it to that one directive."

**On the product grade:**
> [27:29] "Right now it's like before you got on, it was like a C. After you got on we're now at a B minus."

> [26:54] "Don't use it as a definitive source of truth. Treat it as a B minus or a B source of truth. 85 sort of the truth. You still have to verify the results."

**On context rot / session length:**
> [7:24] "After about an hour, it will inevitably fail... the AI will inevitably fail. But I'm like, look, that's a long session. It might get tired and forget."

> [7:24] "I don't know what that threshold is. I know if it's five minutes, I don't know if it's an hour, I go with trepidation."

**Dor's response to the accuracy guardrail ask:**
> [8:38] "We really are working right now and trying to develop this approach of a more customized system... we're working on that."

*(Note: FEA-69 was canceled Mar 26, seven days earlier. Dor is verbally committing to the feature that was just removed from the roadmap.)*

**Failure modes visible:** context rot, hallucinated answer, capability gap (no accuracy mode).
**Tone:** Constructive but conditional. Mike is offering co-development and IR team intros — he's invested. But the guardrail ask is now urgent.

---

## Strongest verbatim quotes for the Dor one-pager

In order of impact:

1. **Pull-the-plug threat (Apr 9):** *"I need to. The plug on this because it is not reliable."*
2. **Crunchyroll advisory (Apr 9):** *"I told him, stop, don't use it... it will lie to you."*
3. **The core product ask (Apr 2):** *"Can you prioritize accuracy over helpfulness? I think I've condensed it to that one directive."*
4. **On false confirmations (Apr 9):** *"I'm afraid to give it three hours of work and then it says it's done and then I have to go redo it all over again."*
5. **On trust in security (Apr 9):** *"What runs through in my head is what other things have I relied on from a security perspective? And this thing has lied to me."*
6. **The grade (Apr 2):** *"Treat it as a B minus or a B source of truth. 85 sort of the truth. You still have to verify the results."*

---

## Cross-reference: Grain vs. Linear

| Grain signal | Linear equivalent | Delta |
|---|---|---|
| Apr 9 false confirmation discussion (bulk reports) | AI-587, AI-619, AI-620 | Linear captured the tickets; Grain captures Mike threatening to pull the plug on the same call |
| Apr 2 accuracy guardrail ask | FEA-69 (canceled Mar 26) | FEA-69 was off the roadmap before Mike's Apr 2 ask; Dor verbally committed to it anyway |
| Crunchyroll CTO advisory | Not in Linear | No ticket. Mike's direct testimony is the only record |
| "Context rot" / session length concern | CON-2298 (partial) | Mike's language in Apr 2 is much richer than the ticket |
| May 7 strategic pivot (risk engine, multi-year plan) | Not in Linear | Escalation to leadership; no ticket captures the strategic intent |
| Niv confirming AI/backend root cause | Matches Dor's explanation in AI-521 | Grain has Dor drawing the diagram live; richest technical explanation on record |

**Not in Grain at all:** FEA-69 cancel reasoning, Omer's involvement, Raphael Bottino signal. No internal calls about AI quality found in this sweep — the 3 meetings found were all Sony-facing.

---

## Customers raising Assistant issues not in Linear

- **Crunchyroll CTO** — no Linear ticket; verbal advisory confirmed in Grain (Apr 9). Mike actively told him not to use the product.
- **Alamo Drafthouse** — mentioned Apr 9 as a subsidiary being blocked from adopting the Assistant because of Mike's reliability concerns. No Linear ticket.
- **Sony India team / Saket** — mentioned as heavy API users feeding into Amazon data lake; Mike flags their zero-tolerance for tool errors. No Assistant-quality ticket from them.
- **Kristen (Sony IR specialist / Fulbright scholar)** — Mike plans to introduce her to Dor for AI + IR use cases. Not yet a user; potential positive signal.

---

## Internal language in customer meetings

- Dor (Apr 9): Describes the architecture live ("AI calls API, backend returns ambiguous response, AI reports success") — confirms the false confirmation root cause is known and owned at VP level.
- Niv (Apr 9): "We do not expose to the AI what is the version" — model version switching happens behind the scenes; customer has no visibility. Confirms Sonnet regression hypothesis is unfalsifiable from the customer seat.
- Niv (Apr 9): Frames the Assistant as having "personality" customization in progress, and mentions "different appetite of different clients" — language that aligns with the Microsoft work-style approach he raised separately.
- Niv (Apr 9): "We run evals that run on a daily basis. Also on the models, we compare to different models, whether it is the new Opus, whether it was when Sonnet came out." — Confirms daily evals exist; confirms Sonnet was a named rollout event.

---

## Tone trend

| Meeting | Tone |
|---|---|
| Apr 2 | Constructive, conditional. Mike offers co-development and IR intros. The guardrail ask is patient. |
| Apr 9 | Visceral. Pull-the-plug threat spoken directly to CPO. Six months of frustration on record. |
| May 7 | Strategic and resigned. No longer about individual bugs — about whether the product is real. |

**Trajectory: deteriorating.** The pivot from Apr 9 to May 7 is from "I might pull the plug" to "show me you have a real roadmap." That's not recovery; that's the last ask before a decision.

---

## Open questions surfaced by Grain

1. **FEA-69 verbally alive while roadmap-canceled:** Dor committed to accuracy guardrails on Apr 2, 7 days after Omer canceled FEA-69 on Mar 26. Was this a deliberate re-scoping outside Linear, or did Dor not know FEA-69 was canceled? Who owns the delivery?
2. **Niv's evals:** "We run evals that run on a daily basis" — these are not visible in Datadog's logging surface. Where do eval results live?
3. **Crunchyroll CTO:** Has Dor/Niv ever had a direct conversation with the Crunchyroll CTO? Mike's advisory is the only signal; the CTO has no Linx account in the data.
4. **The Feb 5 commitment:** Mike references "the February 5th meeting" where Dor and Sarit committed to a fix path. No Grain transcript of that meeting in this sweep. Was it recorded?
5. **The May 7 "one-to-three page executive summary":** Dor committed to this for Sony CISO/Ezio. Has it been delivered? It's now May 12.
