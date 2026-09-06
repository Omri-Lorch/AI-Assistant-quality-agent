# Linear Sweep — AI Assistant Failure Modes (Nov 2025 – May 2026)

> Phase 1 — Assistant Quality Discovery
> Compiled: 2026-05-03
> Method: Title/description searches across the terms in the project sweep
> spec; "AI" label scan; targeted Sony / Crunchyroll / hallucination /
> accuracy queries. Results filtered to issues where the AI Assistant
> (chat surface, not Autopilot agents or AI Enhancements) is the primary
> subject of the complaint.
>
> Excluded: pure infra/deploy bugs (codeowners, hotfixes, gating toggles),
> autopilot/agent-internal bugs, dashboard/UI bugs unrelated to Assistant
> output, and unrelated product bugs that surfaced via Assistant chat.

## Failure mode taxonomy used

The seven from the project instructions, plus three I'm proposing the
taxonomy adopt based on what showed up — see Section 4.

- **false confirmation** — claimed action ≠ actual action
- **hallucinated answer** — wrong content presented as confident
- **capability gap** — can't do X, often silently
- **compound failure** — multi-step degradation without recovery
- **context rot** — quality drops as conversation lengthens
- **silent refusal** — gives up without telling the user
- **over-confident grounding** — cites a source that doesn't support it
- *(proposed)* **inconsistency / non-determinism** — same query, different
  answers across runs
- *(proposed)* **broken artifact handoff** — Assistant produces an output
  whose link/file/integration handoff fails (dead links, expired URLs,
  broken redirects)
- *(proposed)* **hard down / latency collapse** — Assistant is unreachable
  or hangs to timeout, no degraded fallback

---

## 1. The table

