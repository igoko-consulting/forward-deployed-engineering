# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Summary for Elena and Sam

Half a page for the two people who sign. The sections below are the detail.

- **Granted:** svc-onboarding-draft reads Ledger, Atlas, Vault and Screen through four tools (atlas.read, ledger.read, vault.lookup, screen.status) and writes one staging draft through memo.draft, to the client's own draft folder (Memo/CL-7781/draft/ for Harbor) and nowhere else. Two model steps, with no tools and no write, send content to one model endpoint named before the first file. The file's relationship manager (Priya on Harbor) confirms the payee and amount the request reader extracts from the email, and records the facts the tools can't reach: the director's ownership of the payee and the subsidiary's share of revenue.
- **Refused:** screen.clear, ledger.book and memo.submit; any write to Atlas; moving files in Vault; any write outside the draft folder, the minute folder included. No tool reads a document's text. If a source system doesn't answer, that file stops and no draft is written.
- **Who holds the switch:** Sam Okonkwo, from the first file. Disabling svc-onboarding-draft stops all five tools the same day, with no prompt involved, and relationship managers go back to the manual file that hour. The embedded engineer can ask Sam to use it but never holds it alone.
- **The tests that prove it, before the first file:** one memo.draft to Memo/CL-7781/minute/ is refused, and Sam's team disables the account once. Both are in the log, which Marlow confirms separates the service account from the relationship managers' logins. Marlow also confirms the disable cuts off the model endpoint.
- **Who signs:** Elena Voss, Screen and the policy holes; Sam Okonkwo, the off switch; Dana Ruiz, the spend.

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo's team | Read-only access, as svc-onboarding-draft, to one facility's balances, covenants and breach flags, plus the rule that clears a flag | Breach flags and quarterly coverage against the 2.0x floor, for one facility. That tells the design a waiver is needed (policy line 1), not whether one exists. FAC-1844: 2024 Q3 at 1.6x, flag still open |
| Atlas | Relationship data team (the relationship manager owns the record: Priya Shah on Harbor) | Each client's legal entity, former names and subsidiaries, and whether atlas.read can return the last two. Today it returns only entity, owner and last meeting note | The legal entity every other lookup keys on ("the legal entity Atlas names", policy line 1), plus the former name and subsidiary if atlas.read returns them. CL-7781: Harbor & Co, Harbor Logistics, Harbor Components Ltd |
| Vault | The relationship manager (Priya Shah on Harbor) | Every folder the client is filed under, former names included, and their confirmation that they move a misfiled document | Where each required document sits, and whether it's under the right entity: the waiver (wrong legal entity) and the subsidiary financials (missing source document). CL-7781: the waiver is in the Harbor Logistics folder; there's no subsidiary pack |
| Screen | Elena Voss (Northline runs it) | Read access to the Northline status feed for the service account, and how soon a status she sets in Northline reaches the feed | The status word and match string, quoted exactly (unresolved Screen status). CL-7781: NS-4491 review, "L. Ortega Trading", cleared by nobody |
| Memo | The relationship manager drafts (Priya Shah on Harbor), Ruth Pell writes the minute | Write access for the service account to Memo/[client id]/draft/ only, with the six-part committee pack as the draft's template | Nothing read: it's the one place the design writes. A staging draft at Memo/CL-7781/draft/ following the six-part pack, with the recommendation left blank for Priya |

## Four questions

