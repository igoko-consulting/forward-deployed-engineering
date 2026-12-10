# Module 4 · Cold review of the proof of concept

Prompt 8 in [PROMPTS.md](../../PROMPTS.md#8-review-the-proof-of-concept-cold), run on 10 December 2026 in GPT-6 (Temporary Chat), then Claude Opus 5.5 (incognito chat), with the proof of concept, the memo prompt, the eval grid, the step 06 Harbor draft, both policies, the four system records and the request email pasted in. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

*[I ran both chats myself and pasted the replies here. Copying joined some paragraphs to the lists above them; the breaks are restored and the words are unchanged.]*

---

## GPT-6

1. Results I would not accept as evidence

* 3/3 PASS is insufficient. One run per synthetic case, with no evidence of repeatability or performance across 15 consecutive live files.
* Expected answers lack independence. The engineer wrote all three. There is no independent validation of the ground truth.
* The evals test structure, not factual accuracy. They check blockers, naming, wording and traceability, but not whether statements agree with the underlying bank records.
* The 32-second runtime is irrelevant to the pilot’s success criteria. It measures model execution, not request-to-committee-pack turnaround.
* The initial FAIL results are useful evidence of defects found, not evidence that the final system is safe.

2. Contradictions in the live draft

* “The only coverage figure in the data is 2024 Q3 at 1.6x.” False. Ledger contains four subsequent quarters, including 2026 Q2 at 2.5x. The draft unnecessarily sends Priya to the client.
* “No current figure is on file.” Also misleading: the latest recorded coverage is 2.5x.
* ”$600,000” presented as an exact amount. The client said “about $600,000”. The draft acknowledges this uncertainty later but presents it as fact in the blocker table.

The evals would catch none of these. They do not test factual consistency against source records or preservation of numerical uncertainty.

One further concern: the waiver is in the wrong Vault folder, but the underlying letter explicitly covers the Q3 breach on FAC-1844 for Harbor & Co. The distinction matters.

3. Next 15 live files

NO.

First change required: implement a source-grounded factuality gate that checks every material statement in the generated memo against the underlying Ledger, Atlas, Vault and Screen records, flagging contradictions and unsupported claims before RM review.

Passing formatting and blocker tests is not evidence that the bank can trust the content.

---

## Claude

Results I wouldn't accept as evidence

* The final grid. It says "Slowest case: 32s", which is the first run's figure, but the write-up says the rerun's slowest case took 36s. Either the committed grid isn't the rerun or one of the two records is wrong. I'd rerun it myself.
* Copperline's first PASS. It passed Blockers while rules 2 and 3 were skipped. That means the check can't tell "the rule ran and found nothing" from "the rule never ran". A skipped rule should fail the case.
* 3 of 3, one run each. The same engineer wrote the expected answers. That's a smoke test, not evidence against a bar of 15 consecutive files. No column measures what the bank is funding: days to pack, or compliance returns.
* The write-up's own diagnosis. It says Ledger holds "four later quarters". It holds three.

Draft sentences the records contradict

* "The only coverage figure in the data is 2024 Q3 at 1.6x… No current figure is on file. Priya Shah to obtain it from the client." Ledger shows 2024 Q4, 2025 Q4 and 2026 Q2 (2.5x), all met. The sentence sends Priya to the client for a figure the bank already has, which costs days against the 5-day target.
* "The data does not show whether the 2024-11-12 waiver covers the 2024 Q3 breach on FAC-1844." Vault records that it does. It's the right letter in the wrong folder. Whether it covers the increase is still a fair question.
* Would the evals catch them? No. Both passed. Every column checks blockers and wording, and none checks a sentence against Ledger, Atlas, Vault or Screen. The engineer spotted the first sentence and missed the second.

Next 15 live files

No.

The change I'd need first is a record-check eval: it fails any sentence that contradicts Ledger, Atlas, Vault or Screen, or calls a fact "missing" when the bank holds it. With it, the harness must pass the model the full covenant table and what the waiver letter says, not just flags and paths.
