# Module 2 notes: Discover and Decompose a Workflow

7 Dec 2026. Draws on module 2 of Product School's Forward Deployed Engineering course. Builds on the Module 1 pitch: the check for the four return reasons. Output: [decomposition.md](decomposition.md).

## The big idea

- **Learn the work from the person who does it, then check it against the records:** watching one real case replaces a guess with a spec, and where the person's account and a system disagree, the system wins. How they work stays on the map even where it breaks the official process, because people keep working the way they already do. Missed: the record can be wrong too. A system that "wins" by default can hide a data problem the person has been working around for years.
- **Remove before you automate, and agree the test before you build:** most of the value is in the steps you delete or leave with a person, and a one-page agreement with the customer's expert is the gate to the next stage. Missed: deleting steps is a change to how people work, not just to the design. Every delete needs the person who did the step to agree it no longer matters.

## Discovering the work

- **Five moves:** pick one real case, watch it start to finish, note the workarounds (the side spreadsheet, the sticky note, the call to a colleague), ask the next question, and check what the person states as fact against the records. Missed: one case shows one path. Harbor happens to carry all four return reasons, which makes it a rich case and an unusual one; a typical file may look nothing like it.
- **Six kinds of follow-up question,** each with what it tells you. Missed: the person answers from memory and is busy. Six questions in one message, as I asked them, got six short answers; one question at a time gets the follow-up.

| Ask about | Why it matters |
|---|---|
| A skipped or missing step | Where the official process and the real work part ways |
| Edge cases | Where a person uses judgement, and who makes the call |
| Documentation | Which record the company treats as correct, and whether a side copy disagrees |
| Limits and security | Which actions are hard to undo or need approval |
| A good result | The standard the system will be tested against |
| What happens next | The format and system the output has to land in |

- **Compare the sketch with the real process:** put the day-one sketch beside the map and look for a step it left out, or a step it gave to the system that a person does by hand. Missed: the comparison also shows what the sketch got right. Mine was sound on the four systems and on who signs; it was wrong on sources and on who decides.

## Decomposing the workflow

- **Reversibility sets how much a system does alone:** a draft nobody sees until a person approves it can be thrown away, so a system can do it; anything sent, paid, cleared or booked can't be taken back, so a person owns it. Missed: a draft that is easy to throw away still costs trust if it is wrong often. Easy to undo is necessary for automation, not sufficient.
- **Three questions, in order:** if removing the step changes nothing, delete it; if it is hard to undo or needs someone else's sign-off, it stays human; otherwise automate it, as code where fixed rules do the job and as an AI agent only where it needs judgement. If a person signs off, the step is human even when the system could draft it. Missed: "the system could do it" assumes a tool exists. Two of my Automate marks failed for that reason alone, which the scoring brief exposed and the cold review confirmed.
- **Score the Automate steps on five questions,** low to high, where high always means more worth building. Missed: the scores can tie. Four of my steps scored five highs, so the choice came from the sponsor's bar, not the grid.


| Question | Low | High |
|---|---|---|
| How often | A few times a year | Weekly or more |
| What it costs today | Minutes | Days, or real money |
| How easily a wrong result is fixed | Can't be fixed | Caught before it matters |
| Can you read the data | No access | Already allowed |
| Who would use it | Nobody named | A named person |

## Agreeing success

- **Two sets of past cases, kept apart:** a development set to build and tune with, and a golden set of real past cases the customer's expert has answered, never used to build and run at the end. A system tested on the cases it was built from only proves it memorised them. Missed: the split is only as good as the labels. If the expert's labels disagree with each other, the golden set measures the labeller as much as the system.
- **The success agreement, on one page:** inputs, output and what it never does, what counts as correct, the golden set and who labels it, the data request with a date, and what passing unlocks: the next stage and nothing more. A new request needs a new agreement. Missed: the agreement is written with one expert. Others who carry the risk, here the sponsor and the owner, still need to see that its pass rule serves their bar.

## What I ran and decided

