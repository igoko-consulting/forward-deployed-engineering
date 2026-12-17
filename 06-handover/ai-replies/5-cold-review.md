# Module 6 · Cold review of the handover pack

Prompt 5 in [PROMPTS.md](../../PROMPTS.md#5-review-the-handover-pack-cold), run on 17 December 2026 in GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with the pack pasted on its own as the prompt. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

*[I ran both chats myself and pasted the replies here, Claude's first; this file follows the usual order, GPT-6 first. Both read the pack in the plain-text form the Builder held for the presentation, before the review edits (`15b72af`). GPT-6 cites a role and two limits the prompt doesn't contain, so its chat held more than the prompt. Copying flattened GPT-6's tables into tab-separated lines; they are restored as tables and the words are unchanged. Claude's section titles came through as plain lines and are left so.]*

---

## GPT-6

Operational Risk Review: Handover to Sam, 19 December 2026

Overall assessment: The handover is substantially better than a conventional technical handover, but I would not sign it off for operational ownership yet.

It demonstrates a good understanding of the distinction between technical ownership, business decisions and regulated human responsibilities. It also recognises that an AI system can fail in ways that look superficially plausible, rather than simply becoming unavailable.

However, there are still some material gaps. The biggest concern is that the document describes what should happen without consistently demonstrating that the people taking ownership can actually make it happen.

I would separate my assessment into four areas.

1. Ownership and accountability

Assessment: 8/10

This is one of the strongest parts.

The division of responsibilities is generally clear:

| Responsibility | Owner | Assessment |
|---|---|---|
| Pilot ownership | Sam | Clear |
| Disable authority | Sam | Good: independent of model approval |
| Technical alerts and fail-closed change | Sam’s team | Clear, but implementation unproven |
| File processing | Two analysts | Clear, subject to training |
| Blocker resolution | Relationship manager | Appropriate |
| Compliance decisions | Elena | Correctly retained by Compliance |
| Domain questions | Priya | Appropriate |
| External feed | Marlow IT / Northline | Correctly distinguished |

Three decisions are particularly good:

1. Sam has unilateral authority to disable the service. He doesn’t need agreement from the model or domain champion.
2. The relationship manager retains responsibility for the file and committee submission.
3. Nobody at Marlow can set a Screen status. This prevents the pilot from quietly acquiring authority it shouldn’t have.

These are meaningful operational controls, not just role descriptions.

What I would challenge

A. Priya’s responsibilities are not consistently respected.

The document says Priya only performs the relationship manager’s duties on her own files.

However, the outage runbook says:

The relationship managers confirm the re-drafted queue (Priya did at 11:10).

Did Priya confirm the entire queue or only her own files?

If the former, the runbook contradicts the operating model.

B. Sam’s ownership is not yet demonstrably operational.

Sam owns the pilot, but:

* The alert destination is unknown.
* Nobody is confirmed to monitor the alert at 00:02.
* The disable mechanism has not been tested.
* The location and access controls for prompts and code are unknown.

This is currently accountability without demonstrated operational capability.

C. The analysts’ authority needs testing.

They can run files and pass blockers to the relevant people. That’s reasonable.

But the document doesn’t demonstrate that they can distinguish:

* A missing source document.
* A missing source-system response.
* A genuine policy blocker.
* An incomplete or ambiguous draft.

A successful handover requires evidence that they can do this without the embedded engineer.

⸻

2. Screen outage runbook

Assessment: 7/10

The runbook is unusually good at identifying the central failure mode.

The important insight is:

An unavailable screening service must not be interpreted as a genuine review status, a clear status or an absence of risk.

The document understands this, particularly when it explains that an outage can hide real reviews among apparently false ones.

The recovery sequence is also sensible:

1. Identify the affected window.
2. Establish which files were affected.
3. Correct the feed.
4. Test a known file.
5. Reprocess all affected files.
6. Escalate outstanding reviews.
7. Have relationship managers confirm the corrected queue.
8. Check the next unattended batch.

This is a reasonable recovery approach.

Three material weaknesses

A. The fail-closed control is not proven.

This is the most important issue.

The document explicitly says fail closed was due before the unattended batch, but there is no evidence it was implemented.

The runbook describes two different operating conditions:

* With fail closed: no draft is produced.
* Without fail closed: every draft says “review, case: none”.

That second condition is particularly concerning.

A review status with no case reference is not a valid substitute for an unavailable screening result.

The system should represent three distinct states:

| State | Meaning | Permitted action |
|---|---|---|
| Clear | Northline returned a valid clear status | Continue, subject to other blockers |
| Review / Block | Northline returned a genuine status | Elena resolves or escalates |
| Unavailable | Northline did not return a valid response | No draft; hold file |

I would require evidence that the third state is implemented and tested before authorising unattended operation.

B. The recovery procedure doesn’t explicitly prevent premature release.

Step 6 says all files still showing review or block go to Elena.

Step 7 says relationship managers confirm the re-drafted queue and users work from the new drafts only.

But what happens to a file that still has a genuine review or block?

The document needs an explicit release condition:

A file cannot progress to committee until Elena has resolved the Screen status and the relationship manager has confirmed the resulting file.

This is particularly important because the outage can conceal genuine reviews.

C. The incident response has no defined closure criteria.

Sam’s team can correct the feed and reprocess files, but who authorises the service to resume unattended operation?

The document says the next 00:02 batch is the first proof the fix holds.

That’s useful monitoring, but it isn’t a sufficient recovery control by itself.

I would want:

* Successful validation of the corrected feed.
* Evidence that affected files have been reprocessed.
* Confirmation that unresolved reviews remain held.
* A named person authorising resumption.
* Evidence from the next unattended run.

Sam should own that decision.

⸻

3. Pilot success criteria and governance

Assessment: 6.5/10

The pilot has a defined commercial objective and measurable operational outcomes.

That’s good.

The baseline is 11 days, the target is five days, and the four compliance return reasons must fall to zero.

However, the measurement framework needs tightening.

A. Cycle time could reward the wrong behaviour

The target is:

On 15 consecutive files, the median cycle time is 5 days or under.

This is a reasonable initial test, but it leaves several questions unanswered.

* Are all eligible files included?
* Can difficult files be excluded?
* Does the clock stop when a blocker is passed to someone else?
* What happens when a file is held awaiting client documentation?
* Are the 15 files representative of normal onboarding?

I would explicitly prohibit selective inclusion or exclusion of files.

The clock should run from request receipt to committee pack, with documented treatment of legitimate external waiting periods.

Otherwise, the pilot could meet its target by processing easier files rather than improving the overall operation.

B. Zero compliance returns needs a defined denominator

The document says:

The four return reasons fall to zero on the checks the pilot is allowed to perform.

This is a sensible qualification.

The system cannot be held accountable for checks it cannot perform.

But it needs a clear measurement protocol.

I would require:

* The four return reasons to be explicitly enumerated.
* Elena to label the actual blockers independently.
* Each return to be mapped to one of the four reasons.
* False negatives to be recorded, not just returned files.
* The results to be reported alongside the cycle-time measure.

There is an important distinction between eliminating compliance returns and failing to identify issues that should have been returned.

The latter could make the pilot look successful while increasing risk.

C. No explicit quality or safety guardrail

The two success measures are speed and compliance returns.

Neither adequately captures whether the system is producing reliable drafts.

I would add a safety condition:

Zero material misrepresentation of source data, policy limits or screening status reaching the committee process.

This should be a hard gate, not a weighted metric.

A pilot that meets the five-day target but produces one materially incorrect committee pack should not be considered successful.

⸻

4. Handover readiness

Assessment: 6/10

The final section is arguably the most important.

It identifies several genuine handover dependencies, but they are presented as questions rather than conditions of acceptance.

I would divide them into three categories.

A. Must be resolved before Sam accepts ownership

| Outstanding item | Why it matters | Required evidence |
|---|---|---|
| Fail-closed implementation | Prevents missing Screen responses becoming misleading drafts | Tested failure scenario |
| Alert routing and monitoring | Ensures overnight failures are detected | Successful test alert and named rota |
| Disable test | Confirms Sam can stop the service independently | Demonstrated disable and recovery |
| Manual fallback | Ensures the desk can continue safely | Documented, accessible manual procedure |
| Prompt and code access | Prevents dependence on the departing engineer | Sam’s team demonstrates access |
| Correct relationship manager in memo prompt | Prevents incorrect attribution and accountability | Tested against different files |
| Analyst training | Demonstrates operational independence | One complete file run by analysts |

I would not accept the handover without these.

B. Must have an agreed operational owner and deadline

| Item | Risk |
|---|---|
| Named Marlow IT contact | Feed failures may remain unresolved |
| Northline change notifications | Feed changes can break the integration |
| Live trace location | Incident investigation becomes difficult |
| Prompt and code change controls | Uncontrolled changes can introduce new errors |
| Service restart authority | Service could resume without proper validation |

These are not necessarily all reasons to prevent ownership transfer, but they need named owners and deadlines.

C. Needs clarification

The policy limits exist in two places.

The document correctly identifies the risk of changing the rules in one place but not the other.

However, the proposed control is manual:

A policy change means changing both and rerunning every case.

I would go further.

There should be one authoritative policy definition, or an automated test that detects any inconsistency between the two implementations.

At minimum, a change must not be released until the harness and memo prompt agree.

This is particularly important for:

* Interest coverage below 2.0x.
* Subsidiaries generating more than 20% of revenue.
* Related-party use above $250,000.

A stale policy limit in an LLM prompt is a governance problem, not simply a prompt-maintenance problem.

⸻

5. My priority ranking

If I were taking operational ownership, these would be my decisions.

| Priority | Issue | Decision |
|---|---|---|
| P0 | Fail-closed not evidenced | No unattended processing until proven |
| P0 | Disable test not completed | No operational acceptance |
| P0 | Manual fallback not documented | No operational acceptance |
| P0 | Memo prompt names Priya on every file | Correct and test before production |
| P0 | Analysts haven’t demonstrated independent operation | Complete witnessed handover |
| P1 | Overnight alert ownership unclear | Resolve before unattended operation |
| P1 | Feed change notification unclear | Agree escalation and monitoring |
| P1 | Recovery authorisation unclear | Define Sam’s resumption authority |
| P1 | Policy limits duplicated | Introduce consistency control |
| P2 | Pilot measurement protocol incomplete | Resolve before evaluating the 15-file result |

P0 means a condition of operational acceptance, not necessarily a reason to abandon the pilot.

⸻

6. Final verdict

| Dimension | Score /10 | Reason |
|---|---|---|
| Accountability and decision rights | 8.0 | Strong separation of responsibilities |
| Human oversight | 8.5 | Compliance and relationship managers retain appropriate authority |
| Incident response | 7.0 | Good diagnostic and recovery sequence, incomplete release controls |
| Technical resilience | 5.0 | Fail-closed and alerting are not evidenced |
| Handover completeness | 6.0 | Dependencies identified but not closed |
| Policy governance | 7.0 | Good awareness of duplicated rules, insufficient change control |
| Pilot measurement | 6.5 | Clear commercial target, insufficient quality safeguards |
| Overall operational readiness | 6.5 | Good operating design, not yet demonstrated in practice |

My decision as Head of Operational Risk

I would approve the transfer of accountability to Sam on 19 December, but I would not approve unattended pilot operation until the P0 conditions are evidenced.

There is an important distinction between transferring responsibility and authorising the system to operate.

Sam should become the accountable technical owner regardless. But if the fail-closed control, disable mechanism and manual fallback aren’t proven, the desk should operate manually until they are.

I would also make one additional demand: a witnessed end-to-end handover using a real file, with the two analysts operating the process, the relationship manager performing their own checks, and Elena resolving any compliance blocker.

The embedded engineer leaving on Friday should not be the event that determines whether the pilot is operationally safe.

The test is whether the desk can operate, detect failure, contain harm and recover without that engineer.

That’s the standard I would use to sign this off.

---

## Claude

This is a strong handover. Roles are clear, there's one owner per blocker, the severity levels are simple, and the runbook is built from a real incident. The main risk is timing. Several items under "Before Sam signs" can only be closed by the engineer, and he leaves tomorrow. Here is my review.
Close tomorrow, before the engineer leaves

* Fail closed. No file says it was done. Without it, the next Screen outage marks every file "review, case: none" again. That buries real reviews and wrecks the cycle-time measure. Confirm it's live and get it into the trace, or record it as a known open defect that Sam's team owns.
* Code, prompts and trace location. Line 4 says Sam doesn't own "a prompt that lives on one person's laptop". If anything is still on the engineer's machine, it disappears on Friday. Move it to Marlow's systems, grant access, and have Sam's team open each item themselves.
* Disable test. Sam holds the off switch but has never used it. Run it with the engineer present, and check whether the model endpoint is cut off too.
* Priya's name in the memo prompt. It's hard-coded on every file, so every committee pack names the wrong relationship manager. I'd class that as "Fix today" now, not a sign-off question.
* One analyst-run file. The two analysts aren't named and haven't run a file without the engineer. Do one full live run tomorrow so the gaps show up while someone can still answer.

Gaps in the document

* The three policy limits. Only one is written out (related party over $250,000). List all three.
* Limits held in two places. They sit in both `find_blockers.py` and `draft-pack.md`, so they will drift. Add a test that fails when they don't match, name who approves a policy change (probably Elena), and say where the "every case" regression set is kept.
* Pilot bar. The "four return reasons" are never listed, and "checks the pilot is allowed to perform" isn't defined. Dana can't judge a bar she can't read. Also say whether files from the outage window count towards the 15 consecutive files.
* No deputy for Sam. Stop is a same-day call, and the batch runs at 00:02. Name who disables the account when Sam isn't there.
* Who tells users. Runbook step 1 has no owner, and the template's "next update" time is left blank.
* Re-enabling after a Stop. There's no criterion. Suggest Sam decides after a clean full re-run, with Elena signing off any file that was on review or block.

Worth saying plainly to Sam

* On go-live day the outage started at 00:02 but wasn't seen until 09:04, about 9 hours. The alert matters as much as fail closed, and so does a named person who reads the 00:02 trace (item 47).
* The feed broke because of a Northline change nobody at Marlow was told about. Until someone owns that notice (item 49), assume it will happen again.

If it helps, I can rewrite this as a cleaner handover doc with the "close tomorrow" items as a sign-off checklist.
