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

### 2. Interview the sponsor

Claude Code, in a new session in this repo, so Dana starts without the files read in step 1.

```text
Read personas/dana.md and play that person. I am the embedded engineer. I will interview you for about five minutes.
```

**Transcript** · [01-fit/ai-replies/2-dana-interview.md](01-fit/ai-replies/2-dana-interview.md). Run in the same session as step 1, not a new one; Dana's card says earlier files don't count.

### 3. Review the pitch cold

GPT-6, then Claude. _Draft, for approval before it runs._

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

---

## Module 2 · Workflow decomposition

### 1. Interview Priya

Claude Code, in this repo, after watching the recording.

```text
Read personas/priya.md and play that person. I am the embedded engineer. I will ask you follow-up questions about how you worked the Harbor file.
```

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

### 3. Brief the steps to automate

Claude Code, in the same session.

```text
Read marlow/desk-sample.md, marlow/tools.md and marlow/cast.md. For each step I marked Automate, give me a TLDR of at most five one-line bullets. Use the facts from those files, with the numbers. The bullets are how often it happens, what it costs in time or returns, what goes wrong with it, whether the tools can read what it needs, and who would use the result. Do not tell me what to build and do not score anything. If the files do not say, write "not in the files". If a fact is the same for every step, say so once at the top and do not repeat it under each step.

Steps: [the steps you marked Automate]
```

### 4. Agree success with Elena

Claude Code, in a new session in this repo, so Elena hasn't seen Priya's file.

```text
Read personas/elena.md and play that person. I am the embedded engineer. We are agreeing the Module 2 success agreement.
```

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

GPT-6, then Claude. _Draft, for approval before it runs._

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
