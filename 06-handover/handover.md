# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam: the engagement letter names him as owner, he has held the off switch since the first file, and from 19 December his team gets the alert when a source system goes quiet. Priya: she is the only person who has used the draft, her files carry fewer returns than the rest of the desk, and she caught the go-live fault. The cast rules her out as owner, not as the person users ask. The pack has to make her someone analysts can ask, never someone they need in order to run a file.

## Final pack, after testing

# Marlow handover pack: Sam Okonkwo and Priya Shah

The embedded engineer leaves on Friday 18 December 2026. The desk keeps what is handed over.

## Part 1: Who does what

| Who | Does | Does not |
|---|---|---|
| Sam Okonkwo, technical owner | Owns the pilot from 19 December. Holds the off switch: disables `svc-onboarding-draft` the same day a draft is wrong, without the model agreeing. His team gets the alert when a source system doesn't answer, and owns the fail-closed change. | Own a prompt that lives on one person's laptop |
| Sam's two analysts | Run a file from this pack. Pass each blocker to the person who clears it. | Clear, submit, book or move a Vault file: the pilot has no such tool |
| Priya Shah, domain champion | Answers users' questions about the draft. Confirms what the request reader took from the email, records what no tool returns, and signs what goes to committee. | Own the pilot, or run a file for the analysts: they manage without her |
| Elena Voss, compliance | Clears or escalates a Screen `review` in Northline. Returns a memo that breaks policy. | Fix the folder |
| Marlow IT | Points the pilot at the Screen feed | |
| Northline | Runs Screen and sets each status | Work for Marlow: no one at Marlow is a Northline analyst |
| Dana Ruiz, sponsor | Is told if a wrong figure left the building | |

Nobody on the desk sets a Screen status: not Priya, not the service account.

Sources: marlow/cast.md, marlow/engagement.md, marlow/tools.md, marlow/policy/screen-rules.md, 03-access/access-boundary.md, 05-rollout/incident-note.md.

## Part 2: Runbook entry

**Name:** Screen not answering

**Symptom:** the Screen call gets no answer. With fail closed in place, the file gets no draft, the trace says "no answer" and Sam's team gets an alert. Without it, as on go-live day, every draft says "review, case: none", on every file at once.

**How to confirm:**
- Open one affected file's trace. The Screen call waits 30 seconds with no answer (Kestrel Tools, 09:04 on go-live day).
- Find when it started. On go-live day the first call with no answer was at 00:02, in the unattended overnight batch.
- Check that Ledger, Atlas and Vault answered on the same run, so the fault is Screen's alone.

**Usual cause:** Northline changed the feed and the pilot kept calling the old one. On go-live day Northline had moved Screen to v3 at midnight on Sunday. This has happened once.

**Steps:**
1. Tell users (below) before fixing anything.
2. Confirm it in the trace, note when it started and list every file drafted since.
3. Sam's team calls Marlow IT to point the pilot at the current feed. On go-live day that took about 30 minutes (10:22 to 10:52).
4. Re-draft one known file on its own as a test. Kestrel Tools (CL-5120) came back `clear` at 10:55.
5. Re-draft every file from the window. Six went at 11:03.
6. Send every file that still says `review` or `block` to Elena. Two of the six were real reviews, Harbor & Co NS-4491 and Copperline Foods NS-5102: an outage hides real reviews among false ones.
7. Priya confirms the re-drafted queue (11:10). Users work from the new drafts only.
8. Read the trace of the next 00:02 batch. It runs unattended, so it is the first proof the fix holds.

**When to stop and call:**
- **Fix today** while no draft from the window has left the desk: the system only read and drafted.
- **Stop** if a draft with a false Screen status has left the desk, or any draft shows `review` or `block` as `clear`. Sam disables `svc-onboarding-draft` that day, Priya goes back to the manual file that hour, and Dana is told only if a wrong figure left the building.
- **Call Elena** for any file still on `review` or `block` after the re-draft. Only she clears or escalates.
- **Call Marlow IT** for the feed (step 3).

**Who takes it next:** Sam's team from 19 December, for the alert and the fail-closed change. Marlow IT for the feed. Elena for each file's real Screen status.

**What to tell users:** what happened, which files, what to do now, and when they'll hear next. For example: "Screen hasn't answered since 00:02. Drafts since then don't show a real Screen status. Work these files by hand and hold any pack from that window. Some reviews may be real: Elena will confirm each one. Next update at [a time Sam's team controls]." On go-live day Priya held the Kestrel Tools pack and warned the committee it might be late.

**Missing from the files:**
- Whether fail closed is live. It was due before the 00:02 batch after go-live, tested on a forced timeout, and no file says it was done.
- Where the alert lands, and who on Sam's team reads it at 00:02.
- A named Marlow IT contact, in and out of hours.
- Whether Northline gives notice of feed changes, and who at Marlow hears it. Nobody has said whether Marlow IT was warned about v3.
- Where the manual file is written down.
- Where the live trace sits at Marlow, and who can read it.
- Whether Sam's team has run the disable test, and whether disabling the account also cuts off the model endpoint.
- When Sam switches the draft back on. The files say only that after any fix the whole set runs again.
- The names of the two analysts.

Sources: 05-rollout/incident-note.md, 05-rollout/rollout-ladder.md, 05-rollout/NOTES.md, 03-access/access-boundary.md, 02-workflow/decomposition.md, marlow/systems/screen.md.

## What I kept, and why

Kept: Screen not answering

Why: t has already happened on live files, six of six on go-live morning, and the incident note says sources will fail again. It hits every file at once, an analyst can handle it without touching code, and nobody at Marlow has yet run it without me.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: Event 1: Stop, against my Fix today. The pack says Sam disables the account "the same day a draft is wrong", so it treated any wrong draft as Stop. Event 3: Fix today, against my Stop, rising to Stop only if the trace showed a Screen status as clear. The pack never says the draft may not mark a file ready. Event 2 matched. It could not say who moves a Vault file, who or what marks a file ready, where the trace sits, or that a cycle-time alert exists.

What I changed in the pack: ix changes, all from Sam's reply. Each file's relationship manager, not Priya, confirms the extract and signs; Priya answers questions and does this on her own files. Added who clears each of the four blockers, including who moves a Vault file. Added Stop, Fix today and Log it, and tied Sam's off switch to Stop instead of to any wrong draft. The service account never writes that a file is ready while a blocker is open, and leaves the recommendation blank. Added where the prompts, rules and limits live, and that the limits sit in two places. Renamed the missing list "Before Sam signs" and added one real file run by the two named analysts.

Would they take on the desk with the pack: Not yet
