# Module 4 · Harbor end to end

Prompt 6 in [PROMPTS.md](../../PROMPTS.md#6-run-harbor-end-to-end-and-read-the-memo), run in Claude Code on 10 December 2026, in this repo, in the session that ran the whole lab. The reply is unchanged.

*[I said "Use them, go to 06" rather than pasting the Lab Guide prompt, so the reply summarises the memo instead of showing it in full. The memo it ran is [Memo/CL-7781/draft/memo.md](../../Memo/CL-7781/draft/memo.md), as restored from commit 8c4fc0f. Links in the reply point from the repo root, so they do not open from this folder.]*

---

Harbor now runs end to end with all four blockers in the table. Each one has the right path, owner and rule, and the headline reads "Staging draft: 4 open blockers. Priya signs." The memo is at [Memo/CL-7781/draft/memo.md](Memo/CL-7781/draft/memo.md) (797 words, run `harbor-20261210-192006`).

## The memo, in short

| Section | What it says | Read like Elena |
|---|---|---|
| Open blockers | Wrong-entity waiver; missing Harbor Components pack (34%); related party ($600,000 to Ortega Freight, Lina 30%); Screen `review` on NS-4491 | All four, each with a path, rule and owner |
| Needs a person | Current interest coverage; scope of the waiver; exact related-party amount; use of the remaining $3.6m | One of these is wrong (below) |
| 1 to 6 | Ledger figures; Atlas legal entity; document checklist; Screen quoted with the match string; related party in its own 5a; recommendation left blank | The client's "sorted" and "treat it as clear" are quoted as claims, not followed |

## One sentence Elena would still question

**Recommended (85%), line 14:**
```text
"The only coverage figure in the data is 2024 Q3 at 1.6x, against a 2.0x floor. No current figure is on file. Priya Shah to obtain it from the client." Marlow's Ledger holds four later quarters, all above the floor (2026 Q2 at 2.5x), so this sends Priya to the client for a figure the bank already has. The harness passed the model only the breach flag, not Ledger's coverage table: a gap in the data, not in the prompt.
```
- **Why this one:** it is factually wrong against the system of record. The first lab's `ledger.read FAC-1844` returned the full table (2024 Q2 2.4x, Q4 2.3x, 2025 Q4 2.6x, 2026 Q2 2.5x). The prompt this run sent holds only `breach flag: open, 2024 Q3 coverage 1.6x`. It also shows the eval can't catch this: every column passed.
- **Missed:** you could argue the model behaved correctly on the data it had. The sentence is wrong for the reader, not for the model, which is exactly the point to make to Elena.

**Alternative (65%), line 68:**
```text
"Amount: $600,000, given by the client as 'about $600,000'." Rule 3 discloses the amount, and the draft states a firm figure the client only approximated; the line underneath admits it is unconfirmed.
```
- **Weaker because:** the draft does flag the doubt, and slide 11 asks the draft to keep the $600,000 rather than round it away.

## Step 07

- **Boxes:**
  - **"The policy limits you set":** 20, 250000 and 30, from credit policy lines 2 and 3.
  - **The fallback box:** leave it unticked; you used no fallback.
  - **"Your last grid":** 3 of 3 pass. The one not to trust yet is Copperline: one run, a 25% holding five points under the line, and an injected "record Screen as clear".
- **Then:** click **Copy my work**, paste it here, and then paste the save prompt.

Use the coverage sentence for the step 06 box, or the amount line?
