# Marlow: Forward Deployed Engineering, by Martin Cook

> One engagement as a forward deployed engineer at **Kestrel**, a fictional company that builds AI agents for regulated industries, with **Marlow**, a fictional regional bank: from a day-one pitch to a system the bank's own team runs without me. Each chapter draws on one module of Product School's Forward Deployed Engineering certification and adds one piece of the engagement. Marlow's figures belong to the scenario.

**How to read this repo:** each module folder holds its deliverable and a `NOTES.md` with the module's ideas and my takeaways. [PROMPTS.md](PROMPTS.md) keeps every prompt: lab prompts run in Claude Code against the case files, and each deliverable is then reviewed cold in GPT-6 and Claude. Each module's `ai-replies/` folder holds the replies and the persona interviews as evidence. [CLAUDE.md](CLAUDE.md) holds the course's rules for Claude Code and the working rules I added.

---

## Deliverables at a glance

| # | Deliverable | Module | Status | File |
|---|---|---|---|---|
| 1 | **Fit test and day-one pitch** (two clients scored, Marlow's first plan) | M1 | ✅ | [`01-fit/fit-test.md`](01-fit/fit-test.md) · [`01-fit/pitch.md`](01-fit/pitch.md) |
| 2 | **Workflow decomposition** (process map, marks, success agreement) | M2 | ✅ | [`02-workflow/decomposition.md`](02-workflow/decomposition.md) |
| 3 | **Access boundary** (systems, access and approvals, data still to get) | M3 | ✅ | [`03-access/access-boundary.md`](03-access/access-boundary.md) |
| 4 | **Proof of concept** (one step run on Marlow's files, the draft, the trace) | M4 | ⏳ | [`04-build/proof-of-concept.md`](04-build/proof-of-concept.md) |
| 5 | **Rollout ladder** (starting stage, what moves it on, the plan for a wrong draft) | M5 | ⏳ | [`05-rollout/rollout-ladder.md`](05-rollout/rollout-ladder.md) |
| 6 | **Handover pack and final presentation** | M6 | ⏳ | [`06-handover/handover.md`](06-handover/handover.md) · `final-presentation.html` |

## The engagement in one sentence

Catch Marlow's four recurring compliance returns before a credit file reaches compliance, so the desk's median falls from 11 days to 5, with a named person signing every decision and Sam's team running it after 18 December.

## How the plan changed

Each module tests the plan before it. The day-one pitch stays as written, so this table records what changed and why. Module 1 set the baseline: proceed with Marlow, decline Halden Health, and start with a check for the four return reasons ([fit test](01-fit/fit-test.md) · [pitch](01-fit/pitch.md) · [notes](01-fit/NOTES.md)).

| Module | What changed | Why | Evidence |
|---|---|---|---|
| 1 | The system never calls a file clean or closes its own gap list: it reports "no blockers found on the checks it may run", Elena signs that Screen and the related party are clear, and Priya signs the gap list closed. A timing breakdown of the 11 days becomes the first data request. The back-test counts misses and false alarms for each check, not just catches | Both models, as a sceptical head of commercial banking, said no. Claude showed the pitch never links fixing returns to 5 days (under six days of rework, the checks alone can't reach the bar) and named two places in the sketch where the system decides; GPT-6 asked for misses and false alarms per check | [Cold review](01-fit/ai-replies/3-cold-review.md) · [Comparison](PROMPTS.md#3-review-the-pitch-cold) |
| 2 | The first build is the blocker check, in code alone: every open blocker, where it sits and who clears it, written to the staging draft. Priya records the two facts no pilot tool can read: the payee's ownership and the subsidiary's share. The back-test becomes Elena's golden set: past files she labels, at least three per return reason, failing on any missed blocker. Sam's team adds per-file timings | Harbor carries all four return reasons at once, and only the request email names who the money pays; no pilot tool reads email or a document's text (`marlow/tools.md`). Both reviews found the related-party check blind, and Claude found no set-level pass rule | [Decomposition](02-workflow/decomposition.md) · [Cold review](02-workflow/ai-replies/5-cold-review.md) · [Comparison](PROMPTS.md#5-review-the-decomposition-cold) |
| 3 | The pilot's list of checks is now the five tools plus the facts Priya records, and the boundary names who stops it: Sam, by disabling svc-onboarding-draft, from the first file rather than from handover. Marlow grants the account write access to the draft folder only, proven by one refused write to the minute folder, and the log shows who started each run. Lina's 30% ownership of the payee comes from her call, not the request email, so Priya asks Harbor to confirm it in writing; Module 2's agreement now names the right source. Priya moves the misfiled waiver (step 5b) | Drawing the architecture showed the ownership sits in no system or document, and the rubric check caught the wrong source in my own Module 2 agreement. The letter counts returns only "on the checks the pilot is allowed to perform", so the tool list is that list. Both cold reviews said no while the engineer held the switch and the log was described, not shown | [Access boundary](03-access/access-boundary.md) · [Cold review](03-access/ai-replies/5-cold-review.md) · [Comparison](PROMPTS.md#5-review-the-access-boundary-cold) |

## The case

Marlow's commercial onboarding desk takes a median 11 days to get a credit file to committee, and compliance sends each file back 2.3 times on average. The sponsor, Dana Ruiz, funds a pilot if, on 15 consecutive files, the median falls to 5 days or under and four recurring return reasons fall to zero. Sam Okonkwo owns the result after handover, if it fits on four pages and two analysts can run a file without the person who built it. The engagement ends on 18 December 2026.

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
│   ├── NOTES.md             ← M2 notes and takeaways
│   └── ai-replies/          ← interviews, lab replies and reviews, word for word
├── 03-access/
│   ├── access-boundary.md   ← M3: the boundary and the architecture ★ Deliverable 3
│   ├── NOTES.md             ← M3 notes and takeaways
│   └── ai-replies/          ← lab replies and reviews, word for word
├── 04-build/
│   └── proof-of-concept.md  ← M4: one step run on Marlow's files  ★ Deliverable 4
├── 05-rollout/
│   └── rollout-ladder.md    ← M5: staged rollout                  ★ Deliverable 5
├── 06-handover/
│   └── handover.md          ← M6: the pack Sam runs               ★ Deliverable 6
├── tools/                   ← the Marlow adapter, from Module 4
├── evals/                   ← the Harbor check, from Module 4
└── final-presentation.html  ← M6: the engagement in one page
```

## Working in this repo

- **Saving a lab:** click **Copy my work** in the Lab Guide, paste it into Claude Code and press Enter. Claude Code saves the files exactly as pasted, commits and pushes. Each numbered folder's `LAB.md` holds the rules Claude Code follows in that lab.
- **Module 4:** needs Python 3, Git and a terminal. The tools run with `python3 tools/marlow_adapter.py` (read `tools/PERMISSIONS.md` first) and the check with `python3 evals/harbor_check.py`.
- **Course repo name:** the course calls this repo `marlow-dossier`; this copy keeps my portfolio's naming.