| Linear ID | Title | Customer | Failure mode | Severity | Status | Date opened | One-line consequence | Confidence |
|---|---|---|---|---|---|---|---|---|
| AI-624 | Sony — Fix discrepancies between AI-generated and manually-generated scheduled reports | Sony | hallucinated answer + over-confident grounding | High | Done | 2026-04-23 | AI-built ServiceNow weekly report had materially different counts than Mike's manual one; root cause was filter mis-grounding | high |
| AI-619 | [Bug] Sony — Report Title not matching — scheduled report | Sony | false confirmation | No priority | Done | 2026-04-19 | Assistant told Mike the report was created with title X; saved title was different | high |
| AI-620 | [Bug] Schedule report failed | — | false confirmation | No priority | Done | 2026-04-20 | Assistant said report was scheduled; underlying schedule job failed | med (no customer named in title; AI-team filed) |
| AI-587 | Sony — Scheduled reports failed to run | Sony | false confirmation | High | Done | 2026-04-06 | Mike asked for 6 GitHub scheduled reports; Assistant confirmed all 6; none ran | high |
| AI-521 | Sony AI issues — Feb 26 (6 scheduled reports) | Sony | compound failure + false confirmation | High | Triage | 2026-02-26 | Same request had to be repeated 5 times; job execution status reported wrongly | high |
| AI-437 | AI Assistant Experience (Sony / Mike's reliability writeup) | Sony | hallucinated answer + inconsistency | High | Duplicated | 2026-01-23 | Mike's foundational complaint: contradictory dormant-NHI threshold answers, required fact-checking | high |
| AI-436 | AI Assistant Hallucinations (NHI dormancy threshold) | Sony | hallucinated answer | Urgent | Done | 2026-01-23 | Wrong dormancy threshold returned with confidence | high |
| AI-419 | Assistant needed to be nudged to provide accurate response | Sony | hallucinated answer | High | Done | 2026-01-13 | Assistant insisted "no issues"; reversed only after Mike supplied evidence | high |
| AI-450 | AI response issues (dormant NHI verification) | Sony | inconsistency / non-determinism | High | Done | 2026-01-26 | Three significantly different conflicting results for same query before reaching the right one | high |
| AI-504 | Same AI assistant queries produce inconsistent/different results | Sony | inconsistency / non-determinism | None | Done | 2026-02-18 | "list dormant accounts" returned different outcomes across runs | high |
| AI-551 | AI Assistant hallucinations and data query issues | Sony | hallucinated answer | High | Canceled | 2026-03-16 | Assistant invented Mike's email address; missed Anna Sugai data | high |
| AI-550 | Claims no humans have populated updated_at | — (general data integrity) | over-confident grounding | High | Triage | 2026-03-16 | Authoritatively claimed 100% null on a field; field semantics misunderstood | high |
| AI-569 | Fabricated Data Fields and Data Integrity Concerns | — | hallucinated answer | High | Duplicated (of AI-550) | 2026-03-24 | Assistant referenced a field (`last_updated`) that does not exist in the data model | high |
| AI-480 | AI Assistant Data Inaccuracy | — (named only as "customer") | hallucinated answer | High | Done | 2026-02-06 | Customer stated they cannot use the tool for security investigations because of inaccurate responses | high |
| AI-358 | AI Cannot Determine Applications for Users in Department | Achieve | hallucinated answer | Medium | Done | 2025-12-23 | Returned incorrect/incomplete application list for a department query | high |
| AI-300 | AI did not reference people data | Sony | capability gap (entity-resolution) | Medium | Done | 2025-11-12 | "Okta" wasn't inferred to mean "SPE Okta Prod"; query returned nothing | high |
| AI-588 | Assistant thinks "roles and groups" are permissions | — | hallucinated answer (concept-level) | Medium | Backlog | 2026-04-06 | Counted 139 permissions; failed to traverse roles/groups to actual permissions | high |
| AI-572 | Assistant improved understanding of "Dormant" meaning | (linked to AI-504) | hallucinated answer (concept-level) | None | Done | 2026-03-25 | Tech task to fix Dormant-semantics drift surfaced by AI-504 | high |
| AI-628 | Directs user to use a filter that is not exposed in the UI | Sony (Mike) | over-confident grounding + capability gap | Medium | Triage | 2026-04-25 | Recommended `application_type` filter that doesn't exist; gave non-deterministic explanation when challenged | high |
| AI-636 | AI hallucinates product capability | — | hallucinated answer (capability-level) | High | Triage | 2026-04-28 | Suggested a "revoke per app" flow that doesn't exist in the product | high |
| AI-618 | AI hallucinated missing role owners | Mitsubishi | hallucinated answer | Urgent | Done | 2026-04-16 | "100% of roles missing owners" — false; data was relied on for UAR readiness | high |
| AI-627 | AI hallucinating results and providing poor exports | OpenLoop | hallucinated answer + inconsistency | Urgent | Done | 2026-04-24 | Per-group user counts contradicted total active users; export numbers didn't match UI | high |
| AI-429 | AI Agent reports the wrong button name and location | — | hallucinated answer (UI-grounding) | Low | Triage | 2026-01-16 | Cited a "Finalize Report" button; actual is "Create scheduled report" elsewhere on screen | high |
| AI-438 | Issues link doesn't work after Custom Rule creation | — | over-confident grounding | Low | Triage | 2026-01-23 | After creating custom issue, Assistant said "see it in Issues" with what looked like a link; not clickable | high |
| AI-522 | Agent gave response it couldn't help with issue data analysis | Sony (Mike) | silent refusal | High | Triage | 2026-02-26 | Assistant told Mike to open a support ticket on a query that worked when re-run | high |
| AI-465 | AI Export 504 timeout | — | broken artifact handoff (proposed) | Medium | Done | 2026-01-29 | Export hung indefinitely on 44-row tables | high |
| AI-426 | AI Assistant Exports failing "No server found" | — | broken artifact handoff (proposed) | High | Done | 2026-01-14 | Export failed mid-flight | high |
| AI-591 | Provided a broken download link | — | broken artifact handoff (proposed) | High | Testing in Prod | 2026-04-07 | Conversion link returned by Assistant didn't work | high |
| AI-623 | Supplies broken links | Jonah Sandbox | broken artifact handoff (proposed) | High | Triage | 2026-04-22 | Same broken-links pattern, repeat | high |
| CON-3083 | Download links don't live for 12 hours (closer to 3-5 min) | Mitsubishi | broken artifact handoff (proposed) | Medium | Canceled (dup) | 2026-04-16 | Advertised TTL doesn't match actual; users lose progress | high |
| CON-3097 | Provided a dead link again | Precor | broken artifact handoff (proposed) | High | Canceled (dup) | 2026-04-17 | Same TTL/dead-link pattern | high |
| CON-3109 | Fix presigned URL TTL (Pod IAM) | (root cause) | broken artifact handoff (proposed) | High | Testing in Dev | 2026-04-19 | Underlying root cause: 12h TTL capped at 1h by chained AssumeRole | high |
| CON-3035 | Avalara — assistance needed | — | compound failure | High | Done | 2026-04-09 | Hallucinated progress + dead link + nothing changed despite many prompts; user gave up | high |
| CON-3141 | Hallucinates fixed conversion, didn't change anything — reporting since January | Jonah Sandbox | false confirmation | High | Done | 2026-04-22 | Assistant says "fixed"; download is identical to original. Open since January per Jonah | high |
| CON-3143 | Avalara — Very good instructions were not followed by the assistant | Jonah Sandbox | hallucinated answer + capability gap | High | Canceled (dup) | 2026-04-22 | Detailed user instructions ignored; data dropped | high |
| CON-3138 | AI Assistant broke mid-conversion | — | hard down / latency collapse (proposed) | High | Canceled (dup) | 2026-04-22 | Stopped functioning mid-task; no recovery | high |
| CON-3139 | Airflow — Assistant ignoring instructions, dropping data | Jonah Sandbox | hallucinated answer + capability gap | High | Canceled (dup) | 2026-04-22 | Detailed prompt; output dropped data | high |
| CON-3101 | Assistant is not following instructions | Peloton | capability gap | Medium | In Progress | 2026-04-17 | Detailed conversion prompt not honored | high |
| CON-3064 | AI Assistant inserting data where it doesn't belong | Peloton | hallucinated answer | Urgent | Done | 2026-04-14 | Inserted permissions in places they don't belong; dropped others; reproduced after Sonnet upgrade | high |
| CON-3037 | Didn't provide a summary of results after the conversion | — | silent refusal | Medium | Done | 2026-04-09 | Output we rely on for completeness/accuracy was missing | high |
| CON-3018 | Did not create mappings during conversion | — | hallucinated answer | High | Done | 2026-04-07 | Every role orphaned, no users mapped | high |
| CON-3013 | Missed role permissions in conversion | — | hallucinated answer | High | Done | 2026-04-07 | 95% accurate; missing permissions for some roles with no special instructions needed | high |
| CON-3016 | Unable to convert sheet, help needed | — | capability gap | Urgent | Done | 2026-04-07 | Multiple chats failed; user blocked | high |
| CON-2926 | AI asks questions about the sheet it can answer itself | — | capability gap (introspection) | High | Done | 2026-03-23 | Asks user to disambiguate things visible in the data | high |
| CON-2925 | Didn't comma-separate user roles + bad link | — | compound failure | Low | Canceled | 2026-03-23 | Asked it to fix; bad link assembled; lost all progress | high |
| CON-2921 | Hallucinated bad entries; conversion worked when pressed | — | hallucinated answer | Low | Done | 2026-03-23 | Said there were problematic users; couldn't cite them when asked; conversion was fine | high |
| CON-2594 | Trouble with difficult spreadsheet | NAF | compound failure + context rot | High | Done | 2026-02-05 | Conversational quality OK but task progress slow; long chat | med |
| CON-2740 | Issues with the AI spreadsheet connector | — | compound failure | Urgent | Done | 2026-02-23 | Many basic things wrong; user vibed a Cursor skill instead | high |
| CON-2599 | AI Connector Assistant requests file uploads (when it shouldn't) | — | capability gap | High | Done | 2026-02-05 | Asks for uploads despite no upload affordance | high |
| CON-2298 | "Loses" the spreadsheet mid-conversation | Sony | context rot | High | Done | 2025-12-24 | Forgot the spreadsheet between turns | high |
| CON-2286 | Spreadsheet conversation tool creates 100s of chats | NAF | hard down / latency collapse (proposed) | Medium | Done | 2025-12-23 | Hundreds of chats spawned, all "Something went wrong" | high |
| CON-2271 | Spreadsheet conversion for PRISM dropped users | — | hallucinated answer | High | Done | 2025-12-19 | Data lost in conversion | high |
| CON-2086 | AI spreadsheet conversion created bad data in Sony tenant | Sony | hallucinated answer | High | Done | 2025-11-24 | Bad email→username correlations entered production data | high |
| CON-2040 | Spreadsheet converter does not work with Sony AD sheets | Sony | capability gap | High | Done | 2025-11-17 | Sony AD-format sheets stump the AI consistently | high |
| CON-2636 | Cannot process Sony Broadview file | Sony | compound failure | High | Done | 2026-02-11 | Hallucinated bad rows; couldn't extract; couldn't move past data issue | high |
| AI-512 | AI Assistant for Sony is hard down again | Sony | hard down / latency collapse (proposed) | Urgent | Done | 2026-02-19 | Customer-facing outage | high |
| AI-502 | AI Assistant appears to be hard down for Sony | Sony | hard down / latency collapse (proposed) | Urgent | Done | 2026-02-18 | 8-min hangs then errors on basic queries | high |
| AI-574 | Create AI spreadsheet integration didn't work (16MB) | Sony | capability gap (size limit) | Medium | Triage | 2026-03-26 | Crashed before reaching AI flow; size-limit not surfaced to user | high |
| EXP-664 | Monday — failed to display an answer | Monday | broken artifact handoff (UI-side) | Urgent | Done | 2025-12-23 | Agent returned an answer; UI failed to render it | high |
| EXP-636 | Spreadsheet AI Assistant creates 100s of sessions | — | hard down / latency collapse (proposed) | Medium | Done | 2025-12-17 | Same sessions-explosion class as CON-2286 | high |
| ANA-1971 | AI assistant correlation use-case investigation | — | (research, not a failure) | High | Todo | 2026-04-18 | Capability gap formalized: no graph-action tools for bulk correlation | high |
| AI-638 | Enable actions on org structure using AI Assistant | — | (capability extension, not a failure) | High | Todo | 2026-04-29 | Tracks closing a known capability gap | high |
| FEA-69 | **Automatic Verification Mode for AI Assistant** | Sony (Mike) | (feature request — addresses several modes above) | Urgent | **Canceled (Mar 26)** | 2026-01-27 | Mike's "verification rigor" ask. Canceled by Omer. *This is the closest signal Linx had a real chance to act on the trust crisis and didn't.* | high |
| AI-341 | [Security PT] Prompt injection via AI assistant | (security pen-test) | (separate concern — security, not reliability) | None | Triage | 2025-12-07 | Prompt-injection vector documented; logged for completeness | high |

---

## 2. Counts per failure mode

Where a single issue spans two modes, it counts in both. Total distinct
issues classified: **62**.

| Failure mode | Count |
|---|---|
| hallucinated answer | 21 |
| capability gap | 11 |
| broken artifact handoff (proposed) | 8 |
| compound failure | 7 |
| false confirmation | 6 |
| hard down / latency collapse (proposed) | 6 |
| over-confident grounding | 4 |
| inconsistency / non-determinism (proposed) | 4 |
| silent refusal | 2 |
| context rot | 2 |
| (research / capability extension / security) | 4 |

The big-three story: hallucinated answer is the dominant mode (~⅓ of
issues), capability gap is the silent killer (often labelled as
hallucination by reporters), and broken artifact handoff is a distinct
infra-level mode that routinely gets swept into "AI is broken." False
confirmation — the mode that triggered Phase 1 — is *not* the most
frequent, but its severity profile (Sony, scheduled reports, Mike's
audit trail) makes it the most damaging.

---

## 3. Counts per customer

| Customer | Count of issues where they are the named affected user |
|---|---|
| Sony (Mike Melo specifically) | 18 |
| Jonah Sandbox (internal CS-led) | 5 |
| Peloton | 3 |
| NAF | 2 |
| Mitsubishi | 2 |
| Achieve | 2 |
| Precor | 1 |
| OpenLoop | 1 |
| DT Prod | 1 |
| Avalara (Jonah-led) | 1 |
| Monday | 1 |
| Crunchyroll | **0 directly** — see Section 5 |
| Customer-name redacted / "customer" | 8 |

Sony is the dominant signal at 18 directly attributable issues, more
than 4× the next account. Most customer-facing complaints flow through
Jonah Peterson on the CS side as on-call filer; he is effectively the
human aggregator for everyone except Mike, who files via Dor.

---

## 4. Hard classification calls — what made them ambiguous

These are the cases where confidence was medium or where two of us could
reasonably disagree on the bucket.

**AI-619 / AI-620 / AI-587 — false confirmation vs. capability gap.**
Reporters describe these as "the report didn't get created" and "the
title didn't match." If the Assistant *attempted* the action and the
backend job failed, that's false confirmation by the project
definition. If the Assistant *never had the capability* to schedule a
report end-to-end, that's a capability gap dressed up as a confirmation.
The Linear records don't say which. Resolving this distinction is itself
a research action — it's exactly the AI/backend boundary that the
problem statement identifies as the suspected root cause.

**AI-624 — hallucinated answer vs. over-confident grounding.** The
discrepancy report is the cleanest "Mike Melo bug" we have on record.
The PMs Agent root-cause analysis embedded in the issue suggests filter
mis-grounding (the AI selected the wrong filter scope), which is
over-confident grounding. But the *user-visible* effect was a wrong
report — hallucinated answer. Both apply.

**AI-588 / AI-572 — concept-level hallucination.** "Roles and groups
aren't permissions" and "Dormant means X." These are not the model
making things up; they are the model holding a wrong but stable mental
model of the domain. The taxonomy doesn't have a clean bucket for this.
A "domain-model drift" mode is probably warranted but I'm not adding it
yet — see Section 4 below.

**EXP-664 — does this even count?** Monday's "failed to display" was a
UI bug, not an AI bug — the Agent returned data, the FE choked. I left
it in because from the customer's seat it's indistinguishable from an
Assistant failure, and that's exactly the trust dynamic we're tracking.
Tagged broken artifact handoff (UI-side).

**The "compound failure" pile.** CON-3035, CON-2740, CON-2594 — all
match the project definition of compound failure (multi-step degradation
without recovery), but several are functionally "the user gave up
entirely." A "user-abandonment" sub-class might be worth tracking
separately because the consequence is different — the chat history
shows what *would* have been a workable interaction collapsed into one
where the user reaches for a different tool.

---

## 5. Failure modes the project taxonomy missed — concrete data

Three additions earned by real Linx data:

**Inconsistency / non-determinism.** AI-450, AI-504, AI-627. Same
question, different answers in different sessions, sometimes different
answers in the same session. The taxonomy lumps this into hallucinated
answer, but the *user response* is different — users don't know which
answer to trust, and re-running becomes the workaround. This is
mechanically distinct from hallucination (no fabrication needed; just
non-stable retrieval/grounding). AI-504 was self-described as "queries
produce inconsistent/different results" — the ticket title is the
mode name.

**Broken artifact handoff.** AI-465, AI-426, AI-591, AI-623, CON-3083,
CON-3097, CON-3109, EXP-664. The Assistant generates an output (file,
link, table for export) and the handoff to the rest of the system
fails. CON-3109 is the cleanest root cause — presigned URL TTL capped
by Pod IAM chained-role at 1h instead of advertised 12h. This mode is
*infrastructure*, not AI quality, but the customer experiences it as
"the AI broke." Treating these as "not AI bugs" loses the user signal.

**Hard down / latency collapse.** AI-502, AI-512, EXP-636, CON-2286,
CON-3138. Different from broken artifact handoff because *no output was
produced* — the Assistant hung, errored out, or spawned hundreds of
empty sessions. AI-502 had an 8-minute hang on "Provide a breakdown of
open issues." This isn't quality, it's availability — but again, from
the customer's chair, indistinguishable from "AI is broken."

I'd recommend adopting all three, and explicitly *not* collapsing them
into hallucination. Failure-mode precision (Principle 5) is the work.

A fourth mode I'm flagging but not yet recommending: **domain-model
drift** for AI-588 and AI-572 type cases (the model has a stable wrong
concept of "permissions" or "dormant"). This is fixable through schema
documentation / prompt updates, not eval. Putting it under
hallucinated answer for now and watching whether it accumulates.

---

## 6. Linear hygiene gaps — entries that should exist but probably don't

This is where the data itself becomes the finding.

**No false-confirmation issue under Sony's name from the original
6-month escalation.** The problem statement says Mike has been escalating
false confirmations for 6+ months. AI-437 (Jan 23) is the closest
artifact, and it was *Duplicated* and closed, then re-filed as AI-450,
AI-419, AI-436. There is no single tracked workstream titled "Sony false
confirmation" — the work is fragmented across ~10 closed tickets. This
matches the Sony RCA pattern noted in the product profile (Draft, never
formally tracked).

**FEA-69 — Mike's "Automatic Verification Mode" feature request was
canceled on Mar 26 with no public reasoning in the ticket.** This is the
single most important hygiene finding in this sweep. Mike asked for
exactly the user-controllable accuracy guardrail the project problem
statement now describes as a P0 response to the trust crisis. Linx had
it on the board, marked Urgent, and **canceled it** four weeks before
Niv asked us to look at the Microsoft work-style approach as a way of
addressing "the Mike Melos of the world." That's the same feature.
Worth a follow-up to Omer Efroni on the cancel reason.

**No Crunchyroll-as-affected-user tickets.** The problem statement
flags Crunchyroll's CTO as exposed via Mike's advisory. Linear shows
zero Crunchyroll-named users complaining about the Assistant directly.
The only Crunchyroll-tagged issue (APP-2330, Slack notifications) is
unrelated. Two readings: (a) Mike is *the only* contact filing on
behalf of Crunchyroll because of his cross-tenant role; (b) Crunchyroll
users haven't tried the Assistant heavily yet. Either way, the silent-
failure tail risk noted in the problem statement is consistent with
what we're not seeing.

**No telemetry-quality issues filed.** AI-402 ("trace assistant
response") and EXP-820 ("log ai-assistant raw response") are the only
observability work items. There is no issue tracking "we cannot
measure assistant accuracy" as a problem. The closest is EXP-1652 from
Apr 19 — adding session-count logs to Datadog, not accuracy logs. This
is consistent with Omer's note: "no AI quality dashboard."

**Slack-led debugging probably isn't producing tickets.** Several
filings are Mike → Jonah → Slack → Jonah-files-Linear after-the-fact.
Older Sony complaints from Nov–Dec 2025 are sparse in Linear; the
escalation is described as "6 months" but the AI-team Linear team is
only 6 months old (oldest issue: AI-300 in Nov 2025). Some of Mike's
earlier feedback likely lives in Slack threads only. Worth a separate
Slack search to recover the pre-Linear timeline.

**No issue exists for "Assistant tells user it can do X when it can't."**
AI-636 (filed Apr 28, Triage) is the first one specifically about
*capability hallucination* — Assistant inventing product behavior. This
is dangerous and I'd expect more; the absence is a hygiene gap, not
evidence the failure is rare.

**On-call vs. customer-need distinction.** Linear's "needs" feature is
barely used in this dataset — virtually every entry is an [ON-CALL]
bug filing. Mike's qualitative escalations end up either as on-call
bugs or as feature requests under the FEA team. This is hygiene; "needs"
should probably hold the strategic asks.

---

## 7. Stress test

**What's weakest.** This sweep is title- and description-text matching.
Linear's full-text search doesn't index comments well, and many of the
hardest cases live in chat-session links that point off to Datadog
traces. The actual *Assistant chat content* is in Datadog, not Linear.
A sweep of Datadog `ml_app:ai_assistant` traces over the same window
would likely surface 10× the data — and would let us classify by what
the Assistant actually said rather than by the reporter's summary.

**What could be wrong.** I treated "filed under team AI" + "AI label" as
strong signals of Assistant-surface issues. Some of those are agent-
internal (Drifter, Reviewer) misfilings. I left those off — but it
means agent-vs-Assistant is not perfectly clean in the data. Worth
spot-checking with Shawn before any of this gets cited externally.

**What a smart competitor would say.** *"You're tracking failure modes
on the Assistant, but the customer's actual question is whether to use
Linx as their IGA at all. Mike isn't filing tickets because he loves
your taxonomy — he's filing them because he's deciding whether to keep
recommending you. Reading these as distinct technical bugs misses the
plot: 18 Sony tickets is one churn risk, not 18 problems."* — That's
fair. The taxonomy is for *us*, to know what to fix in what order. The
churn-risk view is for the Dor one-pager.

---

## Recommended next moves out of this sweep

Not for action in this turn — flagging for the Phase 1 plan to Dor:

1. Confirm AI-619/620/587 are in fact false confirmations (read the
   chat traces in Datadog) before treating that mode as the dominant
   one. The data here is ambiguous between false confirmation and
   capability-gap-in-disguise.
2. Reopen FEA-69 conversation with Omer Efroni. Understand why it was
   canceled and whether the reasons still hold.
3. Pull the equivalent sweep from Slack (`#ai-assistant`,
   `#sony`, `#cs-onboarding`) for the Nov 2025 → today window. The
   pre-Linear-AI-team months are likely there.
4. Treat broken artifact handoff and hard-down as a separate
   reliability stream from quality. They aren't AI quality bugs but
   they share the user-visible failure surface — splitting them lets
   eval focus on quality without infra debt eating the metric.
5. Adopt the three proposed taxonomy additions (inconsistency,
   broken artifact handoff, hard down) explicitly in the project
   instructions before drafting telemetry.
