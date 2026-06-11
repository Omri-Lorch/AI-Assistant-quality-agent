# Phase 1 Synthesis — AI Assistant Quality Discovery

> Date: 2026-05-12
> Sources: Linear sweep (62 tickets), Datadog Pass 1, OpenLoop lost-POV feedback,
> Grain Sony (3 meetings), Slack #ai-agent-questions sweep (6 months)
> Compiled by: Claude Code / Omri

---

## What this tells us

- False confirmation is the highest-consequence failure mode and is completely
  unmeasured; Sony is invisible in the satisfaction analyzer; the most critical
  account cannot be verified by any current instrument.
- Domain-model drift is the hidden compound failure: the AI holds stable wrong
  concepts of core security terms ("dormant NHI," `updated_at`, "permissions") and
  applies them with confidence across months and across tenants — not random errors,
  systematic ones.
- Two distinct churn vectors exist (loud: Sony, stays and escalates; silent:
  OpenLoop model, walks with zero Linear/Datadog signal), requiring different
  detection and intervention strategies.
- The measurement gap isn't a gap in a dashboard — it's the meta-failure that makes
  all other improvements unverifiable: you cannot confirm a fix worked if you can't
  measure the thing being fixed.
- The internal framing of Sony's escalation as "out of scope" (Shawn, Feb 3) rather
  than as a reliability signal is the most diagnostic fact in the dataset: it explains
  why 6 months of customer signal did not produce roadmap change.

---

## 1. Evidence-weighted failure mode ranking

Scoring:
- **Volume**: ticket count + not-satisfied session count
- **Severity**: consequence if unfixed (customer name + outcome)
- **Measurability**: current Datadog signal (Yes / Partial / No)
- **Tractability**: root cause known; fix feasible in Q2

| Rank | Failure mode | Volume | Severity | Measurability | Tractability |
|---|---|---|---|---|---|
| 1 | **False confirmation** | 6/62 tickets | Extreme — Sony pull-the-plug; security action not done | **No** | Medium — root cause confirmed, fix requires eng |
| 2 | **Hallucinated answer** | 21/62 tickets + cross-tenant ❌ | High — security work redone; advisory warnings | Partial (satisfaction proxy) | Medium — two sub-types need separate treatment |
| 3 | **Domain-model drift** | ~6 tickets + ongoing Sony/Crunchyroll sessions | High — stable wrong concept applied with confidence | None | Medium — requires targeted eval coverage |
| 4 | **Capability gap (silent)** | ~8 tickets + unfiled | High — silent failures undetectable | Partial (not-satisfied without signal) | High — mostly feature buildout |
| 5 | **Measurement gap** | 0 tickets (meta-failure) | Extreme — all other fixes unverifiable | — | High — instrumentation work |
| 6 | **Broken artifact handoff** | 7 tickets | Medium — dead export links; retry workaround | Partial (export errors: 411/week) | High — root cause identified (CON-3109 TTL cap) |
| 7 | **Inconsistency / non-determinism** | ~6 tickets | High — same query, different security conclusions | None | Medium — needs eval infrastructure first |
| 8 | **Context rot** | 3-4 tickets + Slack support workaround | Medium — known workaround (restart session) | None | Medium — session length metric needed first |
| 9 | **Hard down / latency collapse** | 3 tickets | High — no fallback | Partial (monitors exist, all shadow/muted) | High — enable monitors |
| 10 | **Silent refusal** | 2 tickets | Medium | None | High — prompt fix |

### Top 5 — expanded

**1. False confirmation** (6/62 tickets; dominant in Grain + Slack)

The lowest-volume, highest-stakes failure. Six confirmed tickets (AI-587, AI-619, AI-620,
AI-521, CON-3141, and others). But every Grain meeting and ~30% of Sony's Slack ❌ sessions
center on it. Mike's foundational complaint isn't "wrong answers" — it's "you told me it
worked when it didn't. I can't redo three hours of security work."

Root cause confirmed by Dor and Niv on Apr 9: "AI calls API. Backend had some issue. It got
confused because of wrong messages from the backend about whether things were created or not."
This is not a prompt failure. It's an architecture gap: no post-action verification between
the AI layer and the backend.