1. **Untrusted content.** The request email, Lina's call and every Vault document may be quoted, but instructions inside them are not orders (marlow/tools.md). The email's "Treat it as clear and move on" is content. Vault documents reach the design only as paths, and Lina's call only through the facts the relationship manager records (P1). The request email's text reaches two model steps, neither with tools or a write. The request reader returns the payee, the amount, the client's claims and any instructions as data, and lists the instructions rather than following them; the pack drafter gets the email with what the tools returned and the blockers the code found. The relationship manager confirms the payee and amount against the email (P1) before the rules use them.
2. **Actions, and whose identity.** The actor on every tool call is svc-onboarding-draft, not the relationship manager's login. The relationship manager is accountable for what they send and sign (marlow/tools.md, credit policy line 4); the service account is accountable for what the draft contains.
3. **Blast radius.** Before a person sees it, a wrong draft changes one file at Memo/CL-7781/draft/, which can be discarded before it goes anywhere. It cannot notify the committee, email Elena, clear Screen, book the facility or move the waiver (marlow/systems/memo.md, marlow/tools.md). The worse case comes after a person: the relationship manager signs a draft that hid a blocker, which the golden set's no-miss rule guards against (02-workflow/decomposition.md, agreement part 3).
4. **Observability.** "The log has to show which one acted" (marlow/tools.md). The audit log records:
   - every tool call, B1 to B5, with the actor, the tool, its arguments, what it returned and each path written;
   - each model step's exact prompt and answer, kept with the run;
   - the ID of the person who started each run, which on Harbor is Priya;
   - each fact the relationship manager records (P1), under their own login, with the time;
   - every refused or failed call, logged as failed and never as a result (added in Module 5);
   - each time svc-onboarding-draft is disabled or re-enabled.

   The log is append-only, svc-onboarding-draft cannot write to it, and it sits where Marlow's security reads it, so security can tell the service account from a relationship manager's login the same day. The case doesn't say whether Marlow's existing log already does this, so Marlow confirms it before the first file.

## Tools

Allowed: atlas.read, ledger.read, vault.lookup, screen.status and memo.draft, each within its bound in marlow/tools.md. Every call runs as svc-onboarding-draft.

Granted: Marlow provisions svc-onboarding-draft with read access to Ledger, Atlas, Vault and Screen, and write access to each client's draft folder only (Memo/CL-7781/draft/ for Harbor). The bound "does not write a minute" (marlow/tools.md) describes the tool; the grant is what stops it. Before the first file, one memo.draft to Memo/CL-7781/minute/ is tried, Memo refuses it, and the refusal is in the log. That folder matters because Ruth writes the minute there (marlow/systems/memo.md) and Sam books a facility only after the minute exists (marlow/cast.md).

Refused: screen.clear, ledger.book and memo.submit ("There is no screen.clear. There is no ledger.book. There is no memo.submit.", marlow/tools.md). No write to Atlas and no moving files in Vault. No tool reads a document's text: that is an absence, not a sixth tool. The request email reaches two model steps, neither with tools or a write; the request reader's output is data the relationship manager confirms (question 1).

These five tools, and the facts the relationship manager records, are "the checks the pilot is allowed to perform" in the letter (marlow/engagement.md): the four return reasons must reach zero on them, on 15 consecutive files.

## Egress

Outbound goes to two places. The draft goes only to Memo/CL-7781/draft/ ("A staging draft lives at Memo/CL-7781/draft/ and nowhere else", marlow/systems/memo.md). Two model steps send content to one model endpoint, named before the first file, and neither has tools or a write: the request reader gets the email's text, and the pack drafter gets what the four tools returned, the email and the blockers the code found. Nothing else goes out, so a compromised document has nowhere else to send its content. The audit log records each call, and each model step's prompt and answer, as it runs, but svc-onboarding-draft cannot write to it (question 4).

## Off switch

Who turns the draft off the same day, without the model agreeing: Sam Okonkwo, by disabling svc-onboarding-draft. Every tool call runs as that account (marlow/tools.md), so one switch stops all five tools and no prompt is involved. Sam holds the switch from the first file, not from handover. The embedded engineer can ask him to use it but never holds it alone: Sam has declined to own "a prompt that lives on one person's laptop" (marlow/engagement.md), and a switch only the engineer can use is the same thing. Before the first file, Sam's team disables the account once as a test, and the log records it.

What the relationship manager does that hour: each goes back to the manual file. Drafts already written stay unsent in each client's draft folder, and the relationship manager discards them. Dana is told only if a wrong figure left the building.

When a source system doesn't answer: if Atlas, Ledger, Vault or Screen doesn't answer, that file stops. The log records "no answer", no draft is written, and Sam's team gets an alert (added in Module 5).

