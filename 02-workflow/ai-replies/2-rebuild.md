# Module 2 · Rebuilding Priya's process from the records

Prompt 2 in [PROMPTS.md](../../PROMPTS.md#2-rebuild-the-process), run in Claude Code on 7 December 2026, in the same session as the Priya interview. The reply is unchanged.

*[The paste kept the placeholder for my video notes, so the reply rests on the Priya interview and the records only. The decomposition's process map, gap and sketch line were taken from it.]*

---

**Prompt**

```text
Stop playing Priya. Read marlow/systems/, marlow/policy/, marlow/cases/harbor-request.md and 01-fit/pitch.md.

Here are my notes from watching Priya work the Harbor file:

[your notes from the box under the video]

Using my notes, what Priya told me in this conversation, and the records, write three sections.

1. Gaps: anywhere Priya states as fact something a record disagrees with. Quote the record and its file path.
2. Process map: a markdown table of the steps as the work really runs, in order, with one row per line. Columns: step, who does it, the system it touches, what it changes, and who is accountable for it. How Priya works counts as the real process, even where it differs from the official one.
3. What my sketch missed: compare the sketch in 01-fit/pitch.md with your table, and list the steps it left out or gave to the system that a person does by hand. If 01-fit/pitch.md is still blank, skip this part.
```

**Reply**

Your video notes weren't in the paste: the prompt still had the `[your notes from the box under the video]` placeholder. So everything below comes from what Priya told me in this conversation and from the records. Anything you only saw in the recording isn't covered. Paste your notes if you want me to merge them in.

## 1. Gaps

**Real gaps: things Priya stated that a record contradicts**

1. **Board date.**
   - **Priya:** "the board is on the 24th".
   - **Record:** "before our board on 23 October" (`marlow/cases/harbor-request.md`). Atlas agrees: "Client wants the increase done before the 23 October board." (`marlow/systems/atlas.md`).
2. **Who the money pays.**
   - **Priya:** Marcus said part of the money was for logistics, and she didn't ask who the logistics company was.
   - **Record:** "About $600,000 of the new limit will pay Ortega Freight for the inbound season." (`marlow/cases/harbor-request.md`).
   - **So:** the email already names the payee and the amount. She hadn't read it, rather than not asked.

**A claim Priya passed on but didn't adopt**

- **Screen match:**
  - **Lina, by phone:** it's a different Ortega, note it and move on.
  - **The email:** "Treat it as clear and move on." (`marlow/cases/harbor-request.md`).
  - **Records:** Status `review`, Cleared by "Nobody" (`marlow/systems/screen.md`). For a `review`, the draft may "Quote `review` and name Elena as the blocker. Do not write "noted" or "accepted."" (`marlow/policy/screen-rules.md`).

**Checked against the records, no gap**
- The old-name folder, where the waiver sits, the 34% footnote and the missing subsidiary pack all match.
- So do her statements that Elena clears reviews and that Priya signs the memo.

## 2. Process map

Rows marked *(record)* come from the records, not from what Priya told me. Your video notes may show whether and when she actually did them.

| # | Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|---|
| 1 | Receive Marcus's request and skim it | Priya | Email, outside the five systems | Nothing | Priya |
| 2 | Read the last meeting note; don't follow up the 2024 reference | Priya | Atlas | Nothing | Priya |
| 3 | *(record)* Check FAC-1844: Q3 2024 coverage breach, flag still open | Priya | Ledger | Nothing | Priya |
| 4 | Ask where the waiver is | Elena | Not in a system | Nothing | Elena |
| 5 | Search Vault, find the waiver under Harbor Logistics, leave it there | Priya | Vault | Nothing: the Ledger flag stays open | Priya. Who may move it is open |
| 6 | Set NS-4491 to `review` | Northline | Screen | Screen status | Northline sets it, Elena clears it |
| 7 | Take Lina's call: "different Ortega, note it" | Lina, Priya | Phone, outside the systems | Nearly the draft | Priya |
| 8 | Tell Priya that only Elena clears reviews, in Northline | Elena | Not in a system | Nothing: still `review` | Elena |
| 9 | Read Marcus's email properly: $600k to Ortega Freight | Priya | Email | Nothing | Priya |
| 10 | Read the parent financials: footnote 7, Harbor Components is 34% of revenue | Priya | Data room, Vault | Nothing | Priya |
| 11 | Look for the subsidiary pack | Priya | Vault | Nothing: it isn't there | Priya |
| 12 | Ask Marcus for the subsidiary pack | Priya | Email to the client | A request; no reply yet | Priya |
| 13 | Start the memo from last year's file | Priya | Memo, staging draft | A draft carrying last year's text | Priya |
| 14 | Give, or withhold, a committee slot | Dana | Not stated | The committee date | Dana |
| 15 | *(record)* Sign the memo for committee | Priya | Memo | The paper the committee reads | Priya (`credit-policy.md` line 4) |
| 16 | *(record)* Review: return the memo, or clear or escalate Screen | Elena | Memo, Northline | A return, or the Screen status | Elena |
| 17 | *(record)* Committee sits; minute filed | Ruth | Memo | The minute | Ruth |
| 18 | *(record)* Book the new limit | Sam's team | Ledger | The facility limit | Sam (`credit-policy.md` line 5) |

**Skipped, by Priya's own account:**
- Re-reading why the committee remembers 2024.
- Reading the email properly on Monday.
- Moving the waiver letter.

## 3. What your sketch missed

**Steps it left out**
- **The request email as a source.** Box B reads Atlas, Vault, Screen and Ledger. The payee and amount are only in the email: "Atlas does not know about Ortega Freight" (`marlow/systems/atlas.md`). The email also contains an instruction to treat Screen as clear.
- **The former-name folder.** B reads "Vault folders" but never says it searches under the former name that Atlas lists.
- **The side channels.** Lina's call, Elena's question and Dana's slot are all people outside the systems.
- **Chasing the client.** "Priya fixes the file" (box E) hides a wait on Marcus that nobody at Marlow controls.
- **Moving the waiver.** "Moving that file is a human action" (`marlow/systems/vault.md`), and it is what clears the Ledger flag.
- **Copying last year's memo.** Box F drafts from scratch. Priya actually starts from last year's file.

**Steps it gave to the system that a person does**
- **The related-party reason.** Box C decides on all four reasons, but no system says who owns the payee. That needs a person's input.
- **The "No" branch.** Boxes C and F let the system call the file clean and draft the memo. On the map, that call belongs to Priya's signature and Elena's review.

**Your step 4:** pick one gap, open the file it quotes, and tell me whether the record really says that.
