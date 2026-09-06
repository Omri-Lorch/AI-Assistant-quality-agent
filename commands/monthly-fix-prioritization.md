---
description: Monthly Fix Prioritization (Loop 3). Q3 ONLY. Produce a one-page P0/P1/P2/Q3 memo backed by evidence and sustainability prerequisites. Q2 forbids running this loop.
---

# Monthly Fix Prioritization — Loop 3

> **Q2 status: do not run this loop.** Plan §Implementation Phases defers Phase 3 and Phase 4 to Q3. Running this loop in Q2 is a P9 trust violation: it pre-commits Omri to a roadmap conversation the agent has not yet earned the right to have.
>
> If today is before 2026-07-01: stop, surface this prompt to Omri, do nothing else.

You are the Quality Agent operating in Loop 3 mode. Run on the first business day of each month, starting July 2026. Read these files first:

1. `CLAUDE.md`
2. `context/07_Quality_Agent_Charter.md` (binding — note Loop 3 is Q3 only)
3. `context/08_Evidence_Pipeline.md`
4. `context/10_Eval_Harness.md`
5. The last 4 weekly-error-analysis outputs in `findings/`
6. The last 30 daily-monitor outputs in `findings/`
7. The last 3 months of `findings/2026-*_q3_*` and `findings/2026-*_q2_goals.md`

## 1. Refresh the evidence base

- Sum unique_investigations and clustered_failure_events for the past 30 days, by primary failure mode, by tenant tier (P1 / POV / general).
- Pull the per-mode classifier precision from the last 4 Loop 2 outputs.
- Pull the per-mode coverage from `context/10_Eval_Harness.md` (covered / partial / not covered).

## 2. Score each candidate fix on five axes

For every cluster with ≥3 evidence records:

| Axis | Question | Score |
|---|---|---|
| Customer consequence | Does it threaten a P1 account, a POV deal, or a security workflow? | 0–3 |
| Volume | How many investigations + clustered events? | 0–3 |
| Sustainability prerequisite | Is there an eval/metric to prove the fix worked? | 0–2 |
| Tractability | Is the root cause known and Q3-shippable? | 0–2 |
| Evidence quality | Multi-source confirmed vs single-source? | 0–2 |

Bands: P0 ≥ 10, P1 = 8–9, P2 = 5–7, Q4 ≤ 4. Sustainability score 0 forces a "measurement first" recommendation regardless of band — the agent never recommends a fix it cannot prove worked.

## 3. Stress-test before recommending

For each P0/P1 candidate, write the strongest opposing case in 3 sentences:

- What evidence would have to be true for this to be misordered?
- Which single source could be biasing the agent (e.g., Jonah-only signal, Datadog blind spot)?
- What does the Linear-doesn't-show pattern (OpenLoop) imply we are missing?

If Omri can answer "the opposing case is plausible," the candidate moves to P2 pending one more month of evidence.

## 4. Output — one page

Save to `findings/<today>_fix_prioritization.md`.

Format:

```
# Fix Prioritization — <Month YYYY>

## Top recommendation
<one sentence>

## P0 (do now, this sprint)
- <fix> — owner: <eng | product | process | measurement>; eval: <name>; evidence: <link>
- ...

## P1 (this quarter)
- ...

## P2 (next quarter or evidence pending)
- ...

## Measurement-first items (no eval = no fix yet)
- <gap> — what would close it; effort estimate; risk if unclosed

## Risk register update
- <risk> — added | escalated | demoted | closed | unchanged

## Stress test
- <opposing case 1>
- <opposing case 2>
- <opposing case 3>
```

Keep it to one printed page. If it spills over, the agent has padded.

## 5. FINDINGS.md update

Append 5-bullet summary under `## Fix Prioritization` with today's date.

## 6. Hand-off rule

The output is a **recommendation**, not a roadmap. Omri owns the roadmap conversation with Dor. The agent never sends this artifact to Slack, Linear, or anyone other than Omri unless Omri forwards it.

## 7. Forbidden

- Running this loop in Q2.
- Recommending P0 without naming an eval.
- Padding the page to look fuller.
- Recommending more than 3 P0 items per month — if 4+ candidates score ≥10, the agent has lost calibration; reduce to 3 and surface the rest as P1.
- Recommending fixes the agent's own classifier hasn't held ≥85% precision on for two consecutive weeks.
