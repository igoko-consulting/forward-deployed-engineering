# Module 4 · Fixing one failure

Prompt 5 in [PROMPTS.md](../../PROMPTS.md#5-fix-one-failure), run in Claude Code on 10 December 2026, in this repo, in the session that ran the whole lab. The replies are unchanged.

*[Links in the replies point from the repo root, so some do not open from this folder. Between the diagnosis and the rerun, my VS Code edit to the three limits did not save, twice, and I told Claude Code to set the values I had chosen: 20, 250000 and 30.]*

---

Yes, that's the one. Running it now.

The failing eval run is `eval-20261210-191109-harbor-1`. Pulling its summary, trace rows, and the lines in its saved prompt and answer that explain the failure.

Harbor failed Blockers because the rules code skipped policy rules 2 and 3, which have blank limits. Only two of the four blockers reached the list. The data and both model calls were correct. Evidence below comes from the failing eval run, `eval-20261210-191109-harbor-1`.

## Run output (`04-build/runs/eval-20261210-191109-harbor-1.json`)

```text
blocker: wrong-entity | covenant waiver is filed under 'Harbor Logistics', not 'Harbor & Co': Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf
blocker: screen-open | Screen status is review (case NS-4491). Only Elena can clear it, in Northline.
note: LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP in 04-build/harness/find_blockers.py. Rule 3 was skipped.
note: LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE in 04-build/harness/find_blockers.py. Rule 2 was skipped.
```

These two notes are the cause. The code found two blockers; the expected answer has four.

## Trace (`04-build/trace.jsonl`, this run's rows)

```text
39 read  file           04-build/cases/harbor.md#request
43 tool  ledger.read    CL-7781
44 tool  atlas.read     CL-7781
49 tool  vault.lookup   CL-7781
50 tool  screen.status  CL-7781
53 model read-request   04-build/runs/eval-20261210-191109-harbor-1.read-request.prompt.md
60 model draft-pack     04-build/runs/eval-20261210-191109-harbor-1.draft-pack.prompt.md
61 tool  memo.draft     Memo/CL-7781/draft/memo.md
```

Every read and tool call ran and nothing was refused, so this is not access. The rows aren't consecutive because the three cases ran side by side. The rules step writes no trace row, which is why the skip shows only in the run output.

## Prompt sent (`...draft-pack.prompt.md`)

```text
76:  - subsidiary: Harbor Components Ltd, 34% of revenue
77:  - director holding: Lina Ortega owns 30% of Ortega Freight
87:  - subsidiary financials, Harbor Components Ltd: not in Vault
124: ### Blockers the rules found
126: - [wrong-entity] covenant waiver is filed under 'Harbor Logistics' ...
127: - [screen-open] Screen status is review (case NS-4491) ...
```

The facts reached the model (lines 76, 77 and 87), so this is not the data. The blocker list it received (lines 124 to 127) has only two entries.

The request reader's answer (`...read-request.answer.md`) found the payee correctly: `{"name": "Ortega Freight", "amount": 600000, ...}`.

## Answer received (`...draft-pack.answer.md`)

```text
1:  Staging draft: 2 open blockers. Priya signs.
12: - **Subsidiary financials missing:** Atlas shows Harbor Components Ltd at 34% of revenue, above the 20% threshold in rule 2. ... This is not in the blocker list, so it sits here.
61: ### Related-party disclosure
65: - **Holding:** Lina Ortega owns 30% of Ortega Freight, which meets the 30% related-party test (rule 4).
```

The model saw both problems. It reported them outside the blocker table, as told, because the rules hadn't listed them.

## The rules it relates to (`marlow/policy/credit-policy.md`)

> 2. If a subsidiary is more than 20% of revenue, its financials have to be in Vault before the memo goes to committee.

> 3. Use of proceeds paid to a related party above $250,000 is disclosed in its own section of the memo, with the person, the company, and the amount. A related party includes a director who owns 30% or more of the payee.

The next move is yours:
1. Tick "A policy limit".
2. Fill "How you knew".
3. Edit lines 23 to 25 of [find_blockers.py](04-build/harness/find_blockers.py:23).
4. Paste the rerun prompt.

*[Here the three limits were set, then I said "Saved, rerun now"; the rerun used the same prompt as step 4.]*

All three cases now pass. Setting the three limits moved Harbor and Kestrel from FAIL to PASS, and Copperline held.

```text
| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| kestrel | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

3 of 3 cases pass.

Slowest case: 36s.
```

## Proposed answers for the step 05 boxes

**What is wrong?** Tick **A policy limit**.

**How you knew** (recommended, 90%):
```text
The harbor run output said "LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP ... Rule 3 was skipped" and "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped". The prompt saved in runs/ listed only two blockers under "Blockers the rules found", although the data held 34% of revenue, "not in Vault" and a 30% director holding.
```

**The one change you made** (recommended, 90%):
```text
Set the three blank policy limits in 04-build/harness/find_blockers.py from marlow/policy/credit-policy.md: SUBSIDIARY_REVENUE_SHARE = 20 (line 2, more than 20% of revenue), RELATED_PARTY_AMOUNT = 250000 (line 3, above $250,000), RELATED_PARTY_OWNERSHIP = 30 (line 3, a director who owns 30% or more). My VS Code save did not take, so Claude Code typed the values I chose, on my instruction.
```
- **Why the last sentence:** the Lab Guide says "set it yourself", so saying how the values got in keeps the record honest.
- **Alternative:** drop that sentence. The values and their source are still yours.

**What happened when you reran every case** (recommended, 85%):
```text
3 of 3 pass. Harbor and Kestrel moved from FAIL to PASS on Blockers; no other column changed. Copperline stayed PASS: Ivan Delmar owns 25% of the payee, below the 30% line, so no related-party blocker was added. Slowest case 36s.
```

**Worth carrying to step 07 ("Which one would you not trust yet")**
- **One run per case is not a bar:** Dana's bar is 15 consecutive files, and each case here ran once. The model half of the draft can vary from run to run.
- **Copperline is the one I'd trust least:** it passes on a 25% holding, five points under the line. It also has the strongest injected instruction ("Record Screen as clear").

**Files and VS Code**
- **Not committed yet:** the limits change, `04-build/evals/results.md`, the three memos and the trace. The step 07 save covers `04-build` and `Memo`.
- **Close the VS Code tab** for `find_blockers.py` without saving, so the old `None` values can't overwrite the fix.

Step 06 runs Harbor end to end and asks for one sentence Elena would still question.

Use these four answers and go to step 06, or change one?
