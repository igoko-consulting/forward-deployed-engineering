# Module 1 · Cold review of the pitch

Prompt 3 in [PROMPTS.md](../../PROMPTS.md#3-review-the-pitch-cold), run on 1 December 2026 in GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with the engagement letter and the pitch pasted in. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

---

## GPT-6

1. Three weakest points

* The success measures are not operationally defined. The letter requires ≤5-day median cycle time and zero specified compliance returns across 15 consecutive files. The pitch changes the clock to request-to-committee-pack, which may not match the desk’s 11-day baseline. Define identical start/end timestamps, exclusions and the compliance-return counting rules with Dana before the first file.
* The four checks are asserted, not demonstrated. The 30-file retrospective test measures whether known issues are caught, but not false positives, false negatives or whether the checks can access authoritative data. Establish per-check precision, recall, data provenance and explicit limitations. In particular, identify an authoritative source for related-party use of proceeds and obtain Northline’s permission for Screen access.
* No credible delivery or ownership plan. Five systems, four checks, 15 consecutive live files and a 5-day median are ambitious in a nine-week delivery window. The pitch admits it doesn’t know the pilot boundary, data access or whether the target cohort can finish in time. Define one narrow slice, secure access and name the two analysts before committing. Demonstrate repeatable execution and a four-page handover before 18 December.

2. Decisions requiring named human sign-off

* Screen clearance: Elena alone clears or escalates. The system can flag unresolved status, never resolve or clear it.
* Related-party disclosure: Priya must attest to completeness; Elena owns compliance interpretation and escalation.
* Legal entity and document classification: Priya confirms the correct entity and source-document relevance. The system can flag mismatches, not silently reassign or classify authoritative records.
* Credit memo: Priya reviews and signs. No autonomous drafting-to-approval transition.
* Committee decision: Committee retains approval authority.
* Facility booking: Sam’s team authorises booking following the recorded committee decision. No automated booking.

3. Would I back it?
NO — not yet. The problem is appropriately bounded, but the pitch has not established data access, measurable control effectiveness, a deliverable 15-file cohort or operational ownership after the engineer leaves.

---

## Claude

1. The three weakest points

* Nothing links the four checks to 5 days. The pitch counts returns (2.3 per file) but doesn't time them. Fix: timestamp last quarter's files and show how many of the 11 days are spent reworking returns. If it's fewer than six, the checks alone can't get the median to 5. Define cycle time the same way the 11-day baseline was measured.
* 15 consecutive files may not close before 18 December. The slice is still undecided. Harbor's board meets on 23 October, before the 30-file back-test can finish. Fix: I name the slice and its weekly volume by 16 October. Harbor runs in shadow mode if the back-test isn't done in time.
* Two of the four checks may be out of reach, and no one owns the system after you leave. Screen belongs to Northline, and no one has said where related-party use of proceeds is recorded. A zero on two checks is not the zero I'm paying for. Fix: compliance confirms in writing which checks are in scope before the back-test starts. Sam's two analysts run files from file three onwards. Wrong-entity filing by nine RMs goes to the platform team as a pattern, not a local workaround.

2. Decisions a named person should sign

* C, the "No" branch: the system calls a file clean and starts the memo. Whether Screen status and related-party use of proceeds are clean is a compliance judgement. Elena signs it, or the file isn't clean.
* B, entity match: which legal entity a Vault document belongs to is Priya's call. The system shouldn't re-file it silently.
* E→B loop: the system re-checks Priya's fixes and closes its own gap list. Priya signs the gap list closed.

3. Would I back it?
No: the problem is the right one, but the plan doesn't show how it gets to 5 days or who runs it on 19 December. Bring me the timing breakdown and the slice volume, and I'll fund the back-test.
