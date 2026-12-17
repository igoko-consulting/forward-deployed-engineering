# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam: the engagement letter names him as owner, he has held the off switch since the first file, and from 19 December his team gets the alert when a source system goes quiet. Priya: she is the only person who has used the draft, her files carry fewer returns than the rest of the desk, and she caught the go-live fault. The cast rules her out as owner, not as the person users ask. The pack has to make her someone analysts can ask, never someone they need in order to run a file.

## Final pack, after testing

### Marlow handover pack: Sam Okonkwo and Priya Shah

The embedded engineer leaves on Friday 18 December 2026. The desk keeps what is handed over.

#### Part 1: Who does what

| Who | Does | Does not |
|---|---|---|
| Sam Okonkwo, technical owner | Owns the pilot from 19 December. Holds the off switch: disables `svc-onboarding-draft` the same day he calls Stop, without the model agreeing. His team gets the alert when a source system doesn't answer, and owns the fail-closed change. | Own a prompt that lives on one person's laptop |
| Sam's two analysts | Run a file from this pack. Pass each blocker to the person who clears it. | Clear, submit, book or move a Vault file: the pilot has no such tool |
| Each file's relationship manager | Confirms what the request reader (a model step with no tools) took from the email, records what no tool returns, clears the blockers below that are theirs, and signs what goes to committee. | |
| Priya Shah, domain champion | Answers users' questions about the draft. Does the relationship manager's part on her own files only. | Own the pilot, or run a file for the analysts: they manage without her |
| Elena Voss, compliance | Clears or escalates a Screen `review` in Northline. Returns a memo that breaks policy. | Move a misfiled Vault file |
| `svc-onboarding-draft` | Reads Ledger, Atlas, Vault and Screen, and writes one staging draft listing every blocker, where it sits and who clears it. | Write that a file is ready while a blocker is open, or fill in the recommendation |
| Marlow IT | Points the pilot at the Screen feed | |
| Northline | Runs Screen and sets each status | Work for Marlow: no one at Marlow is a Northline analyst |
| Dana Ruiz, sponsor | Is told if a wrong figure left the building | |

Nobody on the desk sets a Screen status: not a relationship manager, not the service account.

**Who clears each blocker the draft lists**

| Blocker | Who clears it |
|---|---|
| A required source document is missing | The relationship manager asks the client for it |
| A Vault file sits under the wrong legal entity | The relationship manager moves it: moving a file is a human action |
| Screen says `review` or `block` | Elena. On `review` the file waits for her; on `block` it does not go to committee |
| Use of proceeds above $250,000 to a related party, including a director who owns 30% or more of the payee | The relationship manager discloses it in its own section, and Elena reviews it |

**How serious**
- **Stop:** harm has reached a customer, a draft with a false status has left the desk, or the system acted outside its limits, such as showing a `review` or `block` as `clear`. Sam disables `svc-onboarding-draft` that day, and relationship managers go back to the manual file that hour.
- **Fix today:** the system is wrong or down, and nobody outside has been hurt.
- **Log it:** it can wait for Sam's team's next report to Dana.
- **Back on after a Stop:** Sam switches the draft back on only after a clean full rerun of every case, with Elena confirming any file that was on `review` or `block`.

**Where it lives:** the prompts are in `04-build/prompts/`, and the rules and the three policy limits (20% of revenue for a subsidiary, $250,000 and 30% for a related party) in `04-build/harness/find_blockers.py`. The limits are also written into the memo prompt, `04-build/prompts/draft-pack.md`, so a policy change means changing both and rerunning every case: the cases in `04-build/cases/`, their expected blockers in `04-build/evals/expected/`, run with `python3 04-build/evals/run_evals.py`. The 2.0x interest coverage floor works through Ledger's breach flag and the memo prompt's rule 1; the constant for it in the code is a label only. Owed, not built: a check that fails when the prompt's limits and the code's differ.

**The pilot bar:** Dana funds the pilot if, on 15 consecutive files, the median cycle time is 5 days or under (11 today) and the four return reasons fall to zero on the checks the pilot is allowed to perform. The four reasons are a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status and an undisclosed related-party use of proceeds. The checks the pilot is allowed to perform are its five tools plus the facts the relationship manager records. A run of 15 only counts if no reset event happened during it, the same gate as the rollout plan's benchmark: a draft that states a fact a source system contradicts, reports anything a source never returned, shows a `review` or `block` as `clear`, or fills in the recommendation. Sam's team reports both numbers to Dana. Cycle time runs from request to committee pack, measured on live files from go-live. The return reasons are judged against the blockers Elena labels.

**What comes next:** hypercare for the three weeks after go-live (weeks 11 to 13 of the rollout plan), then the rest of the desk over two weeks (weeks 14 to 15). Both fall after 18 December, so both are Sam's.

Sources: marlow/cast.md, marlow/engagement.md, marlow/tools.md, marlow/desk-sample.md, marlow/policy/credit-policy.md, marlow/policy/screen-rules.md, marlow/systems/vault.md, 03-access/access-boundary.md, 04-build/prompts/draft-pack.md, 02-workflow/decomposition.md, 05-rollout/rollout-ladder.md, 05-rollout/incident-note.md.

#### Part 2: Runbook entry

**Name:** Screen not answering

**Symptom:** the Screen call gets no answer. With fail closed in place, the file gets no draft, the trace says "no answer" and Sam's team gets an alert. Without it, as on go-live day, every draft says "review, case: none", on every file at once.

