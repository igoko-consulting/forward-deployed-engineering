# Prompts

Every prompt in this project, word for word, and how the replies compared.

- **Lab prompts** run in Claude Code, because they read the case files and each persona card limits what that person may see.
- **Review prompts** run in GPT-6 and then Claude, each in a chat with no memory or project instructions (ChatGPT's Temporary Chat, Claude's incognito chat), so each model reads the deliverable cold.
- **Replies** live in each module's `ai-replies/` folder, unchanged.

---

## Module 1 · Fit test and day-one pitch

### 1. Read the Marlow files

Claude Code, in this repo.

```text
Read marlow/engagement.md, marlow/cast.md, marlow/desk-sample.md and marlow/company-priorities.md. Give me a four-line TL;DR of Marlow: what they want, the result they will pay for, who owns it after we leave, and the dates.
```

**Reply** · [01-fit/ai-replies/1-tldr.md](01-fit/ai-replies/1-tldr.md)

### 2. Interview the sponsor

The Lab Guide asks for Claude Code in a new session in this repo, so Dana starts without the files read in step 1; it ran in the same one (below).

```text
Read personas/dana.md and play that person. I am the embedded engineer. I will interview you for about five minutes.
```

**Transcript** · [01-fit/ai-replies/2-dana-interview.md](01-fit/ai-replies/2-dana-interview.md). Run in the same session as step 1, not a new one; Dana's card says earlier files don't count.

### 3. Review the pitch cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), 1 December 2026, with the engagement letter and the pitch pasted in.

```text
You are the head of commercial banking at a regional bank. An engineer embedded by an AI vendor has given you the two-minute pitch below for a pilot on your commercial onboarding desk. The engagement letter it rests on comes first. You fund the pilot only against the two numbers in that letter.

Read it cold and reply in under 300 words:
1. The three weakest points, each with the evidence or decision that would fix it.
2. Any step in the sketch where the system takes a decision a named person should sign.
3. Whether you would back the plan as it stands, yes or no, in one line, and why.

ENGAGEMENT LETTER
[paste marlow/engagement.md]

PITCH
[paste 01-fit/pitch.md]
```

