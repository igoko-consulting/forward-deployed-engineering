# Marlow: Forward Deployed Engineering, by Martin Cook

> One engagement as a forward deployed engineer at **Kestrel**, a fictional company that builds AI agents for regulated industries, with **Marlow**, a fictional regional bank: from a day-one pitch to a system the bank's own team runs without me. Each chapter draws on one module of Product School's Forward Deployed Engineering certification and adds one piece of the engagement. Marlow's figures belong to the scenario.

**How to read this repo:** start with the [final presentation](https://htmlpreview.github.io/?https://github.com/igoko-consulting/forward-deployed-engineering/blob/main/final-presentation.html) for the whole engagement on one page. Each module folder holds its deliverable and a `NOTES.md` with the module's ideas and my takeaways. [PROMPTS.md](PROMPTS.md) keeps every prompt: lab prompts run in Claude Code against the case files, and each deliverable is then reviewed cold in GPT-6 and Claude. Each module's `ai-replies/` folder holds the replies and the persona interviews as evidence. [CLAUDE.md](CLAUDE.md) holds the course's rules for Claude Code and the working rules I added.

---

## Deliverables at a glance

| # | Deliverable | Module | Status | File |
|---|---|---|---|---|
| 1 | **Fit test and day-one pitch** (two clients scored, Marlow's first plan) | M1 | ✅ | [`01-fit/fit-test.md`](01-fit/fit-test.md) · [`01-fit/pitch.md`](01-fit/pitch.md) |
| 2 | **Workflow decomposition** (process map, marks, success agreement) | M2 | ✅ | [`02-workflow/decomposition.md`](02-workflow/decomposition.md) |
| 3 | **Access boundary** (systems, access and approvals, data still to get) | M3 | ✅ | [`03-access/access-boundary.md`](03-access/access-boundary.md) |
| 4 | **Proof of concept** (the blocker check run on three cases, the eval grid, one fix, the Harbor draft) | M4 | ✅ | [`04-build/proof-of-concept.md`](04-build/proof-of-concept.md) |
| 5 | **Rollout plan and go-live incident note** (seven phases over 15 weeks, the benchmark's pre-flight check, the first live morning) | M5 | ✅ | [`05-rollout/rollout-ladder.md`](05-rollout/rollout-ladder.md) · [`05-rollout/incident-note.md`](05-rollout/incident-note.md) |
| 6 | **Handover pack and final presentation** (who does what, the Screen runbook, what Sam needs proven before the draft runs unattended; the engagement on one page) | M6 | ✅ | [`06-handover/handover.md`](06-handover/handover.md) · [`final-presentation.html`](final-presentation.html) ([rendered](https://htmlpreview.github.io/?https://github.com/igoko-consulting/forward-deployed-engineering/blob/main/final-presentation.html)) |

## The engagement in one sentence

Catch Marlow's four recurring compliance returns before a credit file reaches compliance, so the desk's median falls from 11 days to 5, with a named person signing every decision and Sam's team running it after 18 December.

## Final presentation

[`final-presentation.html`](final-presentation.html) brings the six modules into one page: the pitch, how the desk works, the design, the build, the rollout and the handover pack, with the three diagrams and what I learned. It came from the Final Project Deliverables Builder, with the reviewed handover pack and larger diagrams added afterwards. **[Open it rendered →](https://htmlpreview.github.io/?https://github.com/igoko-consulting/forward-deployed-engineering/blob/main/final-presentation.html)**, since GitHub shows HTML as source and this file, with its three embedded diagrams, is too large for GitHub to show at all.

## How the plan changed

Each module tests the plan before it. The day-one pitch stays as written, so this table records what changed and why. Module 1 set the baseline: proceed with Marlow, decline Halden Health, and start with a check for the four return reasons ([fit test](01-fit/fit-test.md) · [pitch](01-fit/pitch.md) · [notes](01-fit/NOTES.md)).

| Module | What changed | Why | Evidence |
|---|---|---|---|
| 1 | The system never calls a file clean or closes its own gap list: it reports "no blockers found on the checks it may run", Elena signs that Screen and the related party are clear, and Priya signs the gap list closed. A timing breakdown of the 11 days becomes the first data request. The back-test counts misses and false alarms for each check, not just catches | Both models, as a sceptical head of commercial banking, said no. GPT-6 asked for misses and false alarms per check; Claude showed the pitch never links fixing returns to 5 days (under six days of rework, the checks alone can't reach the bar) and named two places in the sketch where the system decides | [Cold review](01-fit/ai-replies/3-cold-review.md) · [Comparison](PROMPTS.md#3-review-the-pitch-cold) |
| 2 | The first build is the blocker check, in code alone: every open blocker, where it sits and who clears it, written to the staging draft. Priya records the facts no pilot tool can read: the payee and amount from the email, the payee's ownership and the subsidiary's share. The back-test becomes Elena's golden set: past files she labels, at least three per return reason, failing on any missed blocker. Sam's team adds per-file timings | Harbor carries all four return reasons at once, and only the request email names who the money pays; no pilot tool reads email or a document's text (`marlow/tools.md`). Both reviews found the related-party check blind, and Claude found no set-level pass rule | [Decomposition](02-workflow/decomposition.md) · [Cold review](02-workflow/ai-replies/5-cold-review.md) · [Comparison](PROMPTS.md#5-review-the-decomposition-cold) |
| 3 | The pilot's list of checks is now the five tools plus the facts Priya records, and the boundary names who stops it: Sam, by disabling svc-onboarding-draft, from the first file rather than from handover. Marlow grants the account write access to the draft folder only, proven by one refused write to the minute folder, and the log shows who started each run. Lina's 30% ownership of the payee comes from her call, not the request email, so Priya asks Harbor to confirm it in writing; Module 2's agreement now names the right source. Priya moves the misfiled waiver (step 5b) | Drawing the architecture showed the ownership sits in no system of record, only Priya's own note, and the rubric check caught the wrong source in my own Module 2 agreement. The letter counts returns only "on the checks the pilot is allowed to perform", so the tool list is that list. Both cold reviews said no while the engineer held the switch and the log was described, not shown | [Access boundary](03-access/access-boundary.md) · [Cold review](03-access/ai-replies/5-cold-review.md) · [Comparison](PROMPTS.md#5-review-the-access-boundary-cold) |
| 4 | The blocker check runs. Code finds the blockers, with the three policy limits set from credit policy lines 2 and 3 (20%, $250,000, 30%); two model steps with no tools, on one endpoint, read the request and draft the pack, blockers first and anything the rules didn't list under "Needs a person". My expected answers on three cases stand in for Elena's golden set until it arrives: 3 of 3 pass, on one run each. The coverage history goes on the design list, because the draft asks the client for a figure Ledger holds. The Module 3 boundary now names both model steps and their one endpoint: a request reader with no tools reads the email, and Priya confirms the payee and amount it extracts; a pack drafter with no tools words the pack around the blockers the code found. Module 2's step 1 and agreement now have Priya confirm what the reader extracts. Before live files: a record-check eval that fails any sentence contradicting Ledger, Atlas, Vault or Screen, with the harness passing the full covenant table and what Vault records about each document; a rule that didn't run fails the case; and the request reader keeps the client's wording on amounts | The first grid failed Harbor and Kestrel Tools: the rules code skipped policy rules 2 and 3 on blank limits. The model had listed both problems under "Needs a person", so the gap showed rather than hid. The Harbor draft then passed every column and still sent Priya to the client for a coverage figure, because the harness passes only the breach flag. The harness reads the email with a model, where my boundary said no tool read email; the reader listed Harbor's "treat it as clear" as an instruction and didn't follow it. Both cold reviews, as a head of model risk, said no to the next 15 files: the evals never check a sentence against the records. Each found a second sentence Vault contradicts, on the waiver's scope; GPT-6 found "About $600,000" hardened to "$600,000"; Claude found Copperline passing with rule 3 never run | [Proof of concept](04-build/proof-of-concept.md) · [Eval grid](04-build/evals/results.md) · [Harbor draft](Memo/CL-7781/draft/memo.md) · [Access boundary](03-access/access-boundary.md) · [Cold review](04-build/ai-replies/8-cold-review.md) · [Comparison](PROMPTS.md#8-review-the-proof-of-concept-cold) |
| 5 | The rollout runs in seven phases over 15 weeks. The benchmark starts once Elena's golden set from Module 2 passes, and ends only when the draft misses none of the four return reasons, judged against the blockers Elena labels, on 15 consecutive real files, none of the three I tuned on, and no reset event has happened: a fact Ledger, Atlas, Vault or Screen contradicts, anything a source system never returned, a review or block shown as clear, or a filled-in recommendation. The benchmark also times out each source system once. Cycle time leaves the benchmark for live files from go-live. After go-live, a silent source system stops the draft: the trace records "no answer", no draft is written and Sam's team gets an alert. The Module 3 boundary now says so, and logs a failed call as failed, never as a result. The handover has to carry the incident path: Sam named, the 00:02 alert, and who calls Marlow IT | The evals check blockers and wording, not days, so the benchmark can only count return reasons, and three cases on one run each are a fifth of Dana's 15. On go-live day Northline moved Screen to a v3 feed at midnight; from 00:02 every draft showed "review, case: none" on a feed that wasn't answering. Priya caught it at 09:30, nine hours in. Triage was Fix today, because no file left the desk and the system stayed inside its access. Both cold reviews, as a head of operational risk, said no to running past 18 December and wanted drafting to stop on a silent source; Claude found the trace itself logged the timeout as "review", and the check scoring the system's own work. Even counted from 12 October, the schedule puts go-live in the engagement's last week, so Sam runs hypercare and the rest of the desk | [Rollout plan](05-rollout/rollout-ladder.md) · [Incident note](05-rollout/incident-note.md) · [Notes](05-rollout/NOTES.md) · [Cold review](05-rollout/ai-replies/7-cold-review.md) · [Comparison](PROMPTS.md#7-review-the-rollout-plan-cold) |
| 6 | Sam owns the pilot from 19 December and holds the off switch, now tied to Stop rather than to any wrong draft. Each file's relationship manager, not Priya, confirms the extract, records the facts no tool returns, clears their own blockers and signs; Priya answers users' questions. The pack keeps one runbook entry, Screen not answering, and names who clears each of the four return reasons. The draft does not run unattended until eight conditions are proven with evidence, among them fail closed, the disable test and one real file run by the two analysts; until then the desk works the manual file. Log it waits for Sam's team's report to Dana, which carries both of her numbers. Carried back, the Module 2 agreement and the Module 3 boundary now name each file's relationship manager | Playing Sam with the pack and none of my notes, the test session would not take the desk: no steps for an ordinary file, Priya needed on every file, and nothing proven about where the code lives or whether the off switch works. Both cold reviews called the design sound but unproven. GPT-6 split handing Sam responsibility from letting the system run; Claude said the conditions can only be met while I'm still here, the day before I leave | [Handover pack](06-handover/handover.md) · [Notes](06-handover/NOTES.md) · [Sam's test](06-handover/ai-replies/3-sam-test.md) · [Cold review](06-handover/ai-replies/5-cold-review.md) · [Comparison](PROMPTS.md#5-review-the-handover-pack-cold) |

## The case

Marlow's commercial onboarding desk takes a median 11 days to get a credit file to committee, and compliance sends each file back 2.3 times on average. The sponsor, Dana Ruiz, funds a pilot if, on 15 consecutive files, the median falls to 5 days or under and four recurring return reasons fall to zero on the checks the pilot is allowed to perform. Sam Okonkwo owns the result after handover, if it fits on four pages and two analysts can run a file without the relationship manager who built the prototype. The engagement ends on 18 December 2026.

The case files are in [`marlow/`](marlow/README.md) and the people I interview are in [`personas/`](personas/). The systems and the policy extracts are the record; Priya's notes and her account of her week are not. Today in the case is Friday 16 October 2026.

## Repo structure

```
forward-deployed-engineering/
├── README.md                ← this dashboard
├── PROMPTS.md               ← every prompt, and how the replies compared
├── CLAUDE.md                ← the course's rules for Claude Code, and mine
├── marlow/                  ← the case (course material, unedited)
├── personas/                ← the people I interview (course material)
├── 01-fit/
│   ├── fit-test.md          ← M1: two clients on the fit test     ★ Deliverable 1
│   ├── pitch.md             ← M1: day-one pitch to Dana
│   ├── NOTES.md             ← M1 notes and takeaways
│   └── ai-replies/          ← interview and review replies, word for word
├── 02-workflow/
│   ├── decomposition.md     ← M2: process map, marks, success agreement ★ Deliverable 2
│   ├── marlow-process-diagram.png ← the process map as an image, in the presentation
│   ├── NOTES.md             ← M2 notes and takeaways
│   └── ai-replies/          ← interviews, lab replies and reviews, word for word
├── 03-access/
│   ├── access-boundary.md   ← M3: the boundary and the architecture ★ Deliverable 3
│   ├── marlow-system-proposed.png ← the proposed architecture as an image
│   ├── marlow-system-refined.png ← the refined architecture as an image
│   ├── marlow-system-final.png ← the design after Modules 4 to 6, in the presentation
│   ├── NOTES.md             ← M3 notes and takeaways
│   └── ai-replies/          ← lab replies and reviews, word for word
├── 04-build/
│   ├── proof-of-concept.md  ← M4: the blocker check on three cases ★ Deliverable 4
│   ├── marlow-agent-output.png ← the Harbor draft as an image, in the presentation
│   ├── NOTES.md             ← M4 notes and takeaways
│   ├── cases/               ← the three cases: Harbor, Kestrel Tools, Copperline
│   ├── access.md            ← what svc-onboarding-draft may read, and who granted it
│   ├── harness/             ← the run, step by step, and the blocker rules
│   ├── prompts/             ← my memo prompt, and the course's request reader
│   ├── evals/               ← my expected answers and the eval grid
│   ├── fallback/            ← the course's spare memo prompt, not used
│   ├── trace.jsonl          ← every read, tool call and refusal
│   └── ai-replies/          ← lab replies and the cold review, word for word
├── 05-rollout/
│   ├── rollout-ladder.md    ← M5: the rollout plan and pre-flight check ★ Deliverable 5
│   ├── incident-note.md     ← M5: the go-live incident note
│   ├── NOTES.md             ← M5 notes and takeaways
│   └── ai-replies/          ← the lab reply, the go-live record, the debrief and the cold review, word for word
├── 06-handover/
│   ├── handover.md          ← M6: the pack Sam runs               ★ Deliverable 6
│   ├── practical.md         ← M6: the practical
│   ├── NOTES.md             ← M6 notes and takeaways
│   └── ai-replies/          ← the lab replies, Sam's test and the cold review, word for word
├── tools/                   ← the Marlow adapter, from Module 4
├── evals/                   ← the first lab's Harbor check, replaced by 04-build/evals/
├── Memo/                    ← the staging drafts, one folder per client id
└── final-presentation.html  ← M6: the engagement in one page
```

## Working in this repo

- **Saving a lab:** click **Copy my work** in the Lab Guide, paste it into Claude Code and press Enter. Claude Code saves the files exactly as pasted, commits and pushes. Each numbered folder's `LAB.md` holds the rules Claude Code follows in that lab.
- **Module 4:** needs Python 3, Git, a terminal and Claude Code, which the harness calls for its two model steps. Run one case with `python3 04-build/harness/run.py harbor` and every case with `python3 04-build/evals/run_evals.py`. Every tool call goes through `tools/marlow_adapter.py` (read `tools/PERMISSIONS.md` first).
- **Course repo name:** the course calls this repo `marlow-dossier`; this copy keeps my portfolio's naming.
