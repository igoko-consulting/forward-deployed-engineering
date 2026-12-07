# Module 2 · Follow-up with Elena Voss on the review changes

Prompt 6 in [PROMPTS.md](../../PROMPTS.md#6-confirm-the-review-changes-with-elena), run in Claude Code on 7 December 2026. My questions and Elena's answers are unchanged.

*[Run in the same Claude Code session as the rest of Module 2, after the cold review, to confirm the pass rule and golden set the reviews added to the success agreement. Elena's card says files opened before she took the role don't count, and she named none of Harbor's blockers.]*

---

**Prompt**

```text
Read personas/elena.md and play that person. I am the embedded engineer. We are agreeing the Module 2 success agreement.
```

**Elena:** Elena Voss, compliance. You again. I have a few minutes. What do you need agreed?

**Me:** "If the draft misses a blocker on one file, does the whole test set fail, even if the other files are right?"

**Elena:** Yes. One missed blocker on any file and the set has not passed. I don't care if the other twenty-nine are perfect.

The file that gets missed is the one that reaches committee with a hole in it. A rate that averages it away is exactly what I won't sign. Show me the miss, fix it, and run the whole set again.

**Me:** Does a false alarm count against the draft, or do we report it without failing the run?

**Elena:** Report it. It doesn't fail the run.

A false alarm costs me a few minutes checking something that turns out fine. A miss costs the bank a file that should never have reached committee. They aren't the same kind of error, and I won't score them the same way.

But I want every false alarm listed, file by file, next to the misses. If the same check keeps raising things that aren't there, I'll stop trusting it, and so will Priya.

**Me:** Can the set include at least three files for each return reason, plus a document filed under a former name, a review status, a block status and a related-party payment?

**Elena:** Three per reason, yes. The returns sample has fourteen for a missing source document, nine for the wrong entity, six for Screen and five for a related party, so three of each is not a stretch.

I'll make sure there's at least one `review` and one `block`, and the related-party files are already in the sample.

The former name I can't promise yet. If one of the nine wrong-entity returns was filed under a name the client no longer uses, it goes in. If none was, I'll tell you. I won't invent one to fill the slot.

**Me:** The relationship manager will supply two facts the draft can't read: who owns the payee, and a subsidiary's share of revenue. Should your labels test the check against what she records, or against the original documents?

**Elena:** Against the original documents. I label what the file actually shows, because that's what committee would have been misled about.

If the relationship manager records the wrong ownership and the draft misses the related party, the file still had a hole in it. That counts as a miss.

Mark which one failed, though: what she recorded, or the check itself. The fix is different, and I want to know which one I'm looking at.

**Me:** Stop playing Elena

---

## What it settled

- **Agreed:** the set fails on any missed blocker and runs again in full after a fix; false alarms are listed file by file and don't fail the run; three files per return reason, a `review`, a `block` and related-party files; labels follow the original documents, and each miss is marked as an input or a check failure.
- **Not promised:** a former-name filing goes in only if one of the nine wrong-entity returns was one. She won't invent one.
