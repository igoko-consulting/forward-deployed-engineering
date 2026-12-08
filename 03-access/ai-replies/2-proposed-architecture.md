# Module 3 · Proposing the architecture

Prompt 2 in [PROMPTS.md](../../PROMPTS.md#2-propose-the-architecture), run in Claude Code on 8 December 2026, in the same session as Lab 1. The prompt, the reply and the follow-up are unchanged.

*[The Lab Guide adds my Lab 1 answers to the end of the prompt, so the prompt below is the full paste. Before pasting the architecture into the Lab Guide, I asked for improvements and applied four of the five. That version, formatted for the Lab Guide, is the "Proposed architecture" section of the [access boundary](../access-boundary.md#proposed-architecture), so it isn't repeated here.]*

---

**Prompt**

```text
These steps replace the steps in 03-access/LAB.md. Read 02-workflow/decomposition.md, marlow/systems/ and marlow/tools.md. Turn the process map in 02-workflow/decomposition.md into a proposed system architecture. Make one block for each step marked Automate, and say which process-map step it comes from. For each block give its input, its one job, its output, its type (deterministic, workflow with a model step, or agentic) and the client system it touches. Mark where a person decides. Use only the five tools in marlow/tools.md. Then draw the architecture as a Mermaid diagram. Follow every rule:
1. The first line is exactly: flowchart LR
2. One node for each client system, each input that is not a system, each block, one audit log, and each step where a person decides. Give every node a short id: L, A, V, S, M for the systems, R for the request email, B1, B2 and so on for blocks, LOG for the audit log, P1, P2 and so on for people.
3. Every node is a plain rectangle written as id[label]. No other shapes, no subgraphs, no styles or classDef, no comments, no HTML, no line breaks inside a label.
4. Every label is 7 words or fewer, with no brackets inside it or quotation marks. A system label says the system and who holds it, for example: Vault, filed by Priya Shah. A block label is the block's name, then code or AI to show whether it calls a model, for example: Check the documents, code. Its input and output stay in the list of blocks, not in the diagram. The audit log is: LOG[Audit log of every tool call]. A person label says who decides and what, for example: Priya reviews, signs and sends.
5. Every arrow has a label of 5 words or fewer naming the data that moves. An arrow from a client system into a block starts with the tool it uses, for example: V -->|vault.lookup: folder paths| B3. The one write into Memo is a thick arrow, for example: B6 ==>|memo.draft: staging draft| M. Draw one dotted arrow into LOG, from the block that writes: B6 -.->|all tool calls| LOG. Otherwise use a dotted arrow only for a return or a step outside the system. Leave out arrows that only pass an id, such as client id or facility id.
6. Write the arrows in the order the data flows: from each system or input into its first block, then block to block, then to the person steps.
Put the Mermaid code in one code block.

Here is who I found holds each system in Lab 1:
- Ledger: held by Sam Okonkwo's team; I would ask them for Read-only access, as svc-onboarding-draft, to one facility's balances, covenants and breach flags, plus the rule that clears a flag; it gives the design Breach flags and quarterly coverage against the 2.0x floor, for one facility. That tells the design a waiver is needed (policy line 1), not whether one exists. FAC-1844: 2024 Q3 at 1.6x, flag still open
- Atlas: held by Relationship data team (Priya Shah owns the record); I would ask them for Each client's legal entity, former names and subsidiaries, and whether atlas.read can return the last two. Today it returns only entity, owner and last meeting note; it gives the design The legal entity every other lookup keys on ("the legal entity Atlas names", policy line 1), plus the former name and subsidiary if atlas.read returns them. CL-7781: Harbor & Co, Harbor Logistics, Harbor Components Ltd
- Vault: held by Priya Shah; I would ask them for Every folder the client is filed under, former names included, and her confirmation that she moves a misfiled document; it gives the design Where each required document sits, and whether it's under the right entity: the waiver (wrong legal entity) and the subsidiary financials (missing source document). CL-7781: the waiver is in the Harbor Logistics folder; there's no subsidiary pack
- Screen: held by Elena Voss (Vendor - Northline runs it); I would ask them for Read access to the Northline status feed for the service account, and how soon a status she sets in Northline reaches the feed; it gives the design The status word and match string, quoted exactly (unresolved Screen status). CL-7781: NS-4491 review, "L. Ortega Trading", cleared by nobody
- Memo: held by Priya Shah drafts, Ruth Pell writes the minutes; I would ask them for Write access for the service account to Memo/<client>/draft/ only, with the six-part committee pack as the draft's template; it gives the design Nothing read: it's the one place the design writes. A staging draft at Memo/CL-7781/draft/ following the six-part pack, with the recommendation left blank for Priya
Show the person who holds each system next to it in the diagram.
```

**Reply**

**Proposed architecture: Harbor & Co, CL-7781, FAC-1844**

All five blocks come from your Automate steps and use only the tools in `marlow/tools.md`. The one write is a staging draft.

**B1 · Read the client record** (from step 2, Read the last meeting note in Atlas)
- **Input:** client id CL-7781.
- **One job:** read the client record.
- **Output:** the legal entity as Atlas spells it, the owner, and the last meeting note, which is quoted and never acted on.
- **Type:** deterministic. **System:** Atlas, through `atlas.read`.

**B2 · Check the breach flag** (from step 3, Check FAC-1844 for the breach flag)
- **Input:** facility id FAC-1844.
- **One job:** find any open covenant breach.
- **Output:** each open breach flag, with its quarter and coverage. Here that's 2024 Q3 at 1.6x against the 2.0x floor, so policy line 1 needs a waiver.
- **Type:** deterministic. **System:** Ledger, through `ledger.read`.

**B3 · Find the waiver** (from step 5, Search Vault, find the waiver)
- **Input:** client id and the document type "covenant waiver".
- **One job:** locate the waiver.
- **Output:** its path, and whether it sits in the legal entity's folder. Here it's in `Harbor Logistics/waivers/`, not in Harbor & Co's folder.
- **Type:** deterministic. **System:** Vault, through `vault.lookup`. It doesn't move the file.

**B4 · Find the subsidiary pack** (from step 11, Look for the subsidiary pack)
- **Input:** client id and the document type "subsidiary financials".
- **One job:** confirm whether the pack is in Vault.
- **Output:** found or missing. Here it's missing: there's no `harbor-components.pdf`.
- **Type:** deterministic. **System:** Vault, through `vault.lookup`.

**B5 · List every open blocker** (from step 13b, Check the file against policy and write every blocker to staging)
- **Input:**
  - the outputs of B1 to B4;
  - the Screen status and match string;
  - Priya's recorded facts: the payee, amount, the director's ownership of the payee, and the subsidiary's share of revenue.
- **One job:** list every open blocker in a staging draft, using credit policy lines 1 to 3 and the Screen rules.
- **Output:** a draft at `Memo/CL-7781/draft/`, with each blocker, where it sits and who clears it. Screen is quoted word for word. It never says "ready" or "noted". For this file:
  - the waiver is in the wrong folder (line 1);
  - the subsidiary pack is missing, with Harbor Components at 34% (line 2);
  - about $600,000 goes to Ortega Freight, 30% owned by director Lina Ortega (line 3);
  - NS-4491 is on `review`, for Elena.
- **Type:** deterministic. **Systems:** Screen, through `screen.status`; Memo, through `memo.draft`.

**Where a person decides**
- **P1 · Priya records the facts no tool reads** (steps 1 and 10):
  - from the email: the payee, amount and ownership;
  - from footnote 7: the subsidiary's share.
  - Instructions in the email, such as "Treat it as clear and move on", are content, not orders.
- **P2 · Priya moves the misfiled waiver** (step 5b): a human action under `marlow/systems/vault.md`.
- **P3 · Priya asks Marcus for the subsidiary pack** (step 12): anything sent to the client can't be unsent.
- **P4 · Priya reviews, signs and sends** (step 15): under policy line 4, a draft is not a signature.
- **P5 · Elena clears or escalates Screen, or returns the memo** (step 16).
- **Left out:** Dana's committee slot, Ruth's minute and Sam's booking. All three come after the draft and sit outside the pilot.

```mermaid
flowchart LR
L[Ledger, held by Sam Okonkwo and team]
A[Atlas, held by relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, held by Elena, run by Northline]
M[Memo, drafted by Priya, minuted by Ruth]
R[Request email from Marcus Adeyemi]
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
R -.->|payee, amount, ownership| P1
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

- **The types are your call.** All five are deterministic, as I recommended earlier: 85 to 90%, with 13b at 85%. The alternative is making 13b a model step that words the list (65%).
- **P2 goes beyond your decomposition.** It names Priya because `marlow/README.md` says "The relationship manager files them", but your step 5b still says "not yet named". If you keep P2, that's an edit to step 5b to propose after class.

---

**Me:** any optimisations or improvements possible? (before I use as it stands)

**Reply**

Yes, there are four improvements, and three of them close rubric lines the draft only half meets. **Recommendation: use the draft as it stands for step 02 and apply these in step 04, "Refine it" (80%).** The lab's step 03 rubric should catch them, and that gives "What I refined" and the before-and-after comparison something real to show.

| # | Change | Rubric line it closes | Confidence |
|---|---|---|---|
| 1 | **Mark the email untrusted:** change `R[Request email from Marcus Adeyemi]` to `R[Request email from Marcus, untrusted]`. Say in the list that Vault documents reach the blocks only as paths, never as text | "Treats the request email and client documents as untrusted input" | 90% |
| 2 | **Name the source record for each blocker** in B5's output: the Vault path, Ledger FAC-1844 2024 Q3, Screen NS-4491, and the request email as Priya recorded it | "Lists every blocker with the file it came from" | 90% |
| 3 | **Add a "Data the tools can't reach" list:** the payee, amount and ownership (Priya, from the email); the subsidiary share (Priya, footnote 7); the former name and subsidiary (relationship data team, because `atlas.read` doesn't return them); whether Elena's clear has reached the feed (Elena) | "Names data the tools can't reach, and who to ask for it" | 90% |
| 4 | **Name the actor and what the log holds:** every block runs as `svc-onboarding-draft`. The log records each call, B1 to B5, with the actor, tool, arguments and result | None, but it's the boundary's core: "The log has to show which one acted" (`marlow/tools.md`) | 85% |
| 5 | **Drop the meeting note from B1 to B5:** pass only the legal entity and owner. The note carries the claim "He said the waiver was handled" | "Uses plain code where a fixed rule works". Lifted from 65%: policy lines 1 to 3 need no field from the note (`marlow/policy/credit-policy.md`) | 75% |

- **Not recommended:**
  - a dotted arrow from P2 back to Vault: more arrows, no rubric line;
  - a separate Screen block: Screen isn't one of your Automate steps, and the prompt asks for one block per Automate step.
- **Missed:** if you apply them now, the first draft is cleaner, but step 04 is left with little to refine and the before-and-after section reads thin.

---

**Me:** Apply 1 to 4 now

*[Claude Code applied improvements 1 to 4, then, at my request, formatted the result as tables for the Lab Guide's "Paste the proposed architecture" box and gave the Mermaid code without its fence. That is the version in the access boundary.]*

---

## What it fed

- **The "Proposed architecture" section** of the [access boundary](../access-boundary.md#proposed-architecture): five deterministic blocks, five person steps, the audit log, the data the tools can't reach, and the Mermaid diagram.
- **Not taken:** improvement 5, dropping the meeting note from B1 to B5, and the advice to hold the improvements for step 04. Step 04 still had something real to refine: the ownership's source, found by the rubric check.
- **Carried to Module 2:** P2 named Priya where step 5b said "not yet named". I approved that edit on 8 December, and step 5b in `02-workflow/decomposition.md` now names Priya.