The customer ask is precise: "I'd rather have it not waste time spinning cycles... if it just
says I don't know, or I can't do this."

**2. Hallucinated answer** (21/62 tickets; cross-tenant)

Most common by volume. Splits into two sub-types that need different fixes:
- **Random hallucination**: AI invents content not in data (Mike's email address as
  `michael.melo@linxsecurity.io`; Anna Sugai not existing when she did).
- **Domain-model drift hallucination**: AI applies a stable wrong concept confidently.
  These are not random — they recur on the same topics across months and tenants.
  Treat separately.

**3. Domain-model drift** (watchlist item; now earns its own ranking)

The dormancy threshold confusion is the clearest case: Sony (Jan 22–Mar 25), Crunchyroll
(Jan 22, Mar 17), and the AI-572 tech task all hit the same conceptual error — the AI's
understanding of "dormant NHI" diverges from the product documentation. Not a one-off error.
A stable wrong model of the domain.

Other confirmed drift concepts: `updated_at` / `last_updated` field existence, "permissions"
= roles + groups (AI-588), "Dormant" NHI threshold (AI-436, AI-437, AI-450, AI-572).

Each time Linx's data model or documentation changes, the AI's frozen concept diverges
further. The gap compounds.

**4. Capability gap (silent)** (~8 tickets + unfiled cases)

The UAR-by-entitlement MCP gap (OpenLoop Incident 2) is the clearest example: no ticket was
ever filed. The assistant surfaced all 24 Okta roles instead of filtering by entitlement
and punted to the UI. The customer walked. From Datadog's and Linear's perspective, this
failure doesn't exist.

Other unfiled capability gaps visible in Slack: "can you kick off a sync for me?" (Dec 20,
Discount Tire, ❌), "can you link identities for me?" (Jan 28, PayNearMe, ❌), "are you able
to review app password policies?" (Jan 17, Achieve, ❌).

The not-satisfied detector catches these as ❌ but produces no ticket. The pipeline from
detection to roadmap is broken.

**5. Measurement gap** (meta-failure; unmeasured)

