# Module 5 · Cold review of the rollout plan and incident note

Prompt 7 in [PROMPTS.md](../../PROMPTS.md#7-review-the-rollout-plan-cold), run on 15 December 2026 in GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with the rollout plan, the incident note, the go-live trace and queue, the engagement letter, the desk sample and the Module 4 proof of concept pasted in. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

*[I ran both chats myself and pasted the replies here, Claude's first; this file follows the usual order, GPT-6 first. Copying joined some lines; the breaks are restored and the words are unchanged. A file name, cold-review-prompt.local.md, followed GPT-6's reply in my paste; it is the prompt file's name, not part of the reply, and is left out.]*

---

## GPT-6

1. Pre-flight gate: reject

The gate is directionally sensible but not sufficient for integrated testing.

* It measures four return reasons but does not establish that the checks are complete or accurate. The underlying POC initially passed only 1/3 cases; after fixing three missing policy limits, 3/3 passed.
* Three cases, one run each, are not evidence of reliability across 15 consecutive real files.
* It tests blocker detection and wording, not factual accuracy against source systems. Harbor passed despite telling Priya to obtain a coverage figure already held in Ledger (2026 Q2: 2.5x).
* It does not test missing/stale vendor responses, wrong-entity matching, or system integration failure.
* The 11-day baseline and 5-day target are not incorporated into the gate.

2. Incident: triage is insufficient

The incident note makes two unsupported claims:

* It says none of the six files represents a real Northline review. The re-draft proves otherwise: Harbor and Copperline had genuine reviews, with case numbers hidden by the outage.
* It says no Stop trigger was met because nothing left the desk. That overlooks six incorrect drafts and Priya working from suspect information. Operational impact is not limited to external transmission.

The triage correctly identifies the feed-version mismatch and restores service, but calling it Fix today understates the control failure.

The proposed change—reporting missing answers as missing rather than review—is necessary but insufficient.

It needs automated feed-health monitoring, timeout/error handling that prevents drafting or signing on unresolved status, and an escalation/stop mechanism. The overnight batch must be tested, not simply observed.

3. Continue beyond 18 December?

NO — not until Sam owns a documented, tested operating model within four pages, including automated monitoring, failure escalation, safe-stop controls and repeatable file processing by two analysts without Priya or the engineer.

The current POC, three passing cases and one-person prompt ownership do not meet the sponsor’s conditions or establish operational independence.

---

## Claude

I'm answering from the review prompt alone (the plan, note, trace, queue, letter, desk figures and proof of concept). I haven't opened the other files in that folder.

1. Pre-flight check: not accepted as written.

* It counts what the draft misses, not what compliance actually sends back, so the system ends up marking its own work.
* It leaves out cycle time, which is half of Dana's funding test: the median has to come down from 11 days to 5 or under.
* It can only be scored from the trace. The trace logged the timeout as `"result": "review"`, so a status the feed never sent looks like a real one. The check can't see the very failure it lists as a trigger.
* It never tests what happens when a source system doesn't answer. It also never tests files from relationship managers other than Priya, or two analysts running a file without her, which is Sam's condition for taking ownership.

2. Incident note.

* "Today adds no return to the pilot count" is wrong by the plan's own rule. Six drafts reported a Screen status the feed never sent, which resets the count. On that basis the triage should have been Stop, not Fix today.
* "NS-4491 was there before the outage" and the v3 cause both rest on Elena's word. Neither the trace nor the queue shows them.
* "Every Screen call waited 30 seconds" rests on a single trace.
* The note doesn't mention that the drafting prompt changed on Friday at 14:12, after the benchmark.
* The one change isn't enough to stop a repeat:
   * it changes only how Screen is labelled, and the trace still logs "review"
   * nothing alerts anyone when the unattended overnight batch fails
   * it doesn't cover timeouts from Atlas, Ledger or Vault
   * its owner, the engineer, leaves on Friday

3. Continue past 18 December? No.

On the schedule, 18 December falls at the end of week 10, so hypercare and the wider rollout would run with no owner.

The one change I'd need first: before 18 December, every call to a source system fails closed. If a system doesn't answer, the trace records "no answer", no draft is produced and Sam's team gets an alert. That rule goes in the four-page handover, with Sam as the named owner.
