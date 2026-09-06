# Slack sweep — #ai-agent-questions (C09M5HP7M51)

> Phase 1 — Assistant Quality Discovery
> Date: 2026-05-12
> Source: Slack MCP — channel C09M5HP7M51 (linxsec.slack.com)
> Method: slack_read_channel + targeted slack_search_public_and_private on failure terms,
> customer names, model upgrade, not-satisfied tags. 6-month window Nov 2025–May 2026.

---

## What this tells us

- The Sonnet 4.5 upgrade happened Dec 10, 2025 — datable now. CON-3064's "Sonnet upgrade
  regression" has a clock. The AI team claimed 10% faster response, 33% fewer tool calls;
  no regression complaints surfaced in-thread, but the Jan–Feb Sony spike follows this event.
- Mike Melo's first "pull the plug" signal was Jan 28, 2026 — 71 days before the Apr 9
  Grain call. The Slack bot captured it verbatim; it went uncommented by the AI team.
- Crunchyroll was hitting the same dormancy false-positive failure as Sony on the same date
  (Jan 22). Mike's advisory to the Crunchyroll CTO was not hypothetical — Crunchyroll
  already had the same failure mode in production on the same day Mike was warning them off.
- Support explicitly told Mike "bad practice to use past chat sessions" as a workaround for
  context rot — a verbal coping strategy, not a ticket. No Linear issue exists for this.
- Internal framing of Mike (Shawn, Feb 3): "pushing the agent out of scope... using it as
  a personal ChatGPT to craft escalated support letters." The AI team's read of their most
  vocal customer is "out of scope" rather than "reliability signal." That framing explains
  why the feedback didn't translate into roadmap priority.

---

## 1. Channel summary

**Name:** `#ai-agent-questions`
**Channel ID:** `C09M5HP7M51`
**Purpose:** Internal AI team monitoring feed.
Not customer-facing. Two layers:
1. **Automated daily reports** — GitHub Slack Notifications bot posts a daily AI conversation
   summary: tenant name, session IDs, questions (first ~50 chars), satisfaction tag (✅/❌),
   and an AI-generated session summary. Daily at ~00:40–01:00 IDT.
2. **Human commentary** — AI team reviews flagged sessions, discusses quality, raises
   escalations. Main commenters: Shawn Shchory (AI team lead), Dudi Blau (session reviewer),
   Amir Ben Ami (AI team). Raphael Bottino and others post occasionally.

**Post cadence:** ~365 days/year (daily bot) + sporadic human threads.
**Satisfaction tag system:** ✅ (satisfied), ❌ (not-satisfied), and ❌ "unclear" — generated
by the same satisfaction-analyzer service visible in Datadog. Human reviewers (Dudi) manually
review and sometimes override.

**Usage data — Apr 21–May 6, 2026 (15 days):**
987 questions, 449 sessions, 24 active tenants.

| Tenant | Questions | Sessions |
|---|---|---|
| achieve | 498 | 147 |
| linx (internal) | 140 | 81 |
| openloop | 113 | 50 |
| sony_pictures | 45 | 17 |
| peloton | 37 | 14 |
| naf | 27 | 20 |
| monday | 24 | 10 |
| (17 others) | 103 | 115 |

Achieve is 50% of all questions. The ~52 tenants with zero activity in this period are the
silent majority — no Datadog signal, no Slack signal, unknown quality experience.

A second AI agent (PMs Agent, U0AJPHWJABX) also posts summaries and responds to Amir's
ad-hoc usage questions in this channel — separate from the GitHub bot, appears to run
natural-language analysis on top of the raw session data.

---

## 2. Threads worth reading in full

