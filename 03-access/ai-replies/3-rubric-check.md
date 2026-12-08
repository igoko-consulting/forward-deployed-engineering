# Module 3 · Checking the architecture against the rubric

Prompt 3 in [PROMPTS.md](../../PROMPTS.md#3-check-it-against-the-rubric), run in Claude Code on 8 December 2026, in the same session that proposed the architecture. The reply is unchanged.

*[The Lab Guide puts the whole proposed architecture and its Mermaid code into the prompt. Both are in the "Proposed architecture" section of the [access boundary](../access-boundary.md#proposed-architecture), so the prompt below shows them as placeholders. The same session wrote the architecture and checked it, so this is not a cold read: the cold review comes later, in another model.]*

---

**Prompt**

````text
These steps replace the steps in 03-access/LAB.md. Here is a proposed system architecture:

[the proposed architecture, as saved in the access boundary]

Here is its diagram:

```mermaid
[the Mermaid code, as saved in the access boundary]
```

Answer each check below with Yes or No and one line of reason that quotes the architecture. Say where you are unsure.

1. Includes all five systems: Ledger, Atlas, Vault, Screen and Memo
2. Checks for missing source documents
3. Spots a Vault file under the wrong legal entity
4. Shows the Screen result exactly as it is, and leaves clearing it to Elena
5. Flags money going to a company owned by someone at Harbor, so a person can check it
6. Lists every blocker with the file it came from
7. Every step I marked Automate has a block with one job, an input, an output and a type
8. Every arrow is labelled with the data that moves
9. Uses plain code where a fixed rule works, and AI only where reading or judgment is needed
10. A person decides where an action is hard to undo or belongs to someone else
11. Shows who holds each system
12. Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft
13. Treats the request email and client documents as untrusted input
14. Names data the tools can't reach, and who to ask for it
````

**Reply**

13 of 14 pass cleanly. **Check 5 is a Yes, but my draft got a source wrong**, and that error also touches checks 6 and 14: the email doesn't hold Lina's 30% ownership.

| # | Check | Result | Reason, quoting the architecture | Unsure |
|---|---|---|---|---|
| 1 | All five systems | Yes | Nodes L, A, V, S and M: "Ledger, held by Sam Okonkwo and team" through "Memo, drafted by Priya, minuted by Ruth" | None |
| 2 | Missing source documents | Yes | B4 "Confirm whether the pack is in Vault"; output "missing, no harbor-components.pdf" | It checks only the two documents policy lines 1 and 2 need |
| 3 | Vault file under the wrong entity | Yes | B3 "whether it sits in the legal entity's folder: Harbor Logistics/waivers/, not Harbor & Co" | None |
| 4 | Screen exact, clearing left to Elena | Yes | B5 "Screen quoted word for word. Never 'ready' or 'noted'"; P5 "Elena clears or escalates Screen" | The status is only as fresh as the feed, which is already named as an open ask |
| 5 | Flags money to a Harbor-owned company | Yes | "About $600,000 to Ortega Freight, 30% owned by director Lina Ortega (policy line 3)", then P4 and P5 check it | **The source is wrong.** The email names the payee and amount only. The 30% came from Lina's call (your decomposition, step 7: "The 30% ownership enters her own notes") |
| 6 | Every blocker with the file it came from | Yes | "each blocker with the record it came from", plus the four-row blockers table | The Ortega row cites "The request email", but the ownership half isn't in it |
| 7 | Each Automate step: block with one job, input, output, type | Yes | B1 to B5 map to steps 2, 3, 5, 11 and 13b, and every row has all four | B5's job checks and writes. That's defensible, because step 13b is one step |
| 8 | Every arrow labelled with data | Yes | All 19 arrows carry a label, such as "vault.lookup: waiver path" | Only B5 draws to LOG, though B1 to B4's reads are logged too. The step 02 rule asked for that one arrow |
| 9 | Code for fixed rules, AI only for reading or judgment | Yes | Every block is "Deterministic" and labelled "code". The reading that's needed goes to a person: "P1 Priya records the facts no tool reads" | A reviewer might expect a model step for the email. A person keeps the related-party fact under human eyes |
| 10 | A person decides the hard-to-undo actions | Yes | P2 "Moving a file is a human action"; P3 "cannot be unsent"; P4 "a draft is not a signature"; P5 Elena | P2 names Priya from `marlow/README.md`, but step 5b of your decomposition says "not yet named" |
| 11 | Shows who holds each system | Yes | Every system label names its holder, for example "Vault, filed by Priya Shah" | The Atlas label leaves out that Priya owns the record, as Lab 1 records |
| 12 | Only the five tools; only a staging draft | Yes | Every system-to-block arrow starts with a tool, and the one thick arrow is "memo.draft: staging draft" | The V-to-P1 dotted arrow is Priya reading Vault, not the system |
| 13 | Email and client documents untrusted | Yes | "R[Request email from Marcus, untrusted]"; "Vault documents reach the blocks only as paths, never as text" | Vault's node doesn't say untrusted; only the text does |
| 14 | Names data the tools can't reach, and who to ask | Yes | The "Data the tools can't reach" table: four rows, each with who to ask | The ownership row says "Only in the request email", which is wrong for the 30% |

- **For step 04, fix the ownership source (90%):**
  - the email gives the payee and amount only;
  - the 30% sits in no system or document, only in Lina's call;
  - so ask for it in writing, through Priya. `marlow/README.md` says Priya's notes are not the record.
  - **In the diagram:** relabel R to P1 as "payee and amount", and add an untrusted input node for Lina's call.
- **Optional for step 04 (75%):** add "untrusted" to the Vault label. Check 13 already passes without it.
- **Carried into Module 2:** the success agreement's part 1 makes the same error: "any director's ownership of the payee from the request email". Propose that edit after class, not now.

---

## What it fed

- **The rubric table** in the [access boundary](../access-boundary.md#rubric): I ticked all 14 as Yes.
- **The one refinement:** the ownership's source, which became step 04. The optional Vault label was not taken.
- **Module 2:** the agreement's part 1 now takes the ownership from what the client tells the relationship manager, not from the email. I approved that on 8 December.
