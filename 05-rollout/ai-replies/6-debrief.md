# Module 5 · The debrief

Prompt 6 in [PROMPTS.md](../../PROMPTS.md#6-debrief), run in Claude Code on 15 December 2026, in this repo. The reply is unchanged.

*[The three questions are the class debrief's, typed as I had them. Link paths are adjusted to work from this folder; the words are unchanged.]*

---

**Prompt**

```text
for the debrief, provide answers for :

1, Was this our fault, their fault, or both?
2, What would have caught it at 00:02 instead of 09:30?
3, Who handles this after 18 December?
```

**Reply**

## 1. Was this our fault, their fault, or both?

- **Recommended (85%): both, and the part that did the harm was ours.**
  - **Their part:** Northline moved the feed to v3 at midnight on Sunday, and the pilot was still calling the old one. Nobody has said whether Marlow IT was warned, so don't claim either way.
  - **Our part:** the system turned no answer into "review, case: none". An outage became six false holds. If it had said "no answer", the same outage would have cost Priya a few minutes, not her morning.
  - **Also ours:** nothing alerted anyone at 00:02, and neither the evals nor the pre-flight check tested a feed that goes quiet.
- **Alternative: "ours".** It's a strong answer in a forward deployed engineering class, because you own what your system writes, whatever its inputs do. It leaves out the fact that Marlow had to fix the feed connection.
- **Alternative: "theirs".** Weak. Feeds change, and a system that invents a status when one does is the real fault.

## 2. What would have caught it at 00:02 instead of 09:30?

- **Recommended (85%): an alert on the trace.** The first Screen call in a batch that times out stops the batch and messages the owner.
  - **Why:** the evidence already existed at 00:02. The raw log recorded `"ms": 30000`, no answer, on the very first call. Nothing read it.
- **Alternative: a test call before every batch.** One Screen call on a known client first, and no drafting unless it answers. It's the canary you used at 10:55, run before each batch instead of after a fix. It's earlier and cleaner than the alert, but it's one more step to build and hand over.
- **Not this:** writing "no answer" instead of review, the change in your incident note. It makes the drafts honest, but nobody reads drafts at 00:02. You'd still find out at 09:10, just faster and with no false holds.
- **Missed:** a notice from Northline or Marlow IT before the v3 move would have prevented the outage rather than caught it. That needs another team to commit, so ask for it, but don't rely on it.

## 3. Who handles this after 18 December?

- **Recommended (85%): Sam Okonkwo, with the steps written into the handover pack.**
  - **Sam's analysts:** they get the alert and run the canary.
  - **Marlow IT:** they repoint the feed, because they run Marlow's connections to its vendors.
  - **Elena:** she confirms each file's real Screen status, but she doesn't own the fix.
  - **Why Sam:** the letter names him as owner, and after 18 December the desk keeps only what was handed over ([engagement.md:8](../../marlow/engagement.md), [engagement.md:17](../../marlow/engagement.md)).
- **Alternative: Marlow IT.** They own the connection, but not what the drafts say, and nobody on the desk would know to call them without a written procedure.
- **Alternative: Priya.** She spotted it, but she uses the system and doesn't own it. Sam has already refused to own anything that depends on one person.
- **Missed, the real risk:** Sam only becomes owner if the handover fits on four pages and two analysts can run a file without the person who built it. If Module 6 misses that test, nobody owns this after 18 December. The pattern also hit six files, which brings in the letter's platform clause ([engagement.md:19](../../marlow/engagement.md)): how to handle a vendor that goes quiet should go to the platform team as a general pattern, not stay a fix on this desk.
