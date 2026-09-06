# Linear Sweep — What Got Lost in Compression

> Date: 2026-05-04
> Source: Linear sweep "what got lost" pass — signals that didn't survive into the compressed table
> Status: working notes; some items confirmed, some hypotheses to test

These are the threads worth pulling that the structured table dropped. Treat as discovery seeds, not findings.

## Surface fork — open question

- **CON- vs AI- ticket prefixes cluster on different failure modes.** CON tickets skew toward instruction-adherence and false-confirmation; AI tickets skew toward hallucination and capability-gap. Open question: same Assistant on different workloads, or two different surfaces? Slack Amir/Shon to resolve. Determines whether one-pager has one P0 or two.

## Model regression hypothesis

- **CON-3064 explicitly attributes regression to "the Sonnet upgrade":** *"I reproduced this after the Sonnet upgrade."* Model-version → quality-regression link is in-ticket. Test: correlate ticket spikes against model-rollout dates in Datadog.
- **"Sonnet upgrade" appears in CON-3064 only — I never searched for it explicitly.** A query for `sonnet` or `model upgrade` across the issue history might surface a regression cohort missed entirely. Hold off — test in Datadog first, not more Linear archeology.

## Sony exposure profile

- **AI-587 + AI-624 (both Sony Mike Melo, ~2 weeks apart, no link).** Same customer, same surface, same person — closed independently. Suggests no per-customer ticket clustering at triage.
- **AI-619 only ties to Sony via a Datadog URL embedded in description** (`email:michael_melo@spe.sony.com`). Customer-name-in-title search would have missed it. Sweep underestimates Sony — real count higher than what surfaced.
- **Sony tickets lean heavily Mike Melo / Tyler Reed "named user reports it."** No tickets from CISO/security-leadership at Sony in the window. Either Mike is funneling everything, or leadership-level concerns aren't reaching Linear. Datadog tenant-scoped query will tell us if Sony usage concentrates on a small set of users — if Melo's account stops, does Sony's Assistant usage drop to near zero?
- **Mike Melo writes complaint reports using the AI itself.** AI-437: *"I asked the AI assistant itself to help draft this report, which it did transparently."* The customer is using the broken tool to document its brokenness — signal about how embedded it is.

## Raphael Bottino — internal super-reporter

- **PRD-8720 ("AI Assistant not functioning properly"), bare title, sat in Triage 5 months.** Opened by Raphael Bottino.
- **Raphael also opened AI-439, AI-429, AI-438, AI-636, AI-470** — all Assistant quality issues.
- This person sees a lot. PRD-8720 may be the tip of an iceberg in his head. **Action: 30-min meeting this week.**

## Counts are an undercount

- **Three batches of "Duplicated" tickets** (AI-437, AI-413, AI-569, AI-470, CON-3097, CON-3139, CON-3143) consolidate into a smaller number of root tickets. **Real failure-event count is higher than 92 — that's unique investigations, not unique customer reports.**
- Don't quote 92 to Dor. Quote *"92 unique investigations; real failure-event count is higher, exact unknown until we instrument."*

## Performance regressions, not just correctness

- **AI-302 (Nov) flagged 3-min profile/policy generation as a regression from "30 seconds."** No follow-up ticket establishes whether the 30s baseline returned. Quiet metric — confirm in Datadog. Latency is a quality signal we'd otherwise miss.

## Revenue exposure

- **Single-P0 customers — first-impression failures.** OpenLoop AI-627; Monday EXP-664. Worth knowing whether these accounts churned, expanded, or stayed flat — strong signal about whether AI-quality issues are revenue-affecting.

## Linear hygiene (lower priority)

- **AI-551 canceled 1 min after creation** (18:51 → 18:52). Hallucinated Melo's email as `michael.melo@linxsecurity.io` and claimed Anna Sugai didn't exist. Fast cancel = either dup-of-something-not-linked, or someone decided not worth tracking. Park.
- **CON-2618 (Feb 9) — 4 points, completed Mar 11.** Month-long fix when most CON tickets close in days. Outlier — was this hard, or did it sit? Park.
- **Two labels for the same thing.** `AI assistant` (13 issues) vs `AI` (most of the rest). Implies incomplete label migration. Linear admin check, not a strategy item.
- **AI-485 due 2026-03-31, still Todo as of 2026-05-04.** Missed by ~5 weeks. AI-628 (due 2026-05-09) worth watching for same drift.

---

## What this changes for Datadog Pass 1

These nuggets refined the Datadog prompt. Specifically:
- Check whether model version is logged (tests Sonnet regression hypothesis)
- Check whether Datadog services represent one Assistant or multiple (resolves CON vs AI)
- Pull canonical Sony tenant ID, use it as source of truth (not customer name in titles)
- Check for latency monitors / SLOs (not just correctness)
- Scope Sony query by user — does usage concentrate on Melo + Reed?
