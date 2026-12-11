# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Written by me
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: SUBSIDIARY_REVENUE_SHARE = 20, from credit policy line 2: a subsidiary "more than 20% of revenue" needs its financials in Vault. RELATED_PARTY_AMOUNT = 250000 and RELATED_PARTY_OWNERSHIP = 30, from credit policy line 3: a payment "above $250,000" to "a director who owns 30% or more of the payee" is disclosed in its own section.

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## Why

- **harbor**: Blockers: expected but not found: missing-document, related-party; LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
- **kestrel**: Blockers: expected but not found: missing-document; LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.

Slowest case: 32s.

## The one failure you fixed

- Case and eval that failed: harbor, Blockers
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: The harbor run output said "LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP ... Rule 3 was skipped" and "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped". The prompt saved in runs/ listed only two blockers under "Blockers the rules found", although the data held 34% of revenue, "not in Vault" and a 30% director holding.
- The one change you made: Set the three blank policy limits in 04-build/harness/find_blockers.py from marlow/policy/credit-policy.md: SUBSIDIARY_REVENUE_SHARE = 20 (line 2, more than 20% of revenue), RELATED_PARTY_AMOUNT = 250000 (line 3, above $250,000), RELATED_PARTY_OWNERSHIP = 30 (line 3, a director who owns 30% or more). My VS Code save did not take, so Claude Code typed the values I chose, on my instruction.
- What happened when you reran every case: 3 of 3 pass. Harbor and Kestrel Tools moved from FAIL to PASS on Blockers; no other column changed. Copperline stayed PASS: Ivan Delmar owns 25% of the payee, below the 30% line, so no related-party blocker was added. Slowest case 36s.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "The only coverage figure in the data is 2024 Q3 at 1.6x, against a 2.0x floor. No current figure is on file. Priya Shah to obtain it from the client." Marlow's Ledger holds three later quarters, all above the floor (2026 Q2 at 2.5x), so this sends Priya to the client for a figure the bank already has. The harness passed the model only the breach flag, not Ledger's coverage table: a gap in the data, not in the prompt.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 3 of 3 pass, one run per case. I would not trust Harbor yet: every column passes, but the memo tells Priya to ask the client for a current coverage figure that Marlow's Ledger already holds (2026 Q2 at 2.5x), because the harness passes only the breach flag. The evals check the blockers and the wording, not whether each sentence is true against the system of record. One run per case is also far short of Dana's bar of 15 consecutive files.