- **Discovery on Harbor:** I interviewed Priya, then had Claude Code check her account against the systems, the policy and the request email. Two gaps from the interview: she said the board was on the 24th, and both the request and Atlas say 23 October, which I checked in `marlow/cases/harbor-request.md`; and she said part of the money was "for logistics", when the email names the payee, Ortega Freight, and the amount, $600,000. The recording added four more: she told Dana it was "a straight increase" while Ledger shows the Q3 2024 breach flag still open, which blocks an increase under policy line 1; she said "Atlas looks tidy" when it lists a former name and a subsidiary; she was "sure we waived it" when the waiver isn't attached to the facility, so the flag stays open; and last year's memo says the waiver is "on file" when it isn't in Harbor & Co's folder. Missed: my video notes never reached the rebuild prompt. I added them afterwards, drafted by Claude Code from the transcript, so three steps on the map come from that draft rather than from what I watched.
- **What my sketch missed:** it read only the four systems, so it missed the request email, the only record of who the money pays; and it let the system call the file clean, a call that belongs to Priya's signature and Elena's review. Missed: the people's work, which my sketch folded into "Priya fixes the file": moving the waiver out of the former-name folder, chasing Marcus for the subsidiary pack, Lina's call and Dana's committee slot.
- **Marks:** 23 steps. Seven deleted (telling Dana it was a straight increase, Elena asking where the waiver is, Priya's side notes, Elena's correction about clearing reviews, the second read of the email, copying last year's memo, and the Friday re-check), eleven human, five automated, all as code. Missed: deleting Elena's two steps can read as cutting compliance out. The decision itself stays with her in the review step; only the chasing goes.
- **First build: the blocker check (13b).** Before the file reaches compliance, check it against credit policy lines 1 to 3 and the Screen rules, and write every open blocker, where it sits and who clears it, into the staging draft. Four steps tied at five highs; I chose 13b because Dana funds only if all four return reasons reach zero. Missed: the wrong-entity lookup alone is the cleanest build and the clearest lesson for the platform, but it covers one reason in four.
- **Success agreement with Elena:** real past files from the returns sample plus files with no return and a `block`, labelled by her, kept apart from anything I build with, judged file by file. The draft never says the file is ready, never writes "noted" or "accepted", and never sends, clears or books. She needs about two weeks from a written request, so the set is ready by 30 October if I ask today. I added four things she didn't cover: the email gap, misses and false alarms counted per check, per-file timings from Sam's team, and naming Integration as the next stage. Missed: I never asked whether a false alarm counts against the draft, and every addition needs her confirmation.
- **Cold review, and four changes:** GPT-6 and Claude, each as a head of compliance, found the same hole: the related-party check rests on an email no pilot tool reads. Claude also found that the agreement had no set-level pass rule, so 29 good files out of 30 could pass. I made four changes. Steps 1 and 10 became human: Priya records the payee, amount and any director's ownership, and the subsidiary's share of revenue, because no pilot tool reads email or a document's text. The set now passes only with no missed blocker on any file, false alarms reported but not failing. And the golden set must hold at least three files per return reason, plus a former-name filing, a `review`, a `block` and a related-party payment. The blocker check is now code alone. Missed: Claude said a service account "can't be accountable", which conflicts with `marlow/tools.md`; and neither model saw `tools.md` or the desk sample, so their agreement rests on the same two extracts.
- **How it ran:** the Priya and Elena interviews ran in this session, not new ones as the Lab Guide asks. Each persona card says files opened earlier don't count, and neither named anything outside their card. The Lab Guide's export lost the map, the gap, the sketch and the marks, so I saved it as pasted and filled those sections from the session in a second commit. My video notes were missing from the Lab Guide box too, so Claude Code drafted them from the transcript afterwards, at my request, and they are kept as a separate file marked as such.
- **Evidence:** the lab prompts, word for word: [PROMPTS.md](../PROMPTS.md#module-2--workflow-decomposition); the video notes, drafted from the transcript: [ai-replies/0-video-notes.md](ai-replies/0-video-notes.md); the Priya interview: [ai-replies/1-priya-interview.md](ai-replies/1-priya-interview.md); the rebuild: [ai-replies/2-rebuild.md](ai-replies/2-rebuild.md); the brief on the Automate steps: [ai-replies/3-automate-brief.md](ai-replies/3-automate-brief.md); the Elena interview: [ai-replies/4-elena-interview.md](ai-replies/4-elena-interview.md); both cold reviews: [ai-replies/5-cold-review.md](ai-replies/5-cold-review.md).

## What this means for Marlow

- **Harbor carries all four return reasons at once:** the waiver sits under the former name, the subsidiary pack is missing, Screen is at `review` with nobody clearing it, and $600,000 goes to a company a director part-owns. That confirms the Module 1 use case is the right first target. Missed: one file proves the reasons exist together, not how often. The desk sample (14, 9, 6 and 5 on 30 returned files) is still the measure of frequency.
- **The pilot's related-party zero depends on a person:** the draft can't see the email or the footnote, so Priya supplies two facts before the check runs. Dana asked to hear early if the checks the pilot may perform can't reach zero on all four reasons; this belongs in the 20 November checkpoint, not after it. Missed: a person supplying the input moves the error to her. The golden set has to test the check on the facts Priya records, not on a perfect transcription.
- **There is a lesson for the platform:** nine wrong-entity filings on nine relationship managers in the desk sample, and Harbor's waiver in the former-name folder is the same pattern on the live file. `vault.lookup` searches by client id, and the stale folder has none, so the product needs a lookup across former names. Missed: it is still one bank. The letter promises a review of a pattern across files, not a product change.
- **The data request has to go today:** Elena's two weeks put the golden set at 30 October, three weeks before the checkpoint. Per-file timings come from Sam's team by the same date, owner to confirm, to test whether fixing returns can reach 5 days. Missed: a request sent today is also the first thing Sam's team does for the pilot, which is a reason to send it through him.
- **Pitch unknowns:** the related-party record is settled (only the email names the payee, and no system holds who owns it: the 30% ownership reaches the file only through Lina's call and Priya's own notes). Who files to Vault is half settled: wrong-entity filing is a desk pattern, but who may move a file is still open. Screen is settled for the draft (it quotes the status; Elena clears it in Northline). The slice is still Dana's call.
- **Next:** Module 3 designs the system inside Marlow's access: who may move the waiver (5b), whether the pilot may read the request email, what Northline allows on Screen, and the list of checks to bring to Dana.
