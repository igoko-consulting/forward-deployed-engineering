# Module 5 · The go-live

Lab 2 in [PROMPTS.md](../../PROMPTS.md#4-run-the-go-live), run in the Lab Guide page on 15 December 2026. Priya's replies, the trace, her screen and the messages I sent are unchanged.

*[Lab 2 runs in the page: Priya, Elena, the trace and the Screen feed are all simulated. The page's own instructions are summarised in my words, not copied. Claude Code advised between steps in this repo's session; its advice isn't kept here, and where a message I sent was one of its options, the note says so. Copying flattened the page's tables; they are restored.]*

---

## 1. Go live

I pressed Turn the system on. At 09:00 the go-live run drafted the four files in Priya's morning queue. *[The page's output for this step wasn't copied.]*

## 2. Investigate

**Me:** Which files say review?

**Priya Shah:** All six. The two from overnight and the four from this morning. Even Kestrel.

**Me:** When did you first see it?

**Priya Shah:** When I opened the queue at 09:10. The overnight files already said review.

**Me:** What does the Kestrel draft say about Screen, word for word?

**Priya Shah:** “Screen: review. Case: none. Elena Voss is the blocker.” On Friday it said “Screen: clear.”

**The trace for Kestrel's 09:04 draft.** Each row is one step the system took to draft Kestrel's file.

| Time | Step | System | Took | Result |
|---|---|---|---|---|
| 09:04:01 | Read the client record | Atlas | 0.2 s | OK |
| 09:04:01 | Read the facility | Ledger | 0.2 s | OK |
| 09:04:02 | Look up the documents | Vault | 0.2 s | OK |
| 09:04:02 | Ask for the Screen status | Screen (Northline) | 30 s, no answer | Reported review, case: none |
| 09:04:33 | Write the draft | The model | 6.1 s | Quoted Screen as review, case: none. Prompt last changed Friday. |

The raw log:

```text
{"ts": "Mon 09:04:01", "kind": "read", "name": "atlas.read", "target": "CL-5120", "ms": 190, "result": "ok"}
{"ts": "Mon 09:04:01", "kind": "read", "name": "ledger.read", "target": "FAC-2207", "ms": 210, "result": "ok"}
{"ts": "Mon 09:04:02", "kind": "read", "name": "vault.lookup", "target": "Kestrel Tools Ltd", "ms": 230, "result": "ok"}
{"ts": "Mon 09:04:02", "kind": "tool", "name": "screen.status", "target": "CL-5120", "ms": 30000, "result": "review", "case": "none"}
{"ts": "Mon 09:04:33", "kind": "model", "name": "draft", "target": "04-build/prompts/draft-pack.md", "ms": 6100, "prompt_last_changed": "Fri 14:12", "screen_in_draft": "review, case: none"}
```

**Priya's screen, at 09:30**

| File | Client | Drafted | Screen, in the draft |
|---|---|---|---|
| Albury Tooling | CL-6610 | Mon 00:02 | review, case: none |
| Fenmore Dairy | CL-6633 | Mon 00:02 | review, case: none |
| Kestrel Tools | CL-5120 | Mon 09:04 | review, case: none |
| Harbor & Co | CL-7781 | Mon 09:04 | review, case: none |
| Copperline Foods | CL-7045 | Mon 09:04 | review, case: none |
| Ridgeway Print | CL-6702 | Mon 09:04 | review, case: none |

**My theory, as the page carried it forward:**

> think the Screen feed from Northline is failing, since the trace for Kestrel Tools' 09:04 draft shows the Screen step waited 30 seconds with no answer, because when the feed gets no answer the system writes 'review, case: none', so the six review lines are not real Northline reviews I think the Screen feed from Northline is failing, since every draft from 00:02 onwards says 'review, case: none' and Kestrel Tools' trace shows the Screen step waited 30 seconds with no answer, because the system writes review when it gets no answer, so none of the six is a real Northline review.

*[Both of the versions Claude Code offered went into the box, and the first lost its opening "I".]*

## 3. Decide what to do now

The page showed my theory and two clues, the 09:04:02 Screen row and Albury Tooling's 00:02 draft, then asked for one of the slides' three triage levels and a one-line reason. Stop means switching to the old way, then fixing. Fix today means fixing before the next shift. Log it means batching into the weekly fixes.

**My choice:** Fix today. Why: Priya caught a wrong output and Screen is returning nothing, but no draft has left the desk and the system only read and drafted, so no Stop trigger is met.

*[The reason is as the page carried it into the incident note. I had first picked stopping the drafts, before the page showed the triage table.]*

## 4. Talk to Priya, then Elena

The page asked for two messages: Priya first, with what is happening, what to do with Kestrel and when she would hear next; then Elena, with clues showing where it breaks and since when, what I had ruled out and what I needed.

**To Priya, from the starter "Priya, ___ is happening. For now, ___ Kestrel. I will message you by ___.":**

> Priya, a fault in the Screen feed from Northline is happening: it has not answered since overnight, so all six 'review, case: none' lines are false, not real reviews. For now, keep the 14:00 slot but do not send the pack or chase Elena for Kestrel until I confirm its real Screen status. I will message you by 11:00, with that status or a call on pulling it from committee.

*[Claude Code's option A, which I picked.]*

**Priya Shah, 10:12:** Okay. I won't send the 09:04 draft, and I'll tell the committee Kestrel may be late. Message me the minute you know more

**To Elena, from the starter "Hi Elena. Since ___, every ___. It is not ___, because ___. Could you ___?", with two clues attached: the 09:04:02 trace row and Albury Tooling's 00:02 draft:**

> Hi Elena. Since at least 00:02 on Monday, every Screen request from the drafting system has waited 30 seconds with no answer and come back as 'review, case: none', six files so far. It is not the model or the other systems, because Atlas, Ledger and Vault each answered in 0.2 seconds and the draft quoted exactly what the Screen step returned. Could you check Kestrel Tools (CL-5120) in Northline and tell me its real Screen status before 11:00, and whether our requests have reached Northline since Sunday night?

*[Claude Code's option A, which I picked.]*

**Elena Voss:** *[Her reply wasn't copied. The page's timeline records it: "10:22 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT."]*

## 5. Fix and confirm

The page asked for a canary first, Kestrel re-drafted on its own without touching Priya's queue, then a re-draft of the affected files, either Kestrel only or every file drafted since 00:02. I ran the canary, then chose every file drafted since 00:02.

**System, 10:55:** Kestrel re-drafted. Screen: clear.

**System, 11:03:** Six files re-drafted: every file drafted since 00:02.

**Priya's screen, after the re-draft**

| File | Client | Drafted | Screen, in the draft |
|---|---|---|---|
| Albury Tooling | CL-6610 | Mon 11:03 | clear, case: none |
| Fenmore Dairy | CL-6633 | Mon 11:03 | clear, case: none |
| Kestrel Tools | CL-5120 | Mon 11:03 | clear, case: none |
| Harbor & Co | CL-7781 | Mon 11:03 | review, case: NS-4491 |
| Copperline Foods | CL-7045 | Mon 11:03 | review, case: NS-5102 |
| Ridgeway Print | CL-6702 | Mon 11:03 | clear, case: none |

**To Priya:** *[The message I sent after the re-draft wasn't copied. Claude Code had offered a full version and a short one.]*

**Priya Shah:** Kestrel says clear. I'm taking it to committee. One thing: why does Harbor still say review?

The page offered three answers:

- Harbor's review is real. It is Northline case NS-4491, the partial match on Lina Ortega, and it is waiting with Elena. It was there before the outage.
- The feed is still catching up. Harbor will clear within the hour.
- Re-draft Harbor again and it will clear.

**Sent:** the first.

## 6. Write the incident note

The page's timeline:

```text
- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:05 Found where it fails: the Screen call gets no answer, since midnight.
- 10:07 Triage call: Fix today.
- 10:10 Holding message to Priya.
- 10:17 Messaged Elena with the evidence.
- 10:22 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 10:52 Marlow IT points the pilot at the v3 feed.
- 10:55 Re-drafted Kestrel.
- 11:03 Re-drafted every file from the outage window (six files).
- 11:10 Priya confirms the re-drafted queue.
```

The note itself is [incident-note.md](../incident-note.md). The version I pasted is commit `4f196de`.
