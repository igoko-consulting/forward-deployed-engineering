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