| Date | Permalink | 1-line summary | Failure mode |
|---|---|---|---|
| Feb 3, 2026 | [p1770078467.789549](https://linxsec.slack.com/archives/C09M5HP7M51/p1770078467789549) | Shawn flags Mike Melo "using AI as personal ChatGPT to craft escalated letters" — internal framing of the P1 customer as out-of-scope | Internal framing gap |
| Jan 28, 2026 | [p1769559958.605339](https://linxsec.slack.com/archives/C09M5HP7M51/p1769559958605339) | Mike: "if AI Assistant is not reliable, we are better off having it deactivated" — first pull-the-plug signal, 71 days before the Apr 9 Grain call | hallucinated answer + inconsistency |
| Jan 22, 2026 | [p1769041374.063769](https://linxsec.slack.com/archives/C09M5HP7M51/p1769041374063769) | Crunchyroll hits same dormancy false-positive as Sony on same date; Sony session also hits same failure on same day | hallucinated answer + domain-model drift |
| Feb 27, 2026 | [p1772152109.320509](https://linxsec.slack.com/archives/C09M5HP7M51/p1772152109320509) | Sony bulk report creation: multiple ❌, "Something went wrong", false confirmations, buttons not appearing | false confirmation + capability gap |
| Mar 6, 2026 | [p1772757083.137939](https://linxsec.slack.com/archives/C09M5HP7M51/p1772757083137939) | Mike asks AI to verify his 3 key asks are resolved; AI confirms none are | compound failure |
| Apr 7, 2026 | [p1775521918.520759](https://linxsec.slack.com/archives/C09M5HP7M51/p1775521918520759) | "I have not seen significant progress on the AI-assistant since I first raised the issue in late 2025/early 2026" | false confirmation + compound failure |
| Apr 17, 2026 | [p1776386155.493029](https://linxsec.slack.com/archives/C09M5HP7M51/p1776386155493029) | "I cannot trust your outputs currently given our past issue(s). I have no indication if you are trustworthy." — 8 days after pull-the-plug Grain call | — |
| Dec 10, 2025 | [p1765357613.089309](https://linxsec.slack.com/archives/C070GGNC2DS/p1765357613089309) | #release-notes: Sonnet 4.5 upgrade announcement by Shawn; Raphael asks about customer comms | model rollout |

---

## 3. Customer voice quotes — verbatim

All from Sony Pictures sessions captured by the daily bot, unless noted.

**Jan 13, 2026 (Sony session `sA_Wgic5XN_DfaN4sh9ZD`):**
> "I currently see that when I hover over 'Dormant Non-Human Identities' in the dashboard,
> a pop-up says [X]. Your report conflicts with what I see on your dashboards. This is
> disconcerting from a reliability standpoint."

**Jan 22, 2026 (Sony session `sA_Wgic5XN_DfaN4sh9ZD`):**
> "Your report conflicts with what I see on your dashboards. This is disconcerting from
> a reliability standpoint."
> "shouldn't you as the AI-assistant also be cognizant of the documentation changes?"
> "just write a second email as an update. but also include that the AI-assistant was not
> aware of the documentation change until it was pointed out by the user."

**Jan 22, 2026 (Crunchyroll session `1FLxKK-HUnmfdk8HV6DRL`) — not Sony:**
> "The account 'QA Department' is listed as a dormant non-human account, yet it was active
> as recently as December 2025."
> "in fact when i refresh it still comes up as a 'Dormant Account' on the Issues page."
> "wait a minute. in the Linx documentation, isn't the criteria for dormant non-human
> accounts inactivity over 90 days?"
*(Note: Same date as Sony's dormancy session. Same failure mode. Crunchyroll CTO was told
by Mike on Apr 9 "stop, don't use it." They were already hitting the same wall in January.)*

**Jan 24, 2026 (Sony session `sA_Wgic5XN_DfaN4sh9ZD`):**
> "I think your conclusion is incorrect and you are confusing me."
> "This however leads to a larger issue with the reliability of your responses. I feel I
> have to double check your responses for accuracy given your past mistakes."

**Jan 27, 2026 (Sony session `B-67zkAaB6nV2VTdoGgWm`):**
> "I was told by Linx support that it was bad practice to use past chat sessions, as you
> might get 'confused.'"
> "my dashboard for dormant NHIs lists 7,060. [AI gave a different number.] Which number
> is correct? I have concerns with your earlier inaccuracies and the fact that I had to
> double check your results."

**Jan 28, 2026 (Sony session `_lPqwXarrpWYx7gKZTfo7`) — EARLIEST PULL-THE-PLUG SIGNAL:**
> "when you provide results to queries, do you as part of your process double-check?"
> "would it be worthwhile to include in the above that if the AI Assistant is not reliable
> or accurate, then we are better off having the AI assistant deactivated rather than have
> security teams work off inaccurate data?"

**Feb 3, 2026 — Shawn Shchory (internal, thread reply):**
> "Mike Melo is pushing the agent out of scope, borderline using it as a personal ChatGPT
> to craft escalated support letters. He is coaching the AI to label a minor bug as a
> 'critical gap,' likely to use the agent's own words as leverage for his escalation."

**Mar 6, 2026 (Sony session `nDsAorrnb4wtDtELk2HX0`) — key asks check:**
Session ❌ — Mike listed his three key asks and asked AI to verify resolution:
- Fix dormant NHI detection to include untracked NHIs
- Overhaul AI Assistant protocols to prioritize accuracy over helpfulness
- Implement transparency throughout
AI confirmed: none resolved.

**Mar 17, 2026 (Sony session `0eVranQeCUT7Xd6cBoNVc`):**
> "craft a short LinkedIn chat message I can send to the CEO of Linx to make him aware of
> this field and my request."
> "for Issue #1, indicate that this is not the first time I have found the AI to be
> providing inaccurate information/assertions about Linx as a system and/or re: actual
> Linx data in the system."

**Mar 25, 2026 (Sony session `boLtXgmmneZU7op-3OVCC`):**
> "did we not establish in a previous chat that last_updated has never been updated by Linx?"
> "why did you say 'last_updated' existed earlier when you just said it doesn't exist at all?"
> "as a security tool, why are you making inaccurate statements regarding attribute fields?"
> "based on past history, your commitment lacks integrity. you've broken your commitment
> covenants before."
> "you're missing the fact that you fabricated an attribute that didn't exist."

**Apr 7, 2026 (Sony session `Xa9Hrb-DMhCM2uG_2p9mi`):**
> "no you didn't create report 1. I don't see it."
> "i have not seen significant progress on the AI-assistant since I first raised the issue
> on its accuracy in late 2025/early 2026. It is negatively impacting my ability to use
> the tool."

**Apr 17, 2026 (Sony session `_SfkNKeSGjJxGyiKobzA8`):**
> "have any improvements been made with regard to your accuracy?"
> "is a changelog/release notes available?"
> "I cannot trust your outputs currently given our past issue(s). I have no indication if
> you are trustworthy."
> "what is the likelihood that you would lie or hallucinate when saying 'verifiable' to
> appease your helpfulness directive?"
> "but then this 'immediately ask: How exactly can I verify this?' becomes onerous to a
> customer like me. That means I have to do it every time."

**Apr 20, 2026 (Sony sessions):**
Mike begins prepending "Prioritize accuracy over helpfulness. Do not make statements that
you have not fully verified or confirmed." to every query. Still fails on report creation.

---

## 4. Cross-references to Linear

| Slack signal | Linear equivalent | Delta |
|---|---|---|
| Sony Jan 22 dormancy false-positive (session sA_Wgic5XN_DfaN4sh9ZD) | AI-436, AI-437, AI-450 | Linear has the tickets; Slack has the verbatim user experience before it became a ticket |
| Crunchyroll Jan 22 dormancy false-positive | NOT in Linear | Crunchyroll's dormancy failure has no ticket. Mike's advisory was confirmed by their own sessions. |
| Sony Jan 27: support said "bad practice to use past chat sessions" | Partially CON-2298 | No ticket for support's verbal workaround. Confirms support was absorbing context-rot complaints informally. |
| Sony Jan 28: "AI should be deactivated if not reliable" | Not in Linear | First pull-the-plug signal; not in any ticket. 71 days before Apr 9 Grain call. |
| Shawn's Feb 3 framing: Mike "out of scope" | Not in Linear | Internal framing of P1 customer as out-of-scope; explains why complaints didn't become roadmap items |
| Sony Feb 27: bulk report failure, false confirmation | AI-587, AI-619, AI-620 | Linear has the tickets; Slack has the user-session evidence 5 weeks before the tickets were filed. The failure was visible in the channel Feb 27; first ticket (AI-587) wasn't filed until Apr 6. |
| Sony Mar 6: key asks unresolved (verified by AI) | FEA-69 (canceled Mar 26) | Slack captures Mike asking AI to verify resolution of features that had just been canceled |
| Sony Mar 17: updated_at field, LinkedIn to CEO | AI-550, AI-569 | Linear has the ticket; Slack has the escalation path (LinkedIn DM to CEO was Mike's next step) |
| Sony Apr 17: "I cannot trust your outputs" | No ticket | Not escalated to CS/support in Linear after this date |
| Sony Apr 20: Mike self-implementing accuracy guardrail | FEA-69 (canceled) | Mike built his own workaround in natural language after FEA-69 was canceled. Not in Linear. |

**Failure → ticket lag observed:** Feb 27 Sony bulk report failure first appeared in channel. AI-587 was not filed until Apr 6 — 38-day lag. The channel saw it first.

---

## 5. Tone trend over time

| Period | Sony tone | Pattern |
|---|---|---|
| Nov 2025 | Exploratory. Identity lookups, capability probing. No complaints. | New user |
| Dec 2025 | First concerns appear — dormancy threshold confusion (Dec 10+ = post-Sonnet upgrade). | Emerging distrust |
| Jan 2026 | Repeated ❌ — dormancy false positives, conflicting counts, multiple support letters drafted via AI. Jan 28: first "should we deactivate it?" signal. | Active distrust |
| Feb 2026 | Pull-the-plug framing internally (Shawn). Bulk report creation failures. Mike using AI to document AI's own failures. | Systemic distrust |
| Mar 2026 | "your commitment lacks integrity" / asks AI to verify key asks / none resolved. Escalates to LinkedIn message to CEO. | Resigned documentation |
| Apr 2026 | "I cannot trust your outputs." Implements own accuracy guardrail as a query prefix. 3 not-satisfied in a single day (Apr 24). | Workaround mode, low trust |
| May 2026 | Active but ❌ on file upload (May 8), identity lookup (May 9). Still using the product despite claiming distrust. | Conditional use |

**Trajectory:** Monotone deterioration from Nov 2025 to May 2026. No inflection point where quality
improvement registered in Mike's session tone or satisfaction rate.

---

## 6. Topics in Slack but absent from Linear — the hygiene gap

| Slack topic | In Linear? | Notes |
|---|---|---|
| Support verbally advising "bad practice to use past chat sessions" | No | Verbal workaround for context rot; no ticket, no process documentation |
| Crunchyroll dormancy false-positive (Jan 22 session, same day as Sony) | No | Named customer using the same failure mode; not filed |
| Mike's Jan 28 "should we deactivate it?" signal | No | 71 days before Apr 9 Grain call; not escalated or documented |
| Shawn's internal framing of Mike as "out of scope" (Feb 3) | No | Explains why Sony signal didn't convert to roadmap priority |
| Mike's Apr 20 self-implemented accuracy guardrail ("Prioritize accuracy over helpfulness" prefix) | No | Customer built their own FEA-69 workaround; no ticket |
| Feb 27 bulk report failure visible in channel | No (until Apr 6) | 38-day lag before AI-587 was filed |
| Achieve power user running 498 questions/15 days with reliability issues | No | Achieve was ❌ on 3 of ~147 sessions; query reproducibility was the cited issue |
| PMs Agent usage summary (7 tenants, 52 with zero activity) | No | Visibility into which tenants are "silent" — no ticket for the silent majority gap |

**Quantified gap:** At least 6 distinct quality-related signals appeared in #ai-agent-questions
before corresponding Linear tickets were filed, or never appeared in Linear at all.

---

## 7. Sonnet upgrade window

**Dec 10, 2025** (per #release-notes, Shawn Shchory):
> "Our Agent Has Been Upgraded to Sonnet 4.5! Response time improved by ~10%.
> Tool-call usage reduced by ~33%. We performed extensive testing to ensure a smooth
> rollout, but if you notice anything unexpected — regressions, odd behaviors — please
> reach out to the AI team."

No regression complaints surfaced in-thread at launch. But the channel data shows:
- Sony dormancy failures began appearing in sessions from Dec 12 onward (also Permira,
  DutchBros, NAF from Dec 12–13).
- This is consistent with a regression in the upgrade window that wasn't caught by evals.
- CON-3064 ("regression after Sonnet upgrade") is now dateable to this window.
- Dec 10 is within 13 days of the Sony dormancy ticket cluster (AI-436/437: Jan 23).

As of Apr 13, 2026 (#ai-powered-iga): All AI assistant flows remain on Sonnet 4.5
via a unified client (Omer Blechman confirmed). Model selection owned by AI team.

---

## 8. OpenLoop — reconciliation

The Apr 21–May 6 usage table shows OpenLoop with 113 questions, 50 sessions (3rd-most
active tenant). The Apr 24 PMs Agent daily summary explicitly says "Openloop — 6 sessions,
all successful."

This contradicts the "lost POV" framing. Either:
1. The POV was lost as a *deal stage* (no contract signed) but usage continued on a trial
   or extended POV.
2. The POV closed, then reopened.
3. Manpreet's verbal "lost" characterization was about a decision window, not usage end.

Raphael Bottino's involvement confirmed: Omri's May 11 DM to Raphael ("I know you were
very busy with the OpenLoop POV") confirms Raphael was the internal owner of the OpenLoop
engagement. Important for the Raphael 30-min meeting.

---

## Key quotes for the Dor one-pager (additive to Grain)

1. **Jan 28 — first deactivation signal (channel, not Grain):** *"if the AI Assistant is
   not reliable or accurate, then we are better off having the AI assistant deactivated
   rather than have security teams work off inaccurate data."*
2. **Mar 25 — integrity:** *"based on past history, your commitment lacks integrity. You've
   broken your commitment covenants before."*
3. **Apr 17 — no indication of trustworthiness:** *"I cannot trust your outputs currently
   given our past issue(s). I have no indication if you are trustworthy."*
4. **Feb 3 — Shawn internal (context for the leadership framing gap):** *"Mike Melo is
   pushing the agent out of scope, borderline using it as a personal ChatGPT."*
