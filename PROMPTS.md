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

Claude Code, in a new session in this repo, so Dana starts without the files read in step 1.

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
- **Claude read the sketch; GPT-6 read the roles.** Claude named two boxes where the system makes a call a person should sign. GPT-6 mostly restated who signs what, but added the one measure the pitch lacks: misses and false alarms for each check.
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
Read marlow/desk-sample.md, marlow/tools.md and marlow/cast.md. For each step I marked Automate, give me a TLDR of at most five one-line bullets. Use the facts from those files, with the numbers. The bullets are how often it happens, what it costs in time or returns, what goes wrong with it, whether the tools can read what it needs, and who would use the result. Do not tell me what to build and do not score anything. If the files do not say, write "not in the files". If a fact is the same for every step, say so once at the top and do not repeat it under each step.

Steps: [the steps you marked Automate]
```

**Reply** · [02-workflow/ai-replies/3-automate-brief.md](02-workflow/ai-replies/3-automate-brief.md)

### 4. Agree success with Elena

Claude Code, in a new session in this repo, so Elena hasn't seen Priya's file.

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
- **Claude was sharper on the test:** it found the missing set-level pass rule, where 29 good files in 30 could pass, and named the cases the set must hold. GPT-6 only called the sample small. The returns sample holds 5 related-party and 6 Screen files (`marlow/desk-sample.md`), so a minimum per reason has a ceiling.
- **One point conflicts with the record:** `marlow/tools.md` says "The service account is accountable for what the draft contains". Claude's point still stands in substance: a person has to own the list once it is relied on, which is Priya's sign-off from the Module 1 review. Neither reviewer saw `tools.md` or `desk-sample.md`, so their agreement rests on the same two extracts.

### 6. Confirm the review changes with Elena

Claude Code, in this repo, after the cold review, to confirm the pass rule and golden set the reviews added to the success agreement.

```text
Read personas/elena.md and play that person. I am the embedded engineer. We are agreeing the Module 2 success agreement.
```

**Transcript** · [02-workflow/ai-replies/6-elena-follow-up.md](02-workflow/ai-replies/6-elena-follow-up.md). Run in the same session as the rest of Module 2; Elena's card says earlier files don't count.

---

## Module 3 · Access boundary

### 1. Walk through the lab

_To log after class: the `03-access/LAB.md` paste and the walkthrough transcript._

### 2. Review the access boundary cold

GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with the tool list, the cast, the letter and the access boundary pasted in. Approved 8 December 2026, to run once the boundary is saved.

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
