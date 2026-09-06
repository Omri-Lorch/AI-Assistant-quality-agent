# Agent Queue — How To Read This Folder

> Owner: Omri
> Read on: every review of agent output
> Source: `context/09_Issue_Raising_Policy.md`, `context/08_Evidence_Pipeline.md`
> Charter: `context/07_Quality_Agent_Charter.md` §8

This folder is where the Quality Agent puts everything that is not yet a finding accepted into `findings/`. Folder structure:

```
findings/agent_queue/
├── README.md                      <-- this file
├── raw/
│   └── <date>.jsonl               <-- one evidence record per line; Loop 1 output
├── drafts/
│   └── <date>_<failure_mode>_<tenant>.md   <-- Level 1 drafts (default for Q2)
│   └── <date>_LEVEL2_<failure_mode>_<tenant>.md   <-- Level 2 drafts (Q3 only)
├── incidents/
│   └── incident_<date>_<tenant>.md         <-- P1 hard-down / Sony false-confirmation memos
└── auto_created/
    └── <date>_LEVEL3_<failure_mode>_<tenant>.md   <-- Level 3 records (Q3 only, narrow patterns)
```

---

## How to review

### Daily (weekday): drafts + incidents

1. Open `incidents/` first. SLA says any P1 memo here is < 4 hours old. Page Dor on anything you haven't already.
2. Open `drafts/<today>` and `drafts/<yesterday>`. For each draft:
   - **Accept**: move the file to `findings/<date>_<original-name>.md` and append a 5-bullet summary to `findings/FINDINGS.md`.
   - **Reject**: move to `agent_queue/rejected/<date>_<original-name>.md` with a one-line reason at the top. The agent reads `rejected/` weekly and recalibrates.
   - **Edit-and-accept**: update inline, then move to `findings/`. Track the diff for the weekly precision count.
3. `raw/` is the source of truth for every signal the agent saw. Don't review it daily; read it when a draft surprises you and you want to see the underlying intake.

### Weekly: precision count

Loop 2 (Monday) computes the prior week's accept/reject/edit ratio per failure mode. If a mode is rejected >50% of the time, that mode's precision is below threshold and it gets demoted to Level 0 per `context/09_Issue_Raising_Policy.md` §7.

### Monthly: archive

Every first business day of the month, `quarterly-self-review` (or a manual sweep) archives:
- Drafts older than 30 days that were never reviewed → `agent_queue/rejected/` with reason `stale-no-review`.
- Drafts in `findings/` that have been promoted to Linear issues → moved to `findings/promoted/`.

---

## What not to look for here

- **Linear issues created by the agent.** Q2: zero. Q3: only after thresholds. The folder records the *intent*, not the API call's result. If a Linear issue exists, the file in `auto_created/` will name it.
- **Verbatim user prompts.** Charter §10 forbids storing them. If you see one, the agent has violated policy — flag it in the next quarterly self-review.
- **Out-of-scope items.** Charter §2 out-of-scope surfaces never produce drafts. They land in `raw/` with `in_scope: false` and stay there.
- **Speculation.** Drafts cite sources; they do not theorize. If you see a "this is probably because..." line without a source, edit it out before accepting.

---

## File naming

- Lowercase, dashes, no spaces.
- `<date>` is `YYYY-MM-DD` for daily artifacts, `YYYY-MM` for monthly.
- `<failure_mode>` matches the vocabulary in `context/07_Quality_Agent_Charter.md` §4 (substitute spaces with `-`, e.g. `false-confirmation`).
- `<tenant>` matches the canonical tenant alias in `context/08_Evidence_Pipeline.md` §4 (e.g., `sony`, not `sony-pictures`).
- `LEVEL2` / `LEVEL3` prefixes only when applicable.

---

## Operational rule

If this folder accumulates more than 14 unreviewed drafts at any time, the agent stops drafting new Level 1 items and switches to Level 0 only until the queue is reviewed. Reasoning: an unread queue is the same trust failure pattern as Sony reading "false confirmation" — output produced, handoff fails (Charter §4 broken artifact handoff). The agent does not become an instance of the failure mode it was built to detect.

---

## Stress test

Weakest assumption: that Omri reviews this folder daily on weekdays. The 24-hour SLA may not survive Sony work weeks. Mitigation: the reviewer-bandwidth gap is itself a Loop 2 self-finding (`context/09_Issue_Raising_Policy.md` §6), and the queue stops accepting drafts at 14 unread items.

Second weakest: that the folder structure is stable. If we end up needing a "ready-for-eng" tier between drafts and findings, add it before Q3. Don't retrofit.
