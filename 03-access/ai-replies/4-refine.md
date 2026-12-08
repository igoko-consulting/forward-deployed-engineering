# Module 3 · Refining the architecture

Step 4 in [PROMPTS.md](../../PROMPTS.md#4-refine-it), in Claude Code on 8 December 2026, in the same session as the rubric check. The reply is unchanged.

*[The Lab Guide's step 04 prompt was not run. When I said yes to the fix the rubric check found, Claude Code wrote the notes for the Lab Guide's "What needs to change" box and returned the refined Mermaid from those notes, in one reply. The notes were then typed into the Lab Guide as they stand here.]*

---

**Me:** Yes, fix it *[the ownership's source, from the rubric check]*

**Reply**

**Paste into "What needs to change":**

```text
Lina Ortega's 30% ownership of Ortega Freight is not in the request email. The email names the payee and amount only; the 30% came from Lina's call (process map step 7) and sits in no system or document. Change the R to P1 arrow to payee and amount, add an untrusted input node for Lina's call that feeds the ownership to P1, and cite the call, not the email, as the source of the ownership. Priya asks Harbor to confirm the ownership in writing.
```

**Paste into "Paste the refined Mermaid code":** this is what the step 04 prompt returns for those notes. Paste the step 04 prompt here first if you want the run on record.

```text
flowchart LR
L[Ledger, held by Sam Okonkwo and team]
A[Atlas, held by relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, held by Elena, run by Northline]
M[Memo, drafted by Priya, minuted by Ruth]
R[Request email from Marcus, untrusted]
C[Call with Lina Ortega, untrusted]
B1[Read the client record, code]
B2[Check the breach flag, code]
B3[Find the waiver, code]
B4[Find the subsidiary pack, code]
B5[List every open blocker, code]
LOG[Audit log of every tool call]
P1[Priya records facts no tool reads]
P2[Priya moves the misfiled waiver]
P3[Priya asks Marcus for the pack]
P4[Priya reviews, signs and sends]
P5[Elena clears Screen or returns memo]
A -->|atlas.read: legal entity, owner, note| B1
L -->|ledger.read: breach flags, coverage| B2
V -->|vault.lookup: waiver path| B3
V -->|vault.lookup: subsidiary pack path| B4
S -->|screen.status: status, match string| B5
R -.->|payee and amount| P1
C -.->|ownership of Ortega Freight| P1
V -.->|footnote 7, subsidiary share| P1
P1 -->|recorded payee, amount, ownership, share| B5
B1 -->|legal entity, owner, note| B5
B2 -->|open breach, waiver needed| B5
B3 -->|waiver path, entity match| B5
B4 -->|subsidiary pack found or missing| B5
B5 ==>|memo.draft: staging draft| M
B5 -.->|all tool calls| LOG
M -->|waiver in wrong folder| P2
M -->|subsidiary pack missing| P3
M -->|every blocker with source| P4
P4 -->|signed memo| P5
P5 -.->|return with reason| P4
```

**What changed in the text:** these are the matching rows, if the form or a later step asks for the updated blocks.

| Table | Updated row |
|---|---|
| Blockers | About $600,000 to Ortega Freight, 30% owned by director Lina Ortega (policy line 3) · Payee and amount: the request email. Ownership: Lina's call, as Priya recorded it, in no system or document · Priya discloses, Elena reviews |
| Where a person decides | P1 Priya records the facts no tool reads: payee and amount from the email, ownership from Lina's call, subsidiary share from footnote 7 · Steps 1, 7 and 10 |
| Data the tools can't reach | The director's ownership of the payee · In no system or document, only Lina's call · Priya, asking Harbor to confirm in writing |

- **The diagram changes:** one new node (C), one relabelled arrow (R to P1) and one new dotted arrow (C to P1). Everything else is as it was.
- **Rule check:** "Call with Lina Ortega, untrusted" is 5 words and "ownership of Ortega Freight" is 4. The new arrow is dotted, because the call is a step outside the system.

---

## What it fed

- **"What I refined" and "After: my refined architecture"** in the [access boundary](../access-boundary.md#what-i-refined).
- **The refined rows:** added under the refined diagram on 8 December, so the proposed rows keep the before and the refined rows sit beside the diagram that uses them.
- **"What the architecture shows that my process map did not":** the ownership gap, which I chose over the audit log as the comparison.