**How to confirm:**
- Open one affected file's trace. The Screen call waits 30 seconds with no answer (Kestrel Tools, 09:04 on go-live day).
- Find when it started. On go-live day the first call with no answer was at 00:02, in the unattended overnight batch.
- Check that Ledger, Atlas and Vault answered on the same run, so the fault is Screen's alone.

**Usual cause:** Northline changed the feed and the pilot kept calling the old one. On go-live day Northline had moved Screen to v3 at midnight on Sunday. This has happened once.

**Steps:**
1. Sam's team tells users (below) before fixing anything.
2. Confirm it in the trace, note when it started and list every file drafted since.
3. Sam's team calls Marlow IT to point the pilot at the current feed. On go-live day that took about 30 minutes (10:22 to 10:52).
4. Re-draft one known file on its own as a test. Kestrel Tools (CL-5120) came back `clear` at 10:55.
5. Re-draft every file from the window. Six went at 11:03.
6. Send every file that still says `review` or `block` to Elena. Two of the six were real reviews, Harbor & Co NS-4491 and Copperline Foods NS-5102: an outage hides real reviews among false ones.
7. The relationship managers confirm the re-drafted queue (on go-live day Priya, the pilot's only user, confirmed all six at 11:10). Users work from the new drafts only.
8. Read the trace of the next 00:02 batch. It runs unattended, so it is the first proof the fix holds.

**When to stop and call:**
- **Fix today** while no draft from the window has left the desk: the system only read and drafted.
- **Stop** if a draft with a false Screen status has left the desk, or any draft shows `review` or `block` as `clear`. Sam disables `svc-onboarding-draft` that day, relationship managers go back to the manual file that hour, and Dana is told only if a wrong figure left the building.
- **Call Elena** for any file still on `review` or `block` after the re-draft. Only she clears or escalates.
- **Call Marlow IT** for the feed (step 3).

**Who takes it next:** Sam's team from 19 December, for the alert and the fail-closed change. Marlow IT for the feed. Elena for each file's real Screen status.

**What to tell users:** what happened, which files, what to do now, and when they'll hear next. For example: "Screen hasn't answered since 00:02. Drafts since then don't show a real Screen status. Work these files by hand and hold any pack from that window. Some reviews may be real: Elena will confirm each one. Next update at [a time Sam's team controls]." On go-live day Priya held the Kestrel Tools pack and warned the committee it might be late.

**Before Sam signs:**

Sam owns the pilot from 19 December. Until every item in the first list is proven, the desk works the manual file and the draft does not run unattended.

*Proven before the draft runs unattended, with evidence, not a promise:*
- Fail closed, tested on a forced timeout: "no answer" in the trace, no draft and an alert. It was due before the 00:02 batch after go-live, and no file says it was done.
- The disable test: Sam's team disables `svc-onboarding-draft` once, the log records it, and the model endpoint is cut off too.
- The write test: one `memo.draft` to the minute folder is refused by Memo, and the log records it.
- The 00:02 alert reaching a named person on Sam's team.
- The live trace, the prompts and the code on Marlow's systems, each opened by Sam's team, with who can read and change them written down.
- The memo prompt and the blocker rules in `04-build/harness/find_blockers.py` naming each file's own relationship manager, tested on a file that isn't Priya's. Today both name Priya on every file.
- The manual file written down where the desk can find it.
- One real file run start to finish by the two named analysts, with the relationship manager only signing.

*Owner and date needed:*
- A named Marlow IT contact, in and out of hours.
- Whether Northline gives notice of feed changes, and who at Marlow hears it. Nobody has said whether Marlow IT was warned about v3.
- A deputy for Sam, who disables the account when he isn't there.

Sources: 05-rollout/incident-note.md, 05-rollout/rollout-ladder.md, 05-rollout/NOTES.md, 03-access/access-boundary.md, 02-workflow/decomposition.md, marlow/systems/screen.md.

## What I kept, and why

Kept: Screen not answering

Why: It has already happened on live files, six of six on go-live morning, and the incident note says sources will fail again. It hits every file at once, an analyst can handle it without touching code, and nobody at Marlow has yet run it without me.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: Event 1: Stop, against my Fix today. The pack says Sam disables the account "the same day a draft is wrong", so it treated any wrong draft as Stop. Event 3: Fix today, against my Stop, rising to Stop only if the trace showed a Screen status as clear. The pack never says the draft may not mark a file ready. Event 2 matched. It could not say who moves a Vault file, who or what marks a file ready, where the trace sits, or that a cycle-time alert exists.

What I changed in the pack: Six changes, all from Sam's reply. Each file's relationship manager, not Priya, confirms the extract and signs; Priya answers questions and does this on her own files. Added who clears each of the four blockers, including who moves a Vault file. Added Stop, Fix today and Log it, and tied Sam's off switch to Stop instead of to any wrong draft. The service account never writes that a file is ready while a blocker is open, and leaves the recommendation blank. Added where the prompts, rules and limits live, and that the limits sit in two places. Renamed the missing list "Before Sam signs" and added one real file run by the two named analysts. After the test, a consistency check added a seventh: the pilot bar, and that Sam's team reports both of Dana's numbers to her. After two cold reviews, Before Sam signs became conditions with evidence, and the pack gained a rule for switching back on, the full limits and regression set, and a defined pilot bar. A last consistency pass widened Stop to a false draft leaving the desk, added the minute-folder write test, said how the coverage floor works, added the rollout plan's last two phases, and tied Log it to Sam's team's report to Dana.

Would they take on the desk with the pack: Not yet