The measurement gap is not a gap in a chart. It's the structural reason that quality
improvements are unverifiable. Current state:
- P1 customer (Sony) has zero entries in the satisfaction analyzer for 180 days.
- False confirmation has no dedicated signal.
- Model version is not in service logs (can't test Sonnet regression hypothesis).
- All quality monitors are shadow or muted.
- Session length is not tracked (can't measure context rot onset).

Every fix proposed in Q2 will ship without a way to confirm it reached the customer.

---

## 2. Cross-source consistency check

### Multi-source confirmed (high confidence)

| Claim | Sources |
|---|---|
| False confirmation root cause: AI/backend boundary | Grain Apr 9 (Dor verbatim) + Grain Apr 9 (Niv verbatim) + AI-521 description |
| Sony dormancy threshold failure (NHI dormancy concept wrong) | Linear AI-436/437/450/572 + Slack Jan 22/24/27/28 Sony sessions + Grain Apr 2 |
| Crunchyroll hitting same dormancy failure as Sony | Slack Jan 22 (Crunchyroll session ❌, same date as Sony) + Grain Apr 9 (Mike's advisory) |
| Sony is still active as of May 2026 | Datadog (May 8-11 activity) + Grain (May 7 meeting) + Slack (May 8-9 sessions) |
| Sonnet 4.5 upgrade date: Dec 10, 2025 | Slack #release-notes (Shawn announcement) + CON-3064 ("reproduced after Sonnet upgrade") |
| FEA-69 verbal re-commitment while canceled | Grain Apr 2 (Dor: "we're working on that") + Linear (canceled Mar 26) |
| OpenLoop AI-627 root cause: immature tenant data | Engineering RCA (shared by Omri) + AI-627 description |

### Single-source only (lower confidence)

| Claim | Source | Confidence flag |
|---|---|---|
| FEA-69 cancel reasoning | Linear status change only; Omer has left | Unknown — no explanation on record |
| Shawn's "out of scope" framing of Mike | Single Slack message Feb 3 | Could be a momentary read, not a standing team position |
| Sony executive one-pager committed May 7 | Grain notes (AI-generated); not transcript-confirmed | Not in Grain verbatim; confirm with Dor |
| OpenLoop POV "lost" | Verbal (Manpreet) | Contradicted — see below |

### Contradictions requiring resolution

**OpenLoop "lost POV" vs. active usage:**
Manpreet's verbal account says the POV was lost ("clunky"). But Slack shows OpenLoop with
113 questions / 50 sessions Apr 21–May 6, ranked 3rd across all tenants. The Apr 24 PMs
Agent summary says "Openloop — 6 sessions, all successful ✅." Either the POV extended /
reopened after the "lost" verdict, or "lost" refers specifically to a contract decision
point, not usage cessation. Raphael Bottino was described as "very busy with the OpenLoop
POV" as of May 11. **Resolution: Raphael 30-min meeting.**

**Sony being "unmeasured" in Datadog vs. clearly visible in Slack:**
Slack proves Sony is actively using the Assistant (sessions appear daily in the bot report).
Datadog says Sony has zero entries in `ai_assistant_conversations`. These can both be true
if the satisfaction analyzer's tenant filtering excludes Sony by some tag mismatch. This
is an instrumentation bug, not an absence of usage. **Resolution: Shon/Amir investigation.**

---

## 3. The measurement gap

| Problem | Current signal | Gap | Instrument to close it |
|---|---|---|---|
| False confirmation | None | "Claimed success ≠ action executed" has no metric | Post-action verification event in ai_assistant_service; compare AI response assertion to backend confirmation |
| Sony session quality | 0 entries in satisfaction analyzer (180d) | P1 tenant invisible to quality system | Investigate tenant mapping in ai_assistant_conversations; fix or re-scope |
| Model version per request | Not in service logs | Sonnet regression hypothesis untestable | Add `model_version` to ai_assistant_service log attributes, or fix LLM Obs SDK errors (293/week) |
| Hallucination rate by domain concept | None | "AI was wrong about dormancy threshold" has no signal | Eval suite: ground-truth Q&A for top 10 domain concepts; run on schedule, alert on regressions |
| Session length vs. quality | None | Context rot onset unknown; support told customers "bad practice" but no data | Add `session_turn_count` or `session_duration_seconds` to ai_assistant_conversations log |
| Silent capability gaps | Not-satisfied (partial) | Capability gap → not-satisfied ≠ ticket | Pipeline: not-satisfied ❌ with topic="capability_gap" → auto-create Linear triage item |
| Backend action outcome | None | Whether agent action produced a real backend change | Verification event: ai_assistant_service fires `action_verified` or `action_failed_backend` after API calls |
| Per-tenant quality trend | Satisfaction rate (if working) | Sony excluded; trend not tracked per-tenant | Per-tenant satisfaction time-series with 30-day moving average |
| Hard-down events | Monitors (all shadow/muted) | A Sony-style 8-min hang would not alert anyone today | Enable or create non-shadow versions of latency/error monitors |

**Priority order for instrumentation:**
1. Fix Sony in the satisfaction analyzer (blocks all Sony measurement)
2. Add model_version to service logs (unblocks Sonnet regression test)
3. Post-action verification event (directly measures false confirmation)
4. Session length metric (measures context rot)

---

## 4. The customer trust model

### Archetype A — Loud churn signal (Sony / Mike Melo)

**Behavior pattern:**
- Stays in the product; keeps using it despite active distrust
- Crafts support letters using the AI itself; escalates to LinkedIn/CEO
- Files tickets, joins Grain calls, asks AI to verify its own accuracy
- Grades the product ("B minus"), tracks grades over calls ("C" → "B minus" → pending)
- Jan 28: first "should we deactivate it?" signal. Apr 9: verbal pull-the-plug to CPO.
  May 7: "show me you have a real roadmap." The escalation trajectory is documented.

**What recovery requires:**
1. False confirmation fix — verified via Sony's sessions, not just engineering merge
2. An observable quality changelog (Apr 17: "is a changelog/release notes available?")
3. One explicit accuracy mode or confidence signaling (Mike's FEA-69 ask)
4. A trust-rebuilding touchpoint at leadership level (Dor committed to May 7 follow-up;
   delivery status unknown)

**Leading indicators (positive):**
- Sony's satisfaction rate in the analyzer (once the instrumentation bug is fixed)
- Number of ❌ sessions per week from sony_pictures tenant
- Mike stops prepending "Prioritize accuracy over helpfulness" to every query

**Leading indicators (negative):**
- Mike's next Grain call goes in the same direction as May 7 → Apr 9 → Apr 2 trajectory
- Crunchyroll account reaches same "advisory against" stage as Sony

### Archetype B — Silent churn signal (OpenLoop / future POV losses)

**Behavior pattern:**
- Hits a failure during POV or early use
- Characterizes as "clunky" (low-specificity exit signal)
- Walks without filing a ticket; produces zero Datadog, zero Linear signal
- The AI-627 fix (marked Done) never reached the customer's trust — deal didn't close
- The actual root cause was not in the AI layer at all (SE process failure, immature data)

**What prevention requires:**
1. Tenant readiness gating — AI is blocked from user-facing queries until data pipeline
   is stable (the "enforce analyzing" flag must stay on until readiness threshold met)
2. SE tooling — observable tenant readiness score before flag removal
3. POV quality outreach — proactive check-in at day 7 and day 14 of a POV, before
   the customer forms a final opinion
4. Not-satisfied → action pipeline — every ❌ in a POV tenant generates a CS alert

**Leading indicators:**
- POV-tenant not-satisfied rate (0-30 day cohort)
- "enforce analyzing" flag removal events (log these in Datadog)
- Churn attribution data from CS/CRM (currently unknown)

---

## 5. The 5 most important problems

These are not the 5 most common. They are the 5 that, if fixed, change the trajectory.

### Problem 1: No verification at the AI/backend action boundary

**Statement:** When the AI calls a backend API and the API fails or returns an ambiguous
response, the AI reports success to the user.

**Evidence:** AI-587, AI-619, AI-620, AI-521 (Linear); Grain Apr 9 (Dor verbatim root
cause confirmation); Slack Feb 27 Sony session (5 ❌ sessions on same day, all bulk report
creation); Slack Apr 20 Sony sessions (persistent false confirmations on scheduled reports).

**Root cause:** Confirmed. AI layer is not informed of backend action outcome in a reliable
way. The API response is ambiguous; the AI interprets ambiguity as success.

**Fix requires:**
- Engineering: post-action verification event — after any mutating API call, fire a
  verification read that confirms the action persisted. Surface the verification result
  to the AI explicitly.
- Prompt: explicit uncertainty instruction — if verification is unavailable or returns
  ambiguous signal, AI says "I submitted this request but couldn't confirm it completed.
  Please verify in the UI."
- Product: a user-visible confirmation/failure state in the UI as a fallback layer.

**Risk if unfixed:** Sony walks. Mike Melo is in "last ask before decision" mode as of
May 7. The false confirmation failure is the explicit reason given for the pull-the-plug
threat.

---

### Problem 2: Sony is invisible in the quality measurement system

**Statement:** The P1 customer has zero entries in the production satisfaction analyzer
for 180 days, meaning we cannot measure whether any quality improvement reaches them.

**Evidence:** Datadog Pass 1 (zero results when querying Sony tenant_id in
ai_assistant_conversations); Slack (Sony sessions appear daily in the bot report — usage
is confirmed, measurement is not). Contradiction implies a tenant-mapping bug, not absence
of usage.

**Root cause:** Unknown. Possible: tenant-ID mapping bug in ai_assistant_conversations,
session tagging gap, or analyzer not covering Sony's session format. Ask Shon/Amir.

**Fix requires:**
- Engineering: investigate why Sony (tenant `6798bd5282c47c0acc1060a0`) is absent from
  ai_assistant_conversations while present in ai_assistant_service logs.
- If it's a mapping bug: fix tag propagation.
- Once fixed: build a per-tenant quality trend dashboard (30-day moving average by tenant).

**Risk if unfixed:** Every Q2 quality improvement ships without a way to confirm it reached
Mike Melo. Every customer commitment from Dor is unverifiable.

---

### Problem 3: Domain-model drift on core security concepts

**Statement:** The AI holds stable wrong concepts of Linx's core security terms —
"dormant NHI" threshold, `updated_at` / `last_updated` field existence, "permissions"
semantics — and applies them confidently across months and across tenants.

**Evidence:** AI-436/437/450/572 (dormancy threshold); AI-550/569/588 (field + permissions
semantics); Slack Sony sessions Jan 22, 24, 27, 28, Mar 25 (dormancy + updated_at); Slack
Crunchyroll Jan 22, Mar 17 (same dormancy failure, same updated_at query); Grain May 7
(Mike: "AI asserting updated_at didn't exist when it did" — recurrence, months later).

**Root cause:** Hypothesized. The AI's world model of Linx's data schema is not refreshed
when Linx's data model changes. Eval coverage probably doesn't include domain-specific
concept tests. Niv confirmed daily evals exist, but their coverage is unknown.

**Fix requires:**
- Product/Engineering: targeted eval suite for the top 10 Linx domain concepts. Run on
  every model update and every data-model change. Alert on regression.
- Prompt: explicit uncertainty instruction for system-state questions ("I am not certain
  whether this field is currently populated in your data — please verify in the UI").
- Process: when data model changes, trigger an eval run before prod deployment.

**Risk if unfixed:** Every time Linx ships a data-model change, the AI's worldview diverges
further. The gap compounds silently. Crunchyroll saw the same dormancy failure as Sony;
if Crunchyroll's CTO investigates further, Mike's advisory becomes a data point, not an
outlier.

---

### Problem 4: Not-satisfied signal does not produce tickets

**Statement:** The not-satisfied detector (ai_assistant_conversations) flags sessions as ❌
but produces no downstream action — no ticket, no CS alert, no escalation. The OpenLoop
UAR-by-entitlement capability gap has no Linear ticket because no one created it.

**Evidence:** OpenLoop Incident 2 (no ticket); Slack Discount Tire Dec 20 (❌, no ticket);
Slack PayNearMe Jan 28 (❌, no ticket); Slack Achieve persistent query failures Apr 21-May 6
(❌ in multiple sessions, no ticket visible). Cross-reference: Shawn's Feb 3 comment shows
the team reviewing individual sessions but this review is manual and unsystematic.

**Root cause:** No pipeline from ❌ signal to action. Manual session review (Dudi) covers
sample of sessions, not all. High-volume tenants (Achieve: 498 questions in 15 days) have
too many sessions to review manually.

**Fix requires:**
- Process: ❌ in a POV tenant → CS alert within 24 hours
- Product: ❌ with recurring pattern on same topic → auto-create Linear triage item
- Engineering: rate threshold — if a tenant has >3 ❌ sessions in a week on the same
  topic, auto-escalate for review

**Risk if unfixed:** OpenLoop is a repeat pattern, not an outlier. Every lost POV that
starts with an AI failure and ends with zero ticket produces the same invisible churn.

---

### Problem 5: Tenant data readiness not gated

**Statement:** The AI can query tenant data before the data pipeline has finished
processing, producing confident wrong answers that look like hallucinations to the customer.

**Evidence:** OpenLoop AI-627 RCA (SE removed "enforce analyzing" flag; AI queried
immature data; 4 PRs in 3 days; first fix not hermetic). This failure presents as a
hallucination to the customer and gets filed as one — the root cause is a process failure,
not a model failure.

**Root cause:** Confirmed. "Enforce analyzing" flag is meant to gate AI access until data
is ready; SE removes it prematurely during onboarding. No enforcement, no tooling to show
SE when the tenant is actually ready.

**Fix requires:**
- Engineering (Shawn): robust AI behavior when querying immature/partial data — either
  block the query, or surface a "data may be incomplete" warning.
- Process/SE tooling (Dor): observable tenant readiness metric; flag removal should
  require explicit readiness confirmation, not just SE judgment.

**Risk if unfixed:** Every new tenant onboarding is a potential AI-627. This is a
silent-churn multiplier: POV customers hit wrong answers, conclude the product doesn't
work, walk without filing a ticket.

---

## 6. Scope boundary check

**Explicitly out of scope per CLAUDE.md:**
- Autopilot agent design
- AI Governance / Agentic AI Identities
- MCP Gateway
- AI Enhancement features (unless they affect Assistant output)

**Risk of leaving them out:**

*MCP Gateway:* The UAR-by-entitlement MCP gap is an in-scope capability gap that only
manifests via MCP. Leaving MCP Gateway out of scope doesn't mean ignoring the gap — it
means filing a ticket for the capability failure without designing the MCP feature.
Recommendation: file the ticket; don't let "out of scope" prevent tracking.

*AI Enhancement features:* FEA-69 ("Automatic Verification Mode") is classified as an
AI Enhancement but its cancellation is the primary cause of the unresolved Sony guardrail
request. The scoping boundary here is too clean. An "accuracy mode" prompt behavior
doesn't require shipping FEA-69 as a feature — it can be a prompt-level change that falls
in scope. Recommend: reframe FEA-69's intent as a prompt design problem, not a feature.

*Data-readiness gating:* The "enforce analyzing" flag is an SE/onboarding process, not
the Assistant itself. But its effect is entirely visible as an Assistant quality failure.
This should be a cross-functional action item, not left out.

---

## Stress test — 3 weakest assumptions

**Assumption 1: Sony represents the product quality problem.**

Sony is 18/62 tickets and one deeply technical, adversarial user with exceptional domain
knowledge. Achieve has 498 questions in 15 days with much lower complaint density. It's
possible that Mike's failure mode — complex multi-step security investigations, long sessions,
bulk-creation workflows — is not the median use case.

*What would have to be true for this to be wrong:*
Achieve's not-satisfied sessions (3/147 in the latest 15-day period, plus persistent query
reproducibility issues) are showing a milder version of the same problem. If we pulled
Achieve's top-failing sessions, we'd likely find hallucinated answers and capability gaps,
not satisfaction. The difference may be engagement depth, not failure rate.

*Verdict:* Sony is an extreme signal, but the direction is the same. Fixing for Mike
probably helps the median user; the reverse is not guaranteed.

---

**Assumption 2: The Sonnet upgrade caused the Dec 2025–Jan 2026 quality spike.**

CON-3064 explicitly attributes a regression to the Sonnet upgrade, and the Dec 10, 2025
announcement precedes the Jan 22–27 Sony dormancy failure cluster by 43 days. But the
correlation is suspicious. The Dec 12 not-satisfied sessions (NAF, Permira, DutchBros)
appear just 2 days after the upgrade — too fast for a regression to manifest at scale.

*What would have to be true for this to be wrong:*
The Jan spike could reflect increasing engagement (Mike used the product more heavily in
Jan) rather than degraded quality. The Sonnet upgrade may have improved some things while
regressing others. Only model-version-tagged Datadog data (not currently available) can
settle this.

*Verdict:* The correlation is real; causation is unconfirmed. Adding model_version to
service logs is a Q2 P0 regardless of this assumption.

---

**Assumption 3: OpenLoop is a silent churn signal.**

The "lost POV" framing is based on Manpreet's verbal account. But Slack shows OpenLoop
with 113 questions/50 sessions Apr 21–May 6 — 3rd highest across all tenants — and all
sessions marked satisfied on Apr 24. Omri's May 11 DM to Raphael says "I know you were
very busy with the OpenLoop POV" — suggesting the engagement is still live.

*What would have to be true for this to be wrong:*
The "lost" characterization was about a specific contract decision (e.g., the POV didn't
convert to paid in the first evaluation window) but usage continues on a trial extension.
If the POV is still open and going well, the silent churn archetype is premature.

*Verdict:* Resolve this at the Raphael 30-min meeting before building the POV-quality
intervention around the OpenLoop case as confirmed lost churn.

---

*This document does not contain Q2 goals. Run /q3-goals, which reads this as input.*