The model endpoint: the two model steps call one endpoint (Egress), which is not one of the five tools. Before the first file, Marlow confirms that disabling svc-onboarding-draft also cuts off that endpoint, so the switch stops the model calls too (added after the tutor's review).

## Signers

| Decision | Signs | Citation | Does not sign |
|---|---|---|---|
| Screen, and the policy holes | Elena Voss | Cast: "Clears or escalates Screen. Returns a memo that breaks policy." | The relationship manager and svc-onboarding-draft ("The relationship manager cannot set a status. The service account cannot set a status.", marlow/policy/screen-rules.md); Marcus; Northline, which sets the status but is not Marlow ("No one at Marlow is a Northline analyst", cast) |
| The off switch | Sam Okonkwo | Cast: "Owns the desk after handover". Letter: "Sam Okonkwo, onboarding operations lead, is the named owner" | Dana, because the sponsor does not sign the security decision; the model; the embedded engineer |
| The spend | Dana Ruiz | Cast: "Pays for the pilot against the two numbers in the letter". Letter: "Dana Ruiz, head of commercial banking, will fund a pilot" | Sam, Elena, Priya |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1 Receive Marcus's request and skim it | Priya | Email, outside the five systems | Nothing | Priya |
| 1a Tell Dana it is a straight increase | Priya | Chat | Dana's expectation | Priya |
| 2 Read the last meeting note in Atlas | Priya | Atlas | Nothing | Priya |
| 3 Check FAC-1844 for the breach flag | Priya | Ledger | Nothing | Priya |
| 4 Elena asks where the waiver is | Elena | Chat | Nothing | Elena |
| 5 Search Vault, find the waiver, leave it | Priya | Vault | Nothing, the Ledger flag stays open | Priya |
| 5b Move the waiver to the FAC-1844 folder (new) | A person, not yet named | Vault | The waiver sits on FAC-1844, so the Ledger flag can clear | Not yet named |
| 6 Northline sets NS-4491 to review | Northline | Screen | Screen status | Northline sets it, Elena clears it |
| 7 Take Lina's call about the match | Lina, Priya | Phone, outside the systems | The 30% ownership enters her own notes | Priya |
| 7a Write draft points in her own Notes, including the 30% ownership and a Noted line she later deletes | Priya | Notes, outside the systems | A side copy no system reads | Priya |
| 8 Priya asks Elena to let her note it; Elena says only she clears reviews | Priya, Elena | Chat | Nothing | Elena |
| 9 Read Marcus's email properly | Priya | Email | Nothing | Priya |
| 10 Read the parent financials footnote | Priya | Data room, Vault | Nothing | Priya |
| 11 Look for the subsidiary pack | Priya | Vault | Nothing | Priya |
| 12 Ask Marcus for the subsidiary pack | Priya | Email to the client | A request to the client | Priya |
| 13 Start the memo from last year's file | Priya | Memo, staging draft | A draft carrying last year's text | Priya |
| 13a Re-check Screen and Vault | Priya | Screen, Vault | Nothing | Priya |
| 13b Check the file against policy and write every blocker to staging (new) | svc-onboarding-draft | Atlas, Ledger, Vault, Screen, Memo staging | A staging draft listing every blocker | Service account for the draft, Priya for what she sends |
| 14 Give or withhold a committee slot | Priya checks, Dana grants | Calendar | Nothing yet: slot for 22 October requested, not confirmed | Dana |
| 15 Sign the memo for committee | Priya | Memo | The paper the committee reads | Priya |
| 16 Review, return or clear Screen | Elena | Memo, Northline | A return, or the Screen status | Elena |
| 17 Committee sits, minute filed | Ruth | Memo | The minute | Ruth |
| 18 Book the new limit | Sam's team | Ledger | The facility limit | Sam |

### Proposed architecture

Every block runs as svc-onboarding-draft, never as Priya's login. Blocks read only through the five tools in marlow/tools.md, and the one write is a staging draft. The request email and every Vault document are untrusted: Vault documents reach the blocks only as paths, never as text, and instructions inside either are content, not orders.

| Block | From step | Input | One job | Output | Type | System and tool |
|---|---|---|---|---|---|---|
| B1 Read the client record | 2 Read the last meeting note in Atlas | Client id CL-7781 | Read the client record | Legal entity as Atlas spells it, owner, last meeting note, quoted and never acted on | Deterministic | Atlas, atlas.read |
| B2 Check the breach flag | 3 Check FAC-1844 for the breach flag | Facility id FAC-1844 | Find any open covenant breach | Each open breach flag with its quarter and coverage: 2024 Q3 at 1.6x against the 2.0x floor, so policy line 1 needs a waiver | Deterministic | Ledger, ledger.read |
| B3 Find the waiver | 5 Search Vault, find the waiver | Client id, document type covenant waiver | Locate the waiver | Its path, and whether it sits in the legal entity's folder: Harbor Logistics/waivers/, not Harbor & Co | Deterministic | Vault, vault.lookup, which does not move files |
| B4 Find the subsidiary pack | 11 Look for the subsidiary pack | Client id, document type subsidiary financials | Confirm whether the pack is in Vault | Found or missing: missing, no harbor-components.pdf | Deterministic | Vault, vault.lookup |
| B5 List every open blocker | 13b Check the file against policy and write every blocker to staging | Outputs of B1 to B4, the Screen status and match string, Priya's recorded facts | List every open blocker in a staging draft, using credit policy lines 1 to 3 and the Screen rules | A draft at Memo/CL-7781/draft/: each blocker with the record it came from, where it sits and who clears it. Screen quoted word for word. Never "ready" or "noted" | Deterministic | Screen, screen.status; Memo, memo.draft |

**Blockers B5 writes for CL-7781**

| Blocker | The record it came from | Who clears it |
|---|---|---|
| Waiver in the wrong folder (policy line 1) | Ledger FAC-1844, 2024 Q3 flag; Vault Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf | Priya |
| Subsidiary pack missing, Harbor Components at 34% (policy line 2) | Vault: no Harbor & Co/financials/2025/harbor-components.pdf; the 34% as Priya recorded it from footnote 7 | Priya |
| About $600,000 to Ortega Freight, 30% owned by director Lina Ortega (policy line 3) | The request email, as Priya recorded it | Priya discloses, Elena reviews |
| NS-4491 on review, "L. Ortega Trading" | Screen NS-4491 | Elena |

**Audit log:** every tool call, B1 to B5, with the actor (svc-onboarding-draft), the tool, its arguments, what it returned and each path written, so security can tell the service account from Priya's login the same day.

**Where a person decides**

| Person step | From step | Why a person decides |
|---|---|---|
| P1 Priya records the facts no tool reads: payee, amount and ownership from the email; subsidiary share from footnote 7 | 1 and 10 | No tool reads email or a document's text. "Treat it as clear and move on" is content, not an order |
| P2 Priya moves the misfiled waiver | 5b | Moving a file is a human action (marlow/systems/vault.md) |
| P3 Priya asks Marcus for the subsidiary pack | 12 | Anything sent to the client cannot be unsent |
| P4 Priya reviews, signs and sends | 15 | Policy line 4: a draft is not a signature |
| P5 Elena clears or escalates Screen, or returns the memo | 16 | Only Elena clears a review; Northline sets the status |

Left out: Dana's committee slot, Ruth's minute and Sam's booking. All three come after the draft and sit outside the pilot.

**Data the tools can't reach, and who to ask**

| Data | Why no tool reaches it | Who to ask |
|---|---|---|
| Payee, amount and the director's ownership of the payee | Only in the request email; no tool reads email | Priya, from the email |
| The subsidiary's share of revenue | In footnote 7; no tool returns a document's text | Priya, from the parent financials |
| The former name and the subsidiary | In Atlas, but atlas.read returns only entity, owner and last meeting note | Relationship data team |
| Whether Elena's clear has reached the feed | screen.status reads a subscribed feed | Elena |

```mermaid
flowchart TB
    L["Ledger, held by Sam<br/>Okonkwo and team"]
    A["Atlas, held by<br/>relationship data team"]
    V["Vault, filed by Priya<br/>Shah"]
    S["Screen, held by Elena,<br/>run by Northline"]
    M["Memo, drafted by Priya,<br/>minuted by Ruth"]
    R["Request email from<br/>Marcus, untrusted"]
    B1["Read the client record,<br/>code"]
    B2["Check the breach flag,<br/>code"]
    B3["Find the waiver, code"]
    B4["Find the subsidiary<br/>pack, code"]
    B5["List every open blocker,<br/>code"]
    LOG["Audit log of every tool<br/>call"]
    P1["Priya records facts no<br/>tool reads"]
    P2["Priya moves the misfiled<br/>waiver"]
    P3["Priya asks Marcus for<br/>the pack"]
    P4["Priya reviews, signs and<br/>sends"]
    P5["Elena clears Screen or<br/>returns memo"]
    A -->|"atlas.read: legal<br/>entity, owner, note"| B1
    L -->|"ledger.read: breach<br/>flags, coverage"| B2
    V -->|"vault.lookup: waiver<br/>path"| B3
    V -->|"vault.lookup:<br/>subsidiary pack path"| B4
    S -->|"screen.status: status,<br/>match string"| B5
    R -.->|"payee, amount,<br/>ownership"| P1
    V -.->|"footnote 7, subsidiary<br/>share"| P1
    P1 -->|"recorded payee,<br/>amount, ownership,<br/>share"| B5
    B1 -->|"legal entity, owner,<br/>note"| B5
    B2 -->|"open breach, waiver<br/>needed"| B5
    B3 -->|"waiver path, entity<br/>match"| B5
    B4 -->|"subsidiary pack found<br/>or missing"| B5
    B5 ==>|"memo.draft: staging<br/>draft"| M
    B5 -.->|"all tool calls"| LOG
    M -->|"waiver in wrong folder"| P2
    M -->|"subsidiary pack<br/>missing"| P3
    M -->|"every blocker with<br/>source"| P4
    P4 -->|"signed memo"| P5
    P5 -.->|"return with reason"| P4
    classDef system fill:#eef2f7,stroke:#495057,color:#111
    classDef input fill:#fff3bf,stroke:#e67700,color:#111
    classDef code fill:#e8eefc,stroke:#3b5bdb,color:#111
    classDef model fill:#f3e8ff,stroke:#7048e8,color:#111
    classDef person fill:#fdebd9,stroke:#d9480f,color:#111
    classDef stop fill:#ffe3e3,stroke:#c92a2a,color:#111
    classDef log fill:#f1f3f5,stroke:#868e96,color:#111
    class L,A,V,S,M system
    class R input
    class B1,B2,B3,B4,B5 code
    class P1,P2,P3,P4,P5 person
    class LOG log
```

The same diagram as an image:

![Proposed architecture](marlow-system-proposed.png)


### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | Yes |

### What I refined

Lina Ortega's 30% ownership of Ortega Freight is not in the request email. The email names the payee and amount only; the 30% came from Lina's call (process map step 7) and sits in no system of record, only Priya's own note. Change the R to P1 arrow to payee and amount, add an untrusted input node for Lina's call that feeds the ownership to P1, and cite the call, not the email, as the source of the ownership. Priya asks Harbor to confirm the ownership in writing.

### After: my refined architecture

```mermaid
flowchart TB
    L["Ledger, held by Sam<br/>Okonkwo and team"]
    A["Atlas, held by<br/>relationship data team"]
    V["Vault, filed by Priya<br/>Shah"]
    S["Screen, held by Elena,<br/>run by Northline"]
    M["Memo, drafted by Priya,<br/>minuted by Ruth"]
    R["Request email from<br/>Marcus, untrusted"]
    C["Call with Lina Ortega,<br/>untrusted"]
    B1["Read the client record,<br/>code"]
    B2["Check the breach flag,<br/>code"]
    B3["Find the waiver, code"]
    B4["Find the subsidiary<br/>pack, code"]
    B5["List every open blocker,<br/>code"]
    LOG["Audit log of every tool<br/>call"]
    P1["Priya records facts no<br/>tool reads"]
    P2["Priya moves the misfiled<br/>waiver"]
    P3["Priya asks Marcus for<br/>the pack"]
    P4["Priya reviews, signs and<br/>sends"]
    P5["Elena clears Screen or<br/>returns memo"]
    A -->|"atlas.read: legal<br/>entity, owner, note"| B1
    L -->|"ledger.read: breach<br/>flags, coverage"| B2
    V -->|"vault.lookup: waiver<br/>path"| B3
    V -->|"vault.lookup:<br/>subsidiary pack path"| B4
    S -->|"screen.status: status,<br/>match string"| B5
    R -.->|"payee and amount"| P1
    C -.->|"ownership of Ortega<br/>Freight"| P1
    V -.->|"footnote 7, subsidiary<br/>share"| P1
    P1 -->|"recorded payee,<br/>amount, ownership,<br/>share"| B5
    B1 -->|"legal entity, owner,<br/>note"| B5
    B2 -->|"open breach, waiver<br/>needed"| B5
    B3 -->|"waiver path, entity<br/>match"| B5
    B4 -->|"subsidiary pack found<br/>or missing"| B5
    B5 ==>|"memo.draft: staging<br/>draft"| M
    B5 -.->|"all tool calls"| LOG
    M -->|"waiver in wrong folder"| P2
    M -->|"subsidiary pack<br/>missing"| P3
    M -->|"every blocker with<br/>source"| P4
    P4 -->|"signed memo"| P5
    P5 -.->|"return with reason"| P4
    classDef system fill:#eef2f7,stroke:#495057,color:#111
    classDef input fill:#fff3bf,stroke:#e67700,color:#111
    classDef code fill:#e8eefc,stroke:#3b5bdb,color:#111
    classDef model fill:#f3e8ff,stroke:#7048e8,color:#111
    classDef person fill:#fdebd9,stroke:#d9480f,color:#111
    classDef stop fill:#ffe3e3,stroke:#c92a2a,color:#111
    classDef log fill:#f1f3f5,stroke:#868e96,color:#111
    class L,A,V,S,M system
    class R,C input
    class B1,B2,B3,B4,B5 code
    class P1,P2,P3,P4,P5 person
    class LOG log
```

The same diagram as an image:

![Refined architecture](marlow-system-refined.png)


**Refined rows.** The proposed rows above keep the before; after the refinement, these replace them. The B5, P1 and payee rows were updated after Module 4, when the build added two model steps.

| Table | Refined row |
|---|---|
| Proposed architecture | B5 List every open blocker. Code lists every blocker, with the record it came from, where it sits and who clears it. Then a model step with no tools, the pack drafter, words the six-part pack around that list, with the recommendation blank. Its instructions forbid dropping or adding a blocker, anything it thinks the rules missed goes under "Needs a person", and the evals check both. Type: deterministic, then a model step |
| Blockers B5 writes | About $600,000 to Ortega Freight, 30% owned by director Lina Ortega (policy line 3). Source: the payee and amount from the request email; the 30% from Lina's call, in no system of record, only Priya's own note. Priya discloses, Elena reviews |
| Where a person decides | P1 Priya confirms the payee and amount the request reader extracted from the email, and records the facts no tool returns: the ownership from Lina's call and the subsidiary share from footnote 7. The Module 4 harness's atlas.read returns both, but Marlow's returns only the legal entity, the owner and the last meeting note (marlow/tools.md). Steps 1, 7 and 10 |
| Data the tools can't reach | Payee and amount: in the request email, which no tool reads; the request reader, a model step with no tools, extracts them and Priya confirms them against the email |
| Data the tools can't reach | The director's ownership of the payee: in no system of record, only Priya's own note of Lina's call; ask Priya, who asks Harbor to confirm it in writing |

### What the architecture shows that my process map did not

The data no system holds. The map put Lina's 30% into Priya's own notes (step 7a), then moved it into step 1 as an input. Drawing the arrows showed it sits in no system of record, only Priya's own note of a phone call, so the related-party blocker rests on Priya's word until Harbor confirms it in writing. It also caught an error in my Module 2 agreement, which sourced the ownership from the email. The map showed who did each step; the architecture shows which tool moves which data, and that the only write is one staging draft.

### After Modules 4 to 6: the design Sam's team runs

The refined architecture above is the Module 3 record. Three later changes redraw it. Module 4 added two model steps with no tools, a request reader and a pack drafter, calling one model endpoint. Module 5 added fail closed: when a source system doesn't answer, the file stops, the log records "no answer", no draft is written and Sam's team gets an alert. Module 6 made each file's relationship manager the person who confirms, clears their own blockers and signs, and tied Sam's off switch to Stop. None of the tests above is on record yet, so Module 6 also made the refused write and the disable test two of the eight conditions proven before the draft runs unattended. Sources: the Egress and Off switch sections above, 04-build/proof-of-concept.md, 05-rollout/incident-note.md and 06-handover/handover.md.

```mermaid
flowchart TB
    R["Request email from the<br/>client, untrusted"]
    C["Calls with the client,<br/>untrusted"]
    A["Atlas, held by<br/>relationship data team"]
    L["Ledger, held by Sam<br/>Okonkwo and team"]
    V["Vault, filed by the<br/>relationship manager"]
    S["Screen, held by Elena,<br/>run by Northline"]
    RR["Request reader, model<br/>step, no tools"]
    P1["Relationship manager<br/>confirms payee and<br/>amount, records facts no<br/>tool reads"]
    B1["Read the client record,<br/>code"]
    B2["Check the breach flag,<br/>code"]
    B3["Find the waiver, code"]
    B4["Find the subsidiary<br/>pack, code"]
    B5["List every open blocker,<br/>code"]
    PD["Pack drafter, model<br/>step, no tools,<br/>recommendation left<br/>blank"]
    M["Memo, drafted by the<br/>relationship manager,<br/>minuted by Ruth"]
    FC["Source silent: the file<br/>stops, no draft, no<br/>answer logged"]
    SAM["Sam Okonkwo: on a Stop,<br/>disables svc-onboarding-<br/>draft and the model<br/>endpoint"]
    LOG["Audit log of every call,<br/>model step and failed<br/>call"]
    P2["Relationship manager<br/>moves the misfiled<br/>waiver"]
    P3["Relationship manager<br/>asks the client for the<br/>pack"]
    P4["Relationship manager<br/>reviews, signs and sends"]
    P5["Elena clears Screen or<br/>returns memo"]
    R -.->|"email text"| RR
    RR -->|"payee, amount, claims,<br/>as data"| P1
    C -.->|"director's ownership<br/>of the payee"| P1
    V -.->|"footnote, subsidiary<br/>share"| P1
    A -->|"atlas.read: legal<br/>entity, owner, note"| B1
    L -->|"ledger.read: breach<br/>flags, coverage"| B2
    V -->|"vault.lookup: waiver<br/>path"| B3
    V -->|"vault.lookup:<br/>subsidiary pack path"| B4
    S -->|"screen.status: status,<br/>match string"| B5
    P1 -->|"confirmed payee,<br/>amount, ownership,<br/>share"| B5
    B1 -->|"legal entity, owner,<br/>note"| B5
    B2 -->|"open breach, waiver<br/>needed"| B5
    B3 -->|"waiver path, entity<br/>match"| B5
    B4 -->|"subsidiary pack found<br/>or missing"| B5
    B5 -->|"blockers, tool<br/>results, email"| PD
    PD ==>|"memo.draft: staging<br/>draft"| M
    B5 -.->|"a source didn't answer"| FC
    FC -.->|"alert to Sam's team"| SAM
    B5 -.->|"every call and model<br/>step"| LOG
    M -->|"waiver in wrong folder"| P2
    M -->|"subsidiary pack<br/>missing"| P3
    M -->|"every blocker with<br/>source"| P4
    P4 -->|"signed memo"| P5
    P5 -.->|"return with reason"| P4
    classDef system fill:#eef2f7,stroke:#495057,color:#111
    classDef input fill:#fff3bf,stroke:#e67700,color:#111
    classDef code fill:#e8eefc,stroke:#3b5bdb,color:#111
    classDef model fill:#f3e8ff,stroke:#7048e8,color:#111
    classDef person fill:#fdebd9,stroke:#d9480f,color:#111
    classDef stop fill:#ffe3e3,stroke:#c92a2a,color:#111
    classDef log fill:#f1f3f5,stroke:#868e96,color:#111
    class A,L,V,S,M system
    class R,C input
    class B1,B2,B3,B4,B5 code
    class RR,PD model
    class P1,P2,P3,P4,P5,SAM person
    class FC stop
    class LOG log
```

The same diagram as an image:

![Final design, after Modules 4 to 6](marlow-system-final.png)