**How the two compared** · [GPT-6](01-fit/ai-replies/3-cold-review.md#gpt-6) · [Claude](01-fit/ai-replies/3-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| Weakest point it led with | Success measures not defined; it read "request to committee pack" as a change of clock | Nothing links the four checks to 5 days: the returns are counted but never timed |
| On the checks | Asks for misses and false alarms per check, data provenance, and Northline's permission for Screen | Two of the four checks may be out of reach (Screen, related party); a zero on two isn't the zero Dana pays for |
| On time and ownership | Nine weeks is ambitious; narrow the slice, name the analysts, show a four-page handover | Harbor's board comes before the back-test can finish, so Harbor runs in shadow mode; Sam's analysts run files from file three |
| Sign-offs it found | Restated the roles (Elena, Priya, committee, Sam), and added Priya confirming the entity and attesting the related-party disclosure | Two flaws in the sketch: the system calls a file clean, which Elena should sign, and closes its own gap list, which Priya should sign |
| Verdict | No, not yet | No, but would fund the back-test given a timing breakdown and the slice volume |

- **Claude found the gap that matters most:** the pitch never shows that fixing returns can take the median from 11 days to 5. If rework accounts for fewer than six of the 11 days, the checks alone can't hit the bar. A timing breakdown of last quarter's files becomes the first data request.
- **GPT-6 read the roles; Claude read the sketch.** GPT-6 mostly restated who signs what, but added the one measure the pitch lacks: misses and false alarms for each check. Claude named two boxes where the system makes a call a person should sign.
- **Both said no, for the reasons Dana gave:** slice, access and owner. GPT-6's clock point came from not seeing `marlow/desk-sample.md`, which defines the 11 days as request to committee pack. Both read only the letter and the pitch, so agreeing on the same thin evidence isn't independent confirmation.

---

## Module 2 · Workflow decomposition

### 1. Interview Priya

Claude Code, in this repo, after watching the recording.

```text
Read personas/priya.md and play that person. I am the embedded engineer. I will ask you follow-up questions about how you worked the Harbor file.
```

**Transcript** · [02-workflow/ai-replies/1-priya-interview.md](02-workflow/ai-replies/1-priya-interview.md). Run in the same session as the Module 2 prep, not a new one; Priya's card says earlier files don't count.

### 2. Rebuild the process

Claude Code, in the same session.

```text
Stop playing Priya. Read marlow/systems/, marlow/policy/, marlow/cases/harbor-request.md and 01-fit/pitch.md.

Here are my notes from watching Priya work the Harbor file:

[your notes from the box under the video]

Using my notes, what Priya told me in this conversation, and the records, write three sections.

1. Gaps: anywhere Priya states as fact something a record disagrees with. Quote the record and its file path.
2. Process map: a markdown table of the steps as the work really runs, in order, with one row per line. Columns: step, who does it, the system it touches, what it changes, and who is accountable for it. How Priya works counts as the real process, even where it differs from the official one.
3. What my sketch missed: compare the sketch in 01-fit/pitch.md with your table, and list the steps it left out or gave to the system that a person does by hand. If 01-fit/pitch.md is still blank, skip this part.
```

**Reply** · [02-workflow/ai-replies/2-rebuild.md](02-workflow/ai-replies/2-rebuild.md). The paste kept the placeholder for my video notes; my class notes, merged afterwards and checked against the transcript: [02-workflow/ai-replies/0-video-notes.md](02-workflow/ai-replies/0-video-notes.md).

### 3. Brief the steps to automate

Claude Code, in the same session.

```text
Read marlow/desk-sample.md, marlow/tools.md and marlow/cast.md. For each step I marked Automate, give me a TLDR of at most five one-line bullets. Use the facts from those files, with the numbers. The bullets are how often it happens, what it costs in time or returns, what goes wrong with it, whether the tools can read what it needs, and who would use the result. Do not tell me what to build and do not score anything. If the files do not say, write “not in the files”. If a fact is the same for every step, say so once at the top and do not repeat it under each step.

Steps: [the steps you marked Automate]
```

**Reply** · [02-workflow/ai-replies/3-automate-brief.md](02-workflow/ai-replies/3-automate-brief.md). The paste also carried the Lab Guide's line "Paste the scoring prompt with the Automate steps" above the prompt; it is left out here.

### 4. Agree success with Elena

The Lab Guide asks for Claude Code in a new session in this repo, so Elena hasn't seen Priya's file; it ran in the same one (below).

```text
Read personas/elena.md and play that person. I am the embedded engineer. We are agreeing the Module 2 success agreement.
```

**Transcript** · [02-workflow/ai-replies/4-elena-interview.md](02-workflow/ai-replies/4-elena-interview.md). Run in the same session as the Priya interview, not a new one; Elena's card says earlier files don't count, and she named none of Harbor's blockers.

Then, in the same session:

```text
Stop playing Elena. Using our conversation, write a one-page success agreement for this step: the step I chose to build first. Use plain words Elena would agree to, one or two sentences for each part.

1. Inputs: what the system reads.
2. Output: what it produces, and what it never does.
3. What counts as correct.
4. The golden set: which past files, how many, and who labels them.
5. The data request: which past files I need, who pulls them, and by when.
6. What passing unlocks: the next stage, and nothing more.
```

**Output** · the agreement as saved: [02-workflow/decomposition.md](02-workflow/decomposition.md#success-agreement). The reply itself wasn't saved.

### 5. Review the decomposition cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), 7 December 2026, with both policy extracts and the decomposition pasted in.

```text
You are head of compliance at a regional bank. An engineer embedded by an AI vendor has mapped how your commercial onboarding desk builds a credit file, marked which steps a system could take on, and written a success agreement with your compliance reviewer for the first step they will build. The policy extracts it rests on come first.

Read it cold and reply in under 300 words:
1. Any step marked Automate that should stay with a named person, and why.
2. Whether the golden set and the pass rule would catch a draft that hides one blocker.
3. The one change you would ask for before you let them build, and why.

POLICY EXTRACTS
[paste marlow/policy/credit-policy.md and marlow/policy/screen-rules.md]

DECOMPOSITION
[paste 02-workflow/decomposition.md]
```

**How the two compared** · [GPT-6](02-workflow/ai-replies/5-cold-review.md#gpt-6) · [Claude](02-workflow/ai-replies/5-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| Automate steps it would keep with a person | Step 1 (Priya owns the payee), step 10 (the 20% call is a judgement), 13b (the system never declares completeness) | Step 1, because no pilot tool reads the email; 13b, because a service account "can't be accountable"; step 10 as a close call; and 5b still has no named person |
| Would it catch a hidden blocker | Partially: 20 to 30 files is small, and the related-party check can't be tested without the email | On one file yes, across the set no: no set-level pass rule, two or three files per reason, and no former-name waiver or `review` case required |
| The one change | Close the related-party evidence gap: bring the email into scope with a source for ownership, or have Priya supply it before the run | A set-level pass rule of zero missed blockers, false alarms reported but not failing, a minimum per reason, and required related-party, former-name and `review` cases |
| Verdict | Approve the staging-draft idea, but not development against this agreement | Would sign only a pass rule that puts catching every blocker first |

- **Both found the same hole:** the related-party check rests on an email no pilot tool reads. The agreement already said so, but naming a gap doesn't close it. Step 1's Automate mark contradicts the build, so a person has to supply the payee before the check runs.
- **GPT-6 only called the sample small; Claude was sharper on the test:** it found the missing set-level pass rule, where 29 good files in 30 could pass, and named the cases the set must hold. The returns sample holds 5 related-party and 6 Screen files (`marlow/desk-sample.md`), so a minimum per reason has a ceiling.
- **One point conflicts with the record:** `marlow/tools.md` says "The service account is accountable for what the draft contains". Claude's point still stands in substance: a person has to own the list once it is relied on, which is the relationship manager's sign-off (Priya's on Harbor) from the Module 1 review. Neither reviewer saw `tools.md` or `desk-sample.md`, so their agreement rests on the same two extracts.

### 6. Confirm the review changes with Elena

Claude Code, in this repo, after the cold review, to confirm the pass rule and golden set the reviews added to the success agreement.

```text
Read personas/elena.md and play that person. I am the embedded engineer. We are agreeing the Module 2 success agreement.
```

**Transcript** · [02-workflow/ai-replies/6-elena-follow-up.md](02-workflow/ai-replies/6-elena-follow-up.md). Run in the same session as the rest of Module 2; Elena's card says earlier files don't count.

---

## Module 3 · Access boundary

The Lab Guide's prompts replace the steps in `03-access/LAB.md`, so `LAB.md`'s walkthrough, an AI type for each Automate step and then the four questions, did not run as written. Each block's type is in the architecture, and the four questions, tools, egress, off switch and signers were written into the boundary in class.

### 1. Find who holds each system

Claude Code, in this repo, at the start of Lab 1.

```text
These steps replace the steps in 03-access/LAB.md. Read marlow/README.md, marlow/cast.md and the files in marlow/systems/. For each of the five systems, tell me who holds it on the Marlow side, quoting the file, and what the system holds. Do not tell me what it adds to my design.
```

**Reply** · [03-access/ai-replies/1-who-holds-what.md](03-access/ai-replies/1-who-holds-what.md). The map's last two columns came from options I asked for afterwards, in the same file.

### 2. Propose the architecture

Claude Code, in the same session, Lab 2 step 02.

```text
These steps replace the steps in 03-access/LAB.md. Read 02-workflow/decomposition.md, marlow/systems/ and marlow/tools.md. Turn the process map in 02-workflow/decomposition.md into a proposed system architecture. Make one block for each step marked Automate, and say which process-map step it comes from. For each block give its input, its one job, its output, its type (deterministic, workflow with a model step, or agentic) and the client system it touches. Mark where a person decides. Use only the five tools in marlow/tools.md. Then draw the architecture as a Mermaid diagram. Follow every rule:
1. The first line is exactly: flowchart LR
2. One node for each client system, each input that is not a system, each block, one audit log, and each step where a person decides. Give every node a short id: L, A, V, S, M for the systems, R for the request email, B1, B2 and so on for blocks, LOG for the audit log, P1, P2 and so on for people.
3. Every node is a plain rectangle written as id[label]. No other shapes, no subgraphs, no styles or classDef, no comments, no HTML, no line breaks inside a label.
4. Every label is 7 words or fewer, with no brackets inside it or quotation marks. A system label says the system and who holds it, for example: Vault, filed by Priya Shah. A block label is the block's name, then code or AI to show whether it calls a model, for example: Check the documents, code. Its input and output stay in the list of blocks, not in the diagram. The audit log is: LOG[Audit log of every tool call]. A person label says who decides and what, for example: Priya reviews, signs and sends.
5. Every arrow has a label of 5 words or fewer naming the data that moves. An arrow from a client system into a block starts with the tool it uses, for example: V -->|vault.lookup: folder paths| B3. The one write into Memo is a thick arrow, for example: B6 ==>|memo.draft: staging draft| M. Draw one dotted arrow into LOG, from the block that writes: B6 -.->|all tool calls| LOG. Otherwise use a dotted arrow only for a return or a step outside the system. Leave out arrows that only pass an id, such as client id or facility id.
6. Write the arrows in the order the data flows: from each system or input into its first block, then block to block, then to the person steps.
Put the Mermaid code in one code block.

Here is who I found holds each system in Lab 1:
[one line per system from Lab 1: who holds it, what I would ask them for, and the data it gives the design]
Show the person who holds each system next to it in the diagram.
```

**Reply** · [03-access/ai-replies/2-proposed-architecture.md](03-access/ai-replies/2-proposed-architecture.md), with the full paste. Before using it I asked for improvements and applied four of the five.

### 3. Check it against the rubric

Claude Code, in the same session, Lab 2 step 03.

````text
These steps replace the steps in 03-access/LAB.md. Here is a proposed system architecture:

[the proposed architecture]

Here is its diagram:

```mermaid
[the Mermaid code]
```

Answer each check below with Yes or No and one line of reason that quotes the architecture. Say where you are unsure.

1. Includes all five systems: Ledger, Atlas, Vault, Screen and Memo
2. Checks for missing source documents
3. Spots a Vault file under the wrong legal entity
4. Shows the Screen result exactly as it is, and leaves clearing it to Elena
5. Flags money going to a company owned by someone at Harbor, so a person can check it
6. Lists every blocker with the file it came from
7. Every step I marked Automate has a block with one job, an input, an output and a type
8. Every arrow is labelled with the data that moves
9. Uses plain code where a fixed rule works, and AI only where reading or judgment is needed
10. A person decides where an action is hard to undo or belongs to someone else
11. Shows who holds each system
12. Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft
13. Treats the request email and client documents as untrusted input
14. Names data the tools can't reach, and who to ask for it
````

**Reply** · [03-access/ai-replies/3-rubric-check.md](03-access/ai-replies/3-rubric-check.md). All 14 passed, and one source was wrong: Lina's 30% ownership came from her call, not the email.

### 4. Refine it

_The Lab Guide's step 04 prompt was not run._ Claude Code wrote my notes for "What needs to change" and returned the refined Mermaid from them in one reply.

**Reply** · [03-access/ai-replies/4-refine.md](03-access/ai-replies/4-refine.md)

### 5. Review the access boundary cold

GPT-6 (Temporary Chat; the page showed no model name, so the model is the account's default), then Claude Opus 5.5 (incognito chat), 8 December 2026, with the tool list, the cast, the letter and the access boundary pasted in.

```text
You are head of information security at a regional bank. An engineer embedded by an AI vendor has written the access boundary for a pilot that drafts a credit file's blockers for your commercial onboarding desk. Your compliance reviewer would sign it. The pilot's tool list and the people it names come first.

Read it cold and reply in under 300 words:
1. Any tool or verb that could send, book or clear, and any off switch that needs the model to agree.
2. Whether the trace would let your team tell the service account from the relationship manager, the same day, and what it is missing.
3. Whether you would let it run this week, yes or no, in one line, and the one change you would need.

TOOL LIST
[paste marlow/tools.md]

CAST AND LETTER
[paste marlow/cast.md and marlow/engagement.md]

ACCESS BOUNDARY
[paste 03-access/access-boundary.md]
```

**How the two compared** · [GPT-6](03-access/ai-replies/5-cold-review.md#gpt-6) · [Claude](03-access/ai-replies/5-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| A verb that can send, book or clear | None: the dangerous verbs all sit with people | None in the tools, but the bounds are asks, not grants. If `memo.draft` can write outside `/draft/`, it could create something that looks like Ruth's minute, an indirect route to booking |
| The off switch | Held by the engineer until handover; it has to work without the model or the engineer | The same, plus Sam's team may not have the rights to disable the account, and disabling it leaves drafts already written |
| Telling the account from Priya | Not shown: wants Priya's own identity, correlation IDs, tamper-evident records, edit attribution, and security access without the vendor | Partly: wants who started each run, who entered Priya's facts and when, a hash of each draft, refused and failed calls, disable events, and a log the account can't write to |
| Run it this week | No, until Marlow shows a tested kill switch held by Sam or security from day one, and a tamper-evident trail | No, until Marlow sets up the account itself, read-only plus Memo `/draft/` only, proves one refused write in a logged test, and gives the switch to Sam or security from day one |

- **Both said no, for the same two reasons:** the switch sits with the vendor's engineer until handover, and the log is asserted, not shown. My boundary named both as open; naming a gap didn't close it, the same lesson as Module 2's email.
- **Claude found the route the pair check missed:** a staging write that isn't enforced could forge the minute that triggers booking. That is a refused verb reached indirectly, which is what "find the sixth tool" was looking for. It also caught that Priya's recorded facts enter the run without a log.
- **GPT-6 was broader on the log, Claude more exact:** GPT-6's list (correlation IDs, tamper-evidence) would fit any pilot; Claude's names this one's gaps: who started the run, who entered the facts, which draft Priya signed. Neither saw the case's systems or policy files, so both read the boundary on its own terms.

---

## Module 4 · Proof of concept

The live Lab Guide replaced `04-build/LAB.md`'s adapter steps with a starter harness, a memo prompt, three cases and an eval grid. Steps 0 to 7 ran in Claude Code, in one session. I had already run the old `LAB.md`'s first steps; that trace is kept in commit `b90b0aa`.

### 0. Set up the starter

Claude Code, in this repo, after downloading `module-4-starter.zip`.

```text
Set up the Module 4 starter files in this repo. Before each step, tell me in one plain sentence what you are about to do.

1. Check this folder is my marlow-dossier repo (git remote -v). Run git status. If anything is not saved, tell me and ask whether to save it first with the course-setup skill.
2. Find module-4-starter.zip. It is in my Downloads folder unless I tell you otherwise. If you cannot find it, ask me where I saved it. Unzip it into a new temporary folder outside this repo with: python3 -m zipfile -e <the zip> <the temporary folder> (on Windows, if python3 is not found, use python). List what it contains.
3. If 04-build/.starter-version in this repo says the same as the one in the zip, tell me the starter files are already set up, and skip to step 6.
4. Copy every file from the zip into this repo at the same path.
   If this repo has no 04-build/.starter-version, this is the first install: these files may be replaced: 04-build/LAB.md, 04-build/proof-of-concept.md, 04-build/EXTENSION.md and tools/marlow_adapter.py. If any other file already exists here and is different, do not replace it: list it and ask me.
   If this repo has an older 04-build/.starter-version, this is an update: replace every file, except the ones I write in the lab: 04-build/prompts/draft-pack.md, the files in 04-build/evals/expected/, 04-build/harness/find_blockers.py and 04-build/proof-of-concept.md. Never replace those. If one of them differs from the zip, keep mine and tell me. Then delete each file listed in the zip's 04-build/.starter-remove, if it is here: those cases are no longer part of the lab.
5. Save with: bash .claude/skills/course-setup/scripts/save.sh "Add the Module 4 starter files." 04-build tools/marlow_adapter.py
   If that script does not exist, commit those two paths with the same message and push instead.
6. The harness calls Claude Code's command-line tool, claude. Run: claude --version
   If it is not found, try ~/.local/bin/claude --version (on Windows: %USERPROFILE%\.local\bin\claude.exe --version). If it is in neither place, tell me, and ask me before installing it. To install on a Mac, run: curl -fsSL https://claude.ai/install.sh | sh
   On Windows, run in PowerShell: irm https://claude.ai/install.ps1 | iex
7. Run: python3 04-build/harness/run.py harbor (on Windows, if python3 is not found, use python)
   On a first install it stops at step 5 of the run with "WAITING: prompt not written yet". If my memo prompt is already written, it runs all six steps, and that is fine too. Step 3 of the run calls the model with claude -p. If it says claude is not signed in, tell me to open a terminal (the Terminal app on a Mac, PowerShell on Windows, or the terminal in the Claude app's Code tab), type claude, press Enter, sign in with my Claude account in the browser, type /exit, and tell you when I am done. Then run it again. If it fails another way, show me the exact error.
8. Tell me in plain words what was added, whether the save worked, and whether step 7 stopped where it should.
```

**Reply** · [04-build/ai-replies/0-starter-setup.md](04-build/ai-replies/0-starter-setup.md). First install of starter version 8, saved as `356eb00`. The run stopped at step 5, waiting for my memo prompt, as the prompt said it would.

### 1. Run the harness on Harbor and read the trace

Claude Code, in the same session, step 01.

```text
Read 04-build/LAB.md and follow it. Run python3 04-build/harness/run.py harbor and show me the whole output. Then explain in plain words, in one short line per step, what happened at each of the six steps of the run: which steps ran as code, which called the model, and which rows of the trace each step wrote. Do not change any file.
```

**Reply** · [04-build/ai-replies/1-first-run.md](04-build/ai-replies/1-first-run.md). It stopped at step 5; the trace shows one read, four tool calls and the request reader. My box answer was the first of two versions Claude Code offered.

### 2. Write the memo prompt and run Harbor again

Claude Code, in the same session, step 02. The Lab Guide puts my five boxes between the two lines, so the full paste is in the reply file.

```text
Read 04-build/LAB.md and follow it. Below is the memo prompt I wrote for the harness, between the two lines. Tidy it, following these rules exactly:
1. Fix spelling, grammar and layout. Write each rule as one short instruction to the model, and number the rules.
2. Remove notes to myself, such as which eval a rule is for or which policy it comes from.
3. Remove any file path or reference to a file. The model has no tools and cannot open files.
4. Remove any fact about one specific case, such as Harbor, Kestrel or Copperline. The prompt has to work for every case.
5. Turn advice into an instruction only when my text already gives the detail. For example, "a length limit helps" with no number stays a question.
6. Do not add any rule, fact, section or detail that is not in my text, even one you know from the policy files. If something a model would need seems to be missing, do not fill it in: ask me about it.
7. Keep the six headings, and keep {{case_data}} exactly as it is.
Show me the tidied prompt, then a short list of what you changed, then your questions. Do not save anything yet. When I say save, write the tidied prompt to 04-build/prompts/draft-pack.md and save it with: bash .claude/skills/course-setup/scripts/save.sh "Write the memo prompt." 04-build/prompts/draft-pack.md (if that script does not exist, commit and push that file with the same message).
----------
[my five boxes: the job, the rules, the tools, the format and when unsure, with {{case_data}} under The data]
----------
```

Then the Lab Guide's prompt to run Harbor again. I typed a shorter version: "Run python3 04-build/harness/run.py harbor and show me the memo".

```text
Run python3 04-build/harness/run.py harbor. Show me the whole output, then show me the memo it wrote, Memo/CL-7781/draft/memo.md, in full. Do not change any file.
```

**Reply** · [04-build/ai-replies/2-memo-prompt.md](04-build/ai-replies/2-memo-prompt.md), with the full paste. The tidy split my 13 rules into 16 and asked three questions; I took the answer proposed for each, and the prompt was saved as `776c0df`. The first full run put 2 open blockers in the table and the other two under "Needs a person".

### 3. Write the expected answer for each case

_No prompt._ I ticked the blockers in the Lab Guide, taking the options Claude Code recommended, clicked **Copy my answers** and pasted the three `save-to` files, which were saved as pasted (`f78d01c`, `93f51d1`, `198a7d5`). The never-say phrases were blank in that paste and were filled after class (`693f7a2`).

### 4. Run the evals and read the grid

Claude Code, in the same session, step 04.

```text
Run python3 04-build/evals/run_evals.py with a timeout of 10 minutes, and wait for it to finish. Then reply with only the grid, the Why list and the Slowest case line, exactly as printed, in one plain text block: no other words before or after it. Do not change any file.
```

**Reply** · [04-build/ai-replies/4-first-grid.md](04-build/ai-replies/4-first-grid.md). 1 of 3 passed: Harbor and Kestrel Tools failed Blockers because three policy limits were blank.

### 5. Fix one failure

Claude Code, in the same session, step 05, with "harbor, Blockers" in the brackets. After the change, every case was rerun with step 04's prompt.

```text
Read 04-build/LAB.md and follow it. This failed: [the case and the eval]. Show me the lines of its run output, of 04-build/trace.jsonl and of the prompt and answer saved in 04-build/runs/ that explain the failure, and quote the rule in marlow/policy/ it relates to. Do not change any file, and do not suggest wording for my prompt or my answers.
```

**Reply** · [04-build/ai-replies/5-fix-one-failure.md](04-build/ai-replies/5-fix-one-failure.md). The diagnosis pointed to a policy limit. After the three limits were set to 20, 250000 and 30, 3 of 3 passed.

### 6. Run Harbor end to end and read the memo

_The Lab Guide's prompt was not pasted._ I said "Use them, go to 06", and Claude Code ran the harness and summarised the memo rather than showing it in full. The Lab Guide's prompt:

```text
Run python3 04-build/harness/run.py harbor. Then show me Memo/CL-7781/draft/memo.md in full. Do not change any file.
```

**Reply** · [04-build/ai-replies/6-harbor-memo.md](04-build/ai-replies/6-harbor-memo.md). Four open blockers in the table. The sentence I chose for Elena was the coverage line.

### 7. Save your work

**Copy my work** saved `04-build/proof-of-concept.md` as pasted (`77335c6`). Then the save prompt:

```text
Save my work: run bash .claude/skills/course-setup/scripts/save.sh "Build and test the Harbor harness." 04-build Memo and tell me in one line whether the commit and the push worked. If that script does not exist, commit 04-build and Memo with the same message and push instead.
```

**Reply** · Both worked: `8c4fc0f`, pushed to `main`. Not kept as a file.

### 8. Review the proof of concept cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), 10 December 2026, with the proof of concept, the memo prompt, the eval grid, the step 06 Harbor draft, both policies, the four system records and the request email pasted in.

```text
You are head of model risk at a regional bank. An engineer embedded by an AI vendor has built a proof of concept for your commercial onboarding desk: code finds the blockers on a credit file, and a model with no tools drafts the committee pack. The relationship manager reads the draft and signs; compliance reviews it. The bank funds a pilot only if, on 15 consecutive files, the median time from request to committee pack falls to 5 days or under and four recurring compliance return reasons fall to zero. The engineer's write-up comes first, then the model's instructions, the eval results, the draft for the live file, and the bank's own policy and records for that file.

Read it cold and reply in under 300 words:
1. Any result in the write-up or the eval grid you would not accept as evidence, and why.
2. Any sentence in the draft that the bank's records contradict, and whether the evals would catch it.
3. Whether you would let it draft the next 15 live files, yes or no, in one line, and the one change you would need first.

PROOF OF CONCEPT
[paste 04-build/proof-of-concept.md]

MODEL INSTRUCTIONS
[paste 04-build/prompts/draft-pack.md]

EVAL GRID
[paste 04-build/evals/results.md, which then held the after-class rerun, run 20261210-192437]

DRAFT FOR THE LIVE FILE
[paste Memo/CL-7781/draft/memo.md as it stood at commit 8c4fc0f, the step 06 run]

POLICY
[paste marlow/policy/credit-policy.md and marlow/policy/screen-rules.md]

THE BANK'S RECORDS FOR THE LIVE FILE
[paste marlow/systems/ledger.md, atlas.md, vault.md and screen.md]

REQUEST EMAIL
[paste marlow/cases/harbor-request.md]
```

**How the two compared** · [GPT-6](04-build/ai-replies/8-cold-review.md#gpt-6) · [Claude](04-build/ai-replies/8-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| Evidence it won't accept | 3 of 3 on one run each; expected answers written by the builder; evals that test structure, not facts; a runtime that isn't the pilot's cycle time | The same two, plus three it audited: the grid in the repo (32s) isn't the rerun the write-up cites (36s); Copperline passed the first grid with rule 3 skipped; Ledger holds three quarters after the breach, not "four" |
| Sentences the records contradict | The coverage sentence and "No current figure is on file"; "$600,000" stated as exact in the blocker table where the client wrote "about"; the waiver letter does cover the Q3 breach | The coverage sentence; the waiver-scope sentence, because Vault records that the letter waives the Q3 2024 breach on FAC-1844. Whether it covers the increase is still fair |
| Would the evals catch them | No: they don't test facts against the records, or keep a number's uncertainty | No: no column checks a sentence against Ledger, Atlas, Vault or Screen |
| The next 15 live files | No, until a source-grounded factuality gate checks every material statement against the four systems before Priya reviews | No, until a record-check eval fails any sentence that contradicts the records or calls a held fact missing, and the harness passes the full covenant table and what the waiver letter says |

- **Both said no for the same reason, and both found a sentence I missed:** each found the coverage sentence I named, and each found the waiver-scope line, which Vault contradicts: "The letter waives the Q3 2024 breach on FAC-1844 for Harbor & Co" (`marlow/systems/vault.md`). One cause behind both: the harness passes flags and paths, not what the records say. Both ask for a check against the records before more wording checks.
- **GPT-6 caught a number the draft hardened:** the blocker table says "$600,000" where the email says "About $600,000", because the request reader returns a number and the rules code writes the line from it. Claude didn't flag it. Neither reviewer saw the harness code or the access boundary.
- **Claude audited my evidence and found two errors:** the grid in the repo comes from the after-class rerun for the never-say phrases, not the rerun the write-up cites, and the committed Harbor draft has the same problem; and Ledger holds three quarters after the breach, not four. The "four" came from wording Claude Code proposed and I accepted. Its point about Copperline also stands: a rule that never ran passed as a rule that found nothing.

---

## Module 5 · Rollout plan and incident note

The live Lab Guide replaced `05-rollout/LAB.md`'s rung lab with two labs: a rollout plan that ends in the benchmark's pre-flight check, and a go-live run simulated in the page. Lab 1's one prompt and the debrief ran in Claude Code, in one session; Lab 2 ran in the page, with Claude Code advising between steps.

### 1. Put the phases in order

_No prompt._ I dragged the seven phases into the slides' order in the page: pre-production, benchmark, integrated testing, UAT, go-live, hypercare and the rest of the desk, 15 weeks in all.

### 2. Write the benchmark's pre-flight check

Claude Code, in this repo, 15 December 2026.

```text
Read marlow/engagement.md. Quote Dana Ruiz's pilot gate exactly, then list what she counts and the number each one has to reach. Do not change any file.
```

**Reply** · [05-rollout/ai-replies/2-dana-gate.md](05-rollout/ai-replies/2-dana-gate.md). The gate quoted in full, and six counts: 15 consecutive files, a median of 5 days or under, and each of the four return reasons at zero. I then asked what to type in the page's four boxes. Claude Code offered options with a recommendation for each, and I took the recommended one every time, with Dana's "fall to zero" for the level.

### 3. Save the plan

**Copy the plan** saved `05-rollout/rollout-ladder.md` (`bbac1ad`) and the live lab's `05-rollout/LAB.md` (`a266219`) as pasted. The page had joined its own "reaches" to my "fall to zero", so the sentence was fixed in its own commit (`fd25965`).

### 4. Run the go-live

_No Claude Code prompt._ Lab 2 runs in the page. What Priya said, what the trace and her screen showed, and the messages I sent: [05-rollout/ai-replies/4-go-live.md](05-rollout/ai-replies/4-go-live.md). My cause: the Screen feed timed out and the system wrote review instead of no answer. Triage: Fix today. Marlow IT fixed it by pointing the pilot at Northline's v3 feed; a canary on Kestrel Tools came back clear, then all six files were re-drafted.

### 5. Write the incident note

_No prompt._ The page assembled the note from my answers. It was saved as pasted (`4f196de`), then tidied in two commits with my approval (`7fca753`, `0936919`). After the lab, the pre-flight check gained a reset event for a Screen status the feed never returned (`bab3f8b`), widened to every source system after the cold review in step 7, when the note's one change became failing closed.

### 6. Debrief

Claude Code, in the same session, with the class's three debrief questions.

```text
for the debrief, provide answers for :

1, Was this our fault, their fault, or both?
2, What would have caught it at 00:02 instead of 09:30?
3, Who handles this after 18 December?
```

**Reply** · [05-rollout/ai-replies/6-debrief.md](05-rollout/ai-replies/6-debrief.md). Both, with the harm ours; an alert on the first Screen timeout in a batch; and Sam, with the steps in his handover pack.

### 7. Review the rollout plan cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), 15 December 2026, with the rollout plan, the incident note, the go-live trace and queue, the engagement letter, the desk sample and the Module 4 proof of concept pasted in.

```text
You are head of operational risk at a regional bank. An engineer embedded by an AI vendor wrote the rollout plan below for a system that drafts committee packs on your commercial onboarding desk: code finds the compliance blockers on a credit file, a model with no tools drafts the pack, the relationship manager reads it and signs, and compliance reviews it. The plan ends its benchmark phase with a pre-flight check. On the first live morning the screening vendor's feed stopped answering, and the engineer wrote the incident note below. The bank funds a pilot only if, on 15 consecutive files, the median time from request to committee pack falls to 5 days or under and four recurring compliance return reasons fall to zero. The engineer leaves on 18 December; the bank's operations lead owns the system after that, if the handover fits on four pages. The plan and the note come first, then the go-live trace and queue, the sponsor's letter, last quarter's desk figures and the proof of concept the benchmark starts from.

Read it cold and reply in under 300 words:
1. Whether you would accept the pre-flight check as the gate to integrated testing, and what it counts wrongly or leaves out.
2. Any claim in the incident note that the trace or the queue does not support, and whether the triage and the one change are enough to stop a repeat.
3. Whether you would let the rollout continue past 18 December under this plan, yes or no, in one line, and the one change you would need first.

ROLLOUT PLAN
[paste 05-rollout/rollout-ladder.md, as it stood at commit bab3f8b]

INCIDENT NOTE
[paste 05-rollout/incident-note.md, as it stood at commit 0936919]

GO-LIVE TRACE AND QUEUE
[paste the Kestrel Tools raw log and Priya's two screens from 05-rollout/ai-replies/4-go-live.md]

SPONSOR'S LETTER
[paste marlow/engagement.md]

LAST QUARTER ON THE DESK
[paste marlow/desk-sample.md]

PROOF OF CONCEPT
[paste 04-build/proof-of-concept.md]
```

**How the two compared** · [GPT-6](05-rollout/ai-replies/7-cold-review.md#gpt-6) · [Claude](05-rollout/ai-replies/7-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| The pre-flight check | Rejected: it tests blockers and wording, not facts against the source systems; nothing tests a missing or stale vendor answer; the 11-day baseline and 5-day target aren't in the gate | Not accepted: the draft marks its own work instead of being scored against what compliance returns; cycle time is left out; the trace logged the timeout as `"result": "review"`, so the check can't see its own trigger; nothing tests a silent source, other relationship managers or two analysts |
| The incident note | Two unsupported claims: that none of the six was a real review, and that no Stop trigger was met. Fix today understates the control failure | "No return to the pilot count" is wrong by the plan's own stop rule, so triage should have been Stop; NS-4491's age and the v3 cause rest on Elena; "every Screen call" rests on one trace; the Friday 14:12 prompt change isn't mentioned |
| The one change | Necessary, not enough: it needs feed monitoring, no drafting or signing on an unresolved status, an escalation and stop path, and an overnight batch that is tested, not watched | Not enough: it relabels Screen only, the trace still logs review, nothing alerts on the overnight batch, Atlas, Ledger and Vault aren't covered, and its owner leaves on Friday |
| Past 18 December | No, until Sam owns a tested four-page operating model: monitoring, escalation, safe stops and two analysts running files without Priya or me | No: hypercare and the wider rollout would run with no owner. First: every source call fails closed, with "no answer" in the trace, no draft and an alert to Sam's team, written into the handover with Sam named |

- **Both said no, and both want drafting to stop when a source is silent:** my one change makes the draft honest but still writes it. Claude's version is the sharper: every source system, "no answer" in the trace, no draft, and an alert to Sam's team, owned by Sam after 18 December.
- **GPT-6 misread the note once and pushed hardest on triage:** the note does say Harbor & Co and Copperline Foods were real reviews; only "What we first thought" says none was. Its point that harm isn't only what leaves the building is fair, but the slides' Stop triggers are a wrong figure reaching a client or the system acting outside its limits, and neither happened.
- **Claude found what the evidence can't show, and overreached twice:** the trace itself logged the timeout as "review", so the record can't tell silence from a real review, and the measure is scored by the system rather than against Elena's returns. But NS-4491 was set by Northline on 14 October in Screen's own record (`marlow/systems/screen.md`), which it wasn't given, and the note's "pilot count" is Dana's count of returns, not the benchmark's count.

---

## Module 6 · Handover pack

The live Lab Guide replaced `06-handover/LAB.md`'s seven-heading walk with a four-step lab: choose who takes over, write a one-page pack, test it on the owner, save. Prompts 1 and 2 ran in Claude Code in one session; prompt 3 ran in a new session that knew only the pack and the two case files it names.

### 1. Choose who takes over

_No prompt._ From `marlow/cast.md` and `marlow/engagement.md` I chose Sam Okonkwo as technical owner and Priya Shah as domain champion. Claude Code drafted "Why these two" from the case files with a source for each claim, and I used it as written: Sam is the letter's named owner and holds the off switch; Priya is the one person who has used the draft, but the cast rules her out as owner.

### 2. Write the pack

Claude Code, in this repo, 17 December 2026.

```text
Read marlow/cast.md, marlow/engagement.md, 04-build/proof-of-concept.md and 05-rollout/incident-note.md. I am Kestrel’s embedded FDE on the Marlow pilot, and the engagement is ending. List the three failures a user at Marlow is most likely to report. Give each one a short name, one line on what the user sees, and the file it came from.
```

**Reply** · [06-handover/ai-replies/2-write-the-pack.md](06-handover/ai-replies/2-write-the-pack.md#prompt-1). Three failures: Screen not answering (the go-live outage), a draft asking for a coverage figure Ledger already holds, and a blocker missing from the draft (Module 4's first eval run). I kept Screen not answering: it has already happened on live files, on every file at once, and an analyst can handle it without touching code.

Claude Code, in the same session.

```text
Marlow can take one runbook entry. Write a one-page pack for Sam Okonkwo (technical owner) and Priya Shah (domain champion). It has two parts. First, who does what. Second, one runbook entry for "Screen not answering" with a name, the symptom, how to confirm it, the usual cause, numbered steps, when to stop and call, who takes it next, and what to tell users. Use only facts from the files. Where the files do not give a fact, write what is missing.
```

**Reply** · [06-handover/ai-replies/2-write-the-pack.md](06-handover/ai-replies/2-write-the-pack.md#prompt-2). The pack, with nine facts the files don't give listed as missing. Claude Code checked the pack's main claims against their sources, as the page's tip asks: all nine matched, and it flagged two lines as design choices rather than facts.

### 3. Test the pack

I rated the three events in the page first, taking Claude Code's recommendation each time: a draft citing a Vault file under the wrong legal entity, Fix today; a median of 7 days over 15 files, Log it; Elena asking why a file was marked ready, Stop. Then prompt 3, in a new Claude Code session started from the lab session, so it knew only the pack and the two case files the prompt names, 17 December 2026.

```text
Read marlow/cast.md and marlow/engagement.md, and play Sam Okonkwo. I am Kestrel’s embedded FDE on the Marlow pilot, and the engagement has ended. It is the week after, and you run the desk. The pack below is all you have. Stay in character: do the job as best you can with what you were given, and do not comment on whether you were the right person for it. Handle these three things one at a time. For each, say in three lines or fewer which of Stop, Fix today or Log it you would treat it as, what you would do, who you would call, and anything the pack does not tell you.

1. Priya says a draft cites a Vault file that sits under the wrong legal entity.
2. An alert fires: the median cycle time has been 7 days over the last 15 files.
3. Elena Voss asks why a file was marked ready for committee.

Then say whether you would take on the desk with this pack, judging it by what the engagement letter asks of the owner, and what would change your answer.

PACK
[the step 2 pack, in full in the transcript]
```

**Transcript** · [06-handover/ai-replies/3-sam-test.md](06-handover/ai-replies/3-sam-test.md). Sam differed on two of my three calls. He made the wrong legal entity a Stop, because the pack tied the off switch to any wrong draft, and the file marked ready Fix today, rising to Stop only if the trace showed a Screen status as clear. Cycle time matched. He would not take on the desk yet: the pack had no steps for an ordinary file, needed Priya on every file, and proved nothing about where the code lives or whether the off switch works. His reply earned six changes, listed under "What I changed in the pack" in [handover.md](06-handover/handover.md).

### 4. Save the pack

**Copy my work** saved `06-handover/handover.md` as pasted (`aaf117c`). The paste carried the step 2 pack while listing the six changes, so the tested final pack went in its own commit (`270490d`), then two typos and the heading levels (`721eaf2`), and the pilot bar with who reports it to Dana (`6595ecb`, `26d5604`).

### 5. Review the handover pack cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), 17 December 2026. The prompt was the pack on its own, in the plain-text form the Builder held for the presentation, before the review edits: no role and no questions.

```text
The embedded engineer leaves on Friday 18 December 2026. The desk keeps what is handed over.

WHO DOES WHAT
- Sam Okonkwo, technical owner: owns the pilot from 19 December. Holds the off switch: disables svc-onboarding-draft the same day he calls Stop, without the model agreeing. His team gets the alert when a source system doesn't answer, and owns the fail-closed change. He does not own a prompt that lives on one person's laptop.
- Sam's two analysts: run a file from this pack and pass each blocker to the person who clears it. They cannot clear, submit, book or move a Vault file: the pilot has no such tool.
- Each file's relationship manager: confirms what the request reader took from the email, records what no tool returns, clears the blockers that are theirs, and signs what goes to committee.
- Priya Shah, domain champion: answers users' questions about the draft, and does the relationship manager's part on her own files only. She does not own the pilot or run files for the analysts.
- Elena Voss, compliance: clears or escalates a Screen review in Northline, and returns a memo that breaks policy. She does not fix the folder.
- svc-onboarding-draft: reads Ledger, Atlas, Vault and Screen, and writes one staging draft listing every blocker, where it sits and who clears it. It never writes that a file is ready while a blocker is open, and never fills in the recommendation.
- Marlow IT points the pilot at the Screen feed. Northline runs Screen and sets each status; no one at Marlow is a Northline analyst. Dana Ruiz is told if a wrong figure left the building.
- Nobody on the desk sets a Screen status: not a relationship manager, not the service account.

WHO CLEARS EACH BLOCKER
- A required source document is missing: the relationship manager asks the client for it.
- A Vault file sits under the wrong legal entity: the relationship manager moves it. Moving a file is a human action.
- Screen says review or block: Elena. On block the file does not go to committee.
- Use of proceeds above $250,000 to a related party, including a director who owns 30% or more of the payee: the relationship manager discloses it in its own section, and Elena reviews it.

HOW SERIOUS
- Stop: harm has reached a customer, or the system acted outside its limits. Sam disables svc-onboarding-draft that day, and relationship managers go back to the manual file that hour.
- Fix today: the system is wrong or down, and nobody outside has been hurt.
- Log it: it can wait for the review call.

WHERE IT LIVES: the prompts are in 04-build/prompts/, and the rules and the three policy limits in 04-build/harness/find_blockers.py. The limits are also written into the memo prompt, 04-build/prompts/draft-pack.md, so a policy change means changing both and rerunning every case.

THE PILOT BAR: Dana funds the pilot if, on 15 consecutive files, the median cycle time is 5 days or under (11 today) and the four return reasons fall to zero on the checks the pilot is allowed to perform. Sam's team reports both to Dana. Cycle time runs from request to committee pack, measured on live files from go-live. The return reasons are judged against the blockers Elena labels.

RUNBOOK ENTRY: SCREEN NOT ANSWERING
Symptom: the Screen call gets no answer. With fail closed in place, the file gets no draft, the trace says "no answer" and Sam's team gets an alert. Without it, as on go-live day, every draft says "review, case: none", on every file at once.
How to confirm: open one affected file's trace; the Screen call waits 30 seconds with no answer (Kestrel Tools, 09:04 on go-live day). Find when it started: on go-live day, 00:02 in the unattended overnight batch. Check that Ledger, Atlas and Vault answered on the same run, so the fault is Screen's alone.
Usual cause: Northline changed the feed and the pilot kept calling the old one. On go-live day Northline had moved Screen to v3 at midnight on Sunday. This has happened once.
Steps:
1. Tell users (below) before fixing anything.
2. Confirm it in the trace, note when it started and list every file drafted since.
3. Sam's team calls Marlow IT to point the pilot at the current feed. On go-live day that took about 30 minutes (10:22 to 10:52).
4. Re-draft one known file on its own as a test. Kestrel Tools (CL-5120) came back clear at 10:55.
5. Re-draft every file from the window. Six went at 11:03.
6. Send every file that still says review or block to Elena. Two of the six were real reviews, Harbor & Co NS-4491 and Copperline Foods NS-5102: an outage hides real reviews among false ones.
7. The relationship managers confirm the re-drafted queue (Priya did at 11:10). Users work from the new drafts only.
8. Read the trace of the next 00:02 batch. It runs unattended, so it is the first proof the fix holds.
When to stop and call: Fix today while no draft from the window has left the desk. Stop if a draft with a false Screen status has left the desk, or any draft shows review or block as clear: Sam disables svc-onboarding-draft that day, relationship managers go back to the manual file that hour, and Dana is told only if a wrong figure left the building. Call Elena for any file still on review or block after the re-draft. Call Marlow IT for the feed.
Who takes it next: Sam's team from 19 December, for the alert and the fail-closed change. Marlow IT for the feed. Elena for each file's real Screen status.
What to tell users: what happened, which files, what to do now, and when they'll hear next. For example: "Screen hasn't answered since 00:02. Drafts since then don't show a real Screen status. Work these files by hand and hold any pack from that window. Some reviews may be real: Elena will confirm each one. Next update at [a time Sam's team controls]."

BEFORE SAM SIGNS
- Whether fail closed is live: it was due before the 00:02 batch after go-live, and no file says it was done.
- Where the alert lands, and who on Sam's team reads it at 00:02.
- A named Marlow IT contact, in and out of hours.
- Whether Northline gives notice of feed changes, and who at Marlow hears it.
- Where the manual file is written down.
- Where the live trace, the prompts and the code sit on Marlow's systems, and who can read and change them.
- Whether Sam's team has run the disable test, and whether disabling the account also cuts off the model endpoint.
- When Sam switches the draft back on. The files say only that after any fix the whole set runs again.
- The memo prompt names Priya as relationship manager on every file. It has to name each file's own.
- The names of the two analysts, and one real file run start to finish by them, with the relationship manager only signing.
```

*[Claude's line references (4, 47 and 49) match this text, so it saw the prompt as given. GPT-6's reply names a role, head of operational risk, and two limits, 2.0x and 20%, that this text doesn't contain, so its chat held more than the prompt.]*

**How the two compared** · [GPT-6](06-handover/ai-replies/5-cold-review.md#gpt-6) · [Claude](06-handover/ai-replies/5-cold-review.md#claude)

| | GPT-6 | Claude |
|---|---|---|
| Verdict | Hand Sam accountability on 19 December, but no unattended running until the P0 items are proven | A strong handover whose risk is timing: five items only the engineer can close, and he leaves tomorrow |
| Both raised | Fail closed not proven; the disable test not run; where the code and prompts live; Priya's name on every memo; no file run by the analysts; the limits kept in two places; no rule for switching back on; the 00:02 alert; Northline's notice of feed changes | The same nine |
| Only this one raised | Priya confirming the whole queue at 11:10 contradicts "her own files only"; a file under review must wait for Elena; the pilot bar has no quality gate | No deputy for Sam; nobody owns telling users; whether outage files count towards the 15 |
| Errors | Lists the limits as 2.0x, 20% and $250,000, leaving out the 30% ownership line; says nobody at Marlow sets a status, where Elena clears in Northline | Says the outage went unseen until 09:04, where Priya opened the queue at 09:10 and reported it at 09:30; guesses Elena approves policy changes, which no case file says |

- **Unasked, both turned my open questions into conditions:** the prompt posed no question, yet both went to the same place. "Before Sam signs" listed what was missing; both wanted evidence for each item and an order, proven before the draft runs unattended or owned with a date. That became the pack's two lists, and the reason it still says "Not yet".
- **GPT-6's sharpest point:** handing Sam responsibility and letting the system run are separate decisions. Until the conditions are proven, the desk works the manual file. Its limits list mixed the code's three with the memo prompt's 2.0x coverage floor, which the code holds only as an unused label: the floor works through Ledger's breach flag.
- **Claude's sharpest point:** the conditions can only be met while I'm still here, which means the day before I leave. I took seven edits (`15b72af`) and left two: GPT-6's rules on which files count towards cycle time, since "15 consecutive files" already rules out choosing them, and Claude's question on outage files, which is Dana's call.
