# Module 6 · The three failures and the pack

Prompts 1 and 2 in [PROMPTS.md](../../PROMPTS.md#2-write-the-pack), run in Claude Code on 17 December 2026, in this repo. The replies are unchanged.

Jump to: [Prompt 1](#prompt-1) · [Prompt 2](#prompt-2)

*[Two Lab Guide prompts in one session. Each reply ends with the options Claude Code offered before I chose. Link paths are adjusted to work from this folder; the words are unchanged.]*

---

## Prompt 1

**Prompt**

```text
Read marlow/cast.md, marlow/engagement.md, 04-build/proof-of-concept.md and 05-rollout/incident-note.md. I am Kestrel’s embedded FDE on the Marlow pilot, and the engagement is ending. List the three failures a user at Marlow is most likely to report. Give each one a short name, one line on what the user sees, and the file it came from.
```

**Reply**

## Prompt 1 reply

The three failures a user at Marlow is most likely to report, most likely first:

1. **Screen not answering**
   - **What the user sees:** every draft says "Screen: review, case: none", or, since the fail-closed change, there is no draft at all for the file. Real reviews are mixed in with the false ones.
   - **From:** `05-rollout/incident-note.md`. It hit six of six files on go-live morning, from 00:02 until 10:52, and the note says sources will fail again.
2. **Draft asks for a figure Marlow already has**
   - **What the user sees:** the draft says no current coverage figure is on file and tells Priya to get one from the client, while Ledger holds three later quarters, including 2026 Q2 at 2.5x.
   - **From:** `04-build/proof-of-concept.md`, the Harbor memo. The harness passes only the breach flag, not Ledger's coverage table.
3. **Blocker missing from the draft**
   - **What the user sees:** a draft that lists fewer blockers than the file has. On Harbor, the missing subsidiary pack and the related-party use of proceeds appeared only under "Needs a person", because a policy limit was blank and the rule was skipped.
   - **From:** `04-build/proof-of-concept.md`, first eval run. It is fixed now, but it comes back whenever someone changes the policy limits in one place and not the other.

## Which one to keep

- **A, Screen not answering (recommended, 85%):**
  - It is the only one that has already happened on live files, and on every file at once.
  - An analyst can act on it without changing code: the alert, the manual file, Marlow IT, a test on one known file, then Elena confirms each file's real status.
  - Module 5 committed the handover to carrying it ([NOTES.md:45](../../05-rollout/NOTES.md)).
  - The Lab Guide's runbook fields (symptom, how to confirm, cause, steps, when to stop and call, what to tell users) fit an outage better than a code fault.
  - **Missed:** no committed file confirms the fail-closed change went in before the 00:02 batch ([incident-note.md:56](../../05-rollout/incident-note.md)). That decides which symptom the entry describes, so prompt 2 should list it as missing.
- **B, Blocker missing (60%):** the most harmful, because a hidden blocker becomes a compliance return in Dana's count. But it is the least likely to be reported, because the user can't see what isn't on the page, and the fix is a code change, not a runbook step.
- **C, Figure Marlow already has (50%):** annoying for Priya, but a known data gap that needs the harness changed. There is nothing in it for an analyst to run.

**"Why this one matters more" (draft for your field):**

> It has already happened on live files, six of six on go-live morning, and the incident note says sources will fail again. It hits every file at once, an analyst can handle it without touching code, and nobody at Marlow has yet run it without me.

Which failure goes in the runbook entry: Screen not answering (recommended), blocker missing, or the figure Marlow already has?

---

## Prompt 2

**Prompt**

```text
Marlow can take one runbook entry. Write a one-page pack for Sam Okonkwo (technical owner) and Priya Shah (domain champion). It has two parts. First, who does what. Second, one runbook entry for "Screen not answering" with a name, the symptom, how to confirm it, the usual cause, numbered steps, when to stop and call, who takes it next, and what to tell users. Use only facts from the files. Where the files do not give a fact, write what is missing.
```

**Reply**

## Prompt 2 reply: the pack

```markdown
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

## Checking the claims against their sources

The Lab Guide's tip asks for one claim to be checked. I checked the main ones:

| Claim in the pack | Source | Matches |
|---|---|---|
| 30 seconds with no answer, Kestrel Tools at 09:04 | [incident-note.md:10](../../05-rollout/incident-note.md) | Yes |
| First call with no answer at 00:02 | [incident-note.md:15](../../05-rollout/incident-note.md) | Yes |
| v3 at midnight on Sunday | [incident-note.md:9](../../05-rollout/incident-note.md) | Yes |
| 10:22 to 10:52, Kestrel Tools clear at 10:55, six at 11:03, queue confirmed at 11:10 | [incident-note.md:22](../../05-rollout/incident-note.md) | Yes |
| NS-4491 and NS-5102 were real reviews | [incident-note.md:51](../../05-rollout/incident-note.md) | Yes |
| Fix today because no draft left the desk | [incident-note.md:36](../../05-rollout/incident-note.md) | Yes |
| Fail closed: Sam's team gets the alert and owns the change after 18 December | [incident-note.md:56](../../05-rollout/incident-note.md) | Yes |
| Priya to the manual file, Dana told only if a wrong figure left the building | [access-boundary.md:59](../../03-access/access-boundary.md) | Yes |
| After any fix, the whole set runs again | [decomposition.md:98](../../02-workflow/decomposition.md) | Yes |

**Two lines are design choices, not facts from the files.** You should know which before you paste:
- **"Sam's team calls Marlow IT":** on go-live day Elena made that call ([incident-note.md:22](../../05-rollout/incident-note.md)). Sam's team making it is the Module 5 debrief's recommendation, which fits a technical owner.
- **"Check that Ledger, Atlas and Vault answered":** this comes from your own Module 5 notes ([NOTES.md:25](../../05-rollout/NOTES.md)), not the incident note.

The Stop line combines the boundary's off switch with the rollout plan's stop event, "shows a Screen review or block as clear" ([rollout-ladder.md:8](../../05-rollout/rollout-ladder.md)). Nothing in it is invented.

**Missed:** the re-enable rule ("Sam switches it back on only after a full rerun") appears only in your git-ignored Module 5 prep note, never in a committed file. That's why the pack lists it as missing rather than stating it.

Paste this pack into the Lab Guide as it is, or change something first?
