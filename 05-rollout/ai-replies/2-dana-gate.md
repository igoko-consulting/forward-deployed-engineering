# Module 5 · Dana's gate and the four parts of the check

Prompt 2 in [PROMPTS.md](../../PROMPTS.md#2-write-the-benchmarks-pre-flight-check), run in Claude Code on 15 December 2026, in this repo. The replies are unchanged.

*[Two replies in one session: the Lab Guide's prompt, then my follow-up asking what to type in the page's four boxes. Link paths are adjusted to work from this folder; the words are unchanged.]*

---

**Prompt**

```text
Read marlow/engagement.md. Quote Dana Ruiz's pilot gate exactly, then list what she counts and the number each one has to reach. Do not change any file.
```

**Reply**

Nothing was changed. The gate is in [marlow/engagement.md:10-13](../../marlow/engagement.md).

**Dana Ruiz's pilot gate, word for word:**

> Dana Ruiz, head of commercial banking, will fund a pilot on one slice of the desk if both of these are true on 15 consecutive files:
>
> - Median cycle time is 5 days or under. The desk median on the last quarter is 11 days.
> - Compliance returns caused by a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, or an undisclosed related-party use of proceeds fall to zero on the checks the pilot is allowed to perform.

**What she counts and the number each must reach:**

| What she counts | Target | Today |
|---|---|---|
| Consecutive files that meet both conditions | 15 in a row | Not stated |
| Median cycle time across those files | 5 days or under | 11 days (desk median, last quarter) |
| Returns for a missing source document | 0 | Not stated |
| Returns for a Vault file under the wrong legal entity | 0 | Not stated |
| Returns for an unresolved Screen status | 0 | Not stated |
| Returns for an undisclosed related-party use of proceeds | 0 | Not stated |

- **Both conditions at once:** each file in the run has to meet the cycle-time condition and the zero-returns condition. If either fails, the 15-file count starts again.
- **The zero only covers the pilot's checks:** a return outside "the checks the pilot is allowed to perform" doesn't count against her gate. So the benchmark has to name those checks.
- **Gaps in the letter:** it doesn't define cycle time, and it gives no current figure for the four return reasons. The repo's terms take cycle time as request to committee pack, from `marlow/desk-sample.md`. I haven't opened that file because the prompt limited me to the letter.

---

**Follow-up**

```text
what should I type in
The measure
The Level
The number of cases
The stop rule?
```

**Reply**

For each field there's a recommendation first, then the alternatives. The quoted text is wording you could type in.

## The measure

- **Recommended (85%): the return reasons the draft misses.** Type: *"the number of the four return reasons the draft misses on each file (missing source document, Vault file under the wrong legal entity, unresolved Screen status, undisclosed related-party use of proceeds), on the checks the pilot is allowed to perform"*.
  - **Why:** the lab says the benchmark can only count what your evals check. The Blockers column is the only eval that matches a line of Dana's gate ([results.md](../../04-build/evals/results.md)).
- **Alternative: also count median cycle time.** The evals can't measure it. They time one draft (36 seconds at the slowest), not days from request to committee pack ([desk-sample.md:6](../../marlow/desk-sample.md)).
  - **Missed:** cycle time doesn't disappear. It moves to the pilot and is measured on live files.
- **Alternative: count every eval column.** You can count it, but six of the seven columns aren't in Dana's gate.

## The level

- **Recommended (90%): "0".** Her gate says the returns "fall to zero" ([engagement.md:13](../../marlow/engagement.md)). Your Module 2 notes picked the blocker check because she funds the pilot only if all four reasons reach zero.
- **Alternative: a tolerance, such as 1 miss in 15.** Nothing in the case says Dana agreed to anything looser.

## The number of cases

- **Recommended (80%): "15 consecutive real files, none of the three I tuned on; any miss resets the count".**
  - **Why:** 15 is Dana's own number. Harbor, Kestrel Tools and Copperline don't count, because you changed the policy limits until they passed. Your three runs, one each, are a fifth of her bar.
- **Alternative: 15 in a row, then keep going until each reason has come up at least twice.** This answers the lab's note that rare errors need more cases. Related-party use of proceeds showed up in only 5 of 30 returned files ([desk-sample.md:17](../../marlow/desk-sample.md)). So 15 files may hold just two or three of them, and a zero on so few proves little.
  - **Missed:** it asks for more than Dana did.

## The stop rule

- **Recommended (80%): a list of the three worst outputs.** Type: *"any draft that states a fact Ledger, Atlas, Vault or Screen contradicts, shows a Screen review or block as clear, or fills in the recommendation"*.
  - **Why:** the first is the Harbor coverage sentence, which your evals can't catch ([proof-of-concept.md:48](../../04-build/proof-of-concept.md)). The second is the costliest of the four reasons. The third means the draft is making a decision that a person should sign.
  - **What lifted it from 70%:** the lab's hint asks you to list the worst outputs. Your eval grid already treats the Screen quoted, Not "ready" and Rec. blank columns as must-pass.
- **Alternative: the Harbor error alone,** *"any draft that states a fact the system of record contradicts"*. It's the closest link to Module 4, but a missed Screen status would then only reset the count, not stop the rollout.
- **Alternative: a policy rule that gets skipped,** like rules 2 and 3 on your first run. The harness flagged those with LIMIT NOT SET, so it fits better as a check before each run than as a stop rule.

**With the recommended answers, the sentence reads:** "Move to integrated testing when the number of the four return reasons the draft misses on each file reaches 0 on 15 consecutive real files, none of the three I tuned on, and any draft that states a fact Ledger, Atlas, Vault or Screen contradicts, shows a Screen review or block as clear, or fills in the recommendation has not been triggered." The stop rule makes the sentence long. Once you've picked, you could shorten the stop rule to *"a draft states a false fact, clears a Screen review or block, or fills in the recommendation"*.
