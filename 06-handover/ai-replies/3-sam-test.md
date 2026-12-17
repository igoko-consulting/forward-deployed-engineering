# Module 6 · Sam tests the pack

Prompt 3 in [PROMPTS.md](../../PROMPTS.md#3-test-the-pack), run on 17 December 2026 in a new Claude Code session in this repo, which had seen only the pack and the two files the prompt names. The reply is unchanged.

*[The lab session started the new session with my paste word for word, plus the background line below. The pack in the prompt is the step 2 pack, before the six changes Sam's reply earned. The session read `marlow/cast.md` and `marlow/engagement.md`, opened nothing else and wrote nothing.]*

---

**Background the lab session added**

```text
Martin Cook is running step 03 of the Module 6 Lab Guide in this course repo. The prompt below is pasted word for word from the Lab Guide. Answer it as written, in character, using only the two files it names and the pack it contains. Do not open any other file, write any file or commit anything. Reply in the prompt's own format.
```

**Prompt**

```text
Read marlow/cast.md and marlow/engagement.md, and play Sam Okonkwo. I am Kestrel’s embedded FDE on the Marlow pilot, and the engagement has ended. It is the week after, and you run the desk. The pack below is all you have. Stay in character: do the job as best you can with what you were given, and do not comment on whether you were the right person for it. Handle these three things one at a time. For each, say in three lines or fewer which of Stop, Fix today or Log it you would treat it as, what you would do, who you would call, and anything the pack does not tell you.

1. Priya says a draft cites a Vault file that sits under the wrong legal entity.
2. An alert fires: the median cycle time has been 7 days over the last 15 files.
3. Elena Voss asks why a file was marked ready for committee.

Then say whether you would take on the desk with this pack, judging it by what the engagement letter asks of the owner, and what would change your answer.

PACK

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
```

**Reply**

**1. Priya says a draft cites a Vault file under the wrong legal entity**
- **Stop.** A draft that cites the wrong entity's file is a wrong draft. I disable `svc-onboarding-draft` today, and Priya holds that pack and works the file by hand.
- **Call:** Priya, to find out whether the draft left the desk. Dana only if a wrong figure left the building. Elena doesn't fix folders, and my analysts can't move a Vault file.
- **Not in the pack:** who does move the file, whether the draft checks the entity at all, how I check the rest of the queue for the same fault, and what lets me switch the draft back on.

**2. Alert: median cycle time 7 days over the last 15 files**
- **Log it.** Nothing wrong has left the desk. But 7 days misses the 5-day bar Dana pays against (it was 11 before), so this run doesn't earn the funding.
- **Do:** my team goes through the 15 files to see where the days went, and I tell Dana. I call Priya or Elena if files sat waiting on them.
- **Not in the pack:** that this alert exists, who gets it, where the clock starts and stops, and whether it counts the outage files that were drafted again.

**3. Elena asks why a file was marked ready for committee**
- **Fix today:** she gets an answer today. Priya signs what goes to committee, so I ask her what she signed on, and I open the file's trace to show Elena what each system returned.
- **Stop** if the trace shows a Screen `review` or `block` as `clear`, or a missing source. Then I disable `svc-onboarding-draft` and hold the pack.
- **Not in the pack:** who or what marks a file ready, where the trace sits and whether I can read it, and whether Ruth has already minuted it. I book in Ledger only after the minute exists.

**Would I take on the desk with this pack?**

No, not yet. The letter makes me owner on two conditions, and I've already said no to owning a prompt that lives on one person's laptop.
- **Four pages:** met.
- **Two analysts run a file without Priya:** not met.
  - The pack has a runbook for one fault, Screen not answering, and no steps for an ordinary file.
  - On every file, Priya confirms what the request reader took from the email and records what no tool returns. So my analysts still need her before she signs.
  - The analysts aren't named.
- **Not on one laptop:** I can't tell. The pack doesn't say where the prompt, the code or the live trace sits at Marlow, or who can change them.
- **The off switch I hold:** I can't rely on it yet. Nobody has said:
  - whether fail closed is live
  - whether disabling the account also cuts off the model
  - where the 00:02 alert lands.

What would change my answer:
- **A one-page procedure for an ordinary file:** each system to read, what each of the four return reasons looks like in a draft, and who clears each one, including who moves a Vault file.
- **Where it lives:** the prompt, code and trace on Marlow's systems, under my team's access, with one named person who can change them.
- **Proof my team has run:**
  - fail closed tested on a forced timeout
  - a disable test that also cuts off the model endpoint
  - the alert reaching a named person
  - a Marlow IT contact, in and out of hours.
- **One real file:** run start to finish by my two named analysts, with Priya only signing, plus a written rule for when I switch the draft back on.
