# Module 2 · Cold review of the decomposition

Prompt 5 in [PROMPTS.md](../../PROMPTS.md#5-review-the-decomposition-cold), run on 7 December 2026 in GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with both policy extracts and the decomposition pasted in. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

---

## GPT-6

Compliance review

1. Automate steps that should retain named human accountability

* Step 1 – Read Marcus’s request: Automating extraction is reasonable, but Priya must remain accountable for identifying and verifying the payee and use of proceeds. The email is the only evidence of who receives the $600k. The success agreement explicitly excludes it, leaving a known compliance blind spot.
* Step 10 – Read the parent financials footnote: AI can extract figures and flag potential subsidiary revenue exposure, but Priya should validate the interpretation. Determining whether a subsidiary exceeds the 20% threshold is a material credit-policy judgement, not simply document extraction.
* Step 13b – Blocker assessment: Automating the checks is reasonable, but the system must not become accountable for declaring completeness. Priya owns the submitted memo; Elena owns compliance clearance. The distinction needs to be explicit in the operating model.

2. Would the golden set and pass rule catch a draft hiding one blocker?

Partially.

* The pass rule is good: one missing blocker means that file fails, regardless of overall accuracy.
* File-by-file assessment and separate false-positive/false-negative counts are appropriate.
* However, 20–30 files is a small sample. Coverage across four return reasons does not guarantee sufficient examples of each scenario or combinations of blockers.
* More importantly, the related-party check cannot be validated properly when its primary evidence (the request email) is excluded. A system cannot detect a blocker it cannot see.

The agreement is rigorous about scoring but insufficiently rigorous about input completeness.

3. One change before building

Resolve the related-party evidence gap before starting development.

Include Marcus’s original email in the input scope, together with a reliable way to establish whether the payee is related to a director owning 30% or more.

If that cannot be automated, require Priya to provide and verify structured information before the system runs.

Otherwise, the pilot could achieve a perfect pass rate while systematically missing a compliance return.

My decision: Approve the narrow staging-draft concept, but do not authorise development against the current success agreement. Its biggest weakness is not model accuracy; it is incomplete evidence.

---

## Claude

1. Steps marked Automate that should stay with a named person

* Step 1, reading the request email. The email is the only record of who the $600k pays, so policy line 3 depends on it. The success agreement says no pilot tool reads the email, which means the Automate mark contradicts the build. Priya should own pulling the payee, the amount and the ownership from it, and record them as an input to step 13b.
* Step 13b, who is accountable. The map makes the service account accountable for the draft. A service account can't be accountable for anything. Priya owns the blocker list once she relies on it; the service account only writes it.
* Step 10 is a close call. Deciding from a PDF footnote whether a subsidiary is over 20% of revenue takes judgement. Priya should confirm that result until the golden set shows the extraction works.
* Step 5b is marked Human but still has no named person. Someone should be named before the build starts.

2. Would the golden set and pass rule catch a draft that hides one blocker?

On a single file, yes: one hidden blocker fails that file, and misses are counted for each check. Across the whole set, no:

* No pass threshold is stated, so 29 good files out of 30 could be read as a pass.
* 20–30 files spread across four return reasons may give only two or three files per reason.
* The related-party blocker is caught only if Elena labels from the email. The draft can't see the email, so that miss is built into the design, not an error the model makes.
* The set doesn't have to include a waiver filed under the entity's former name. It doesn't have to include a `review` status either: only a `block` status is required.

3. The one change I'd ask for

Add an explicit pass rule: no missed blockers anywhere in the golden set. False alarms get reported but don't fail the run. Also set a minimum number of files for each return reason, and require related-party, former-name waiver and `review` cases.

Why: Dana funds the pilot only if all four return reasons reach zero, and my biggest risk is a draft that looks clean when it isn't. A pass rule that puts catching every blocker first is the only result I'd sign. Everything else can be tuned during Integration.
