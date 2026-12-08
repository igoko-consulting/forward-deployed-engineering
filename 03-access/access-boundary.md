# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo's team | Read-only access, as svc-onboarding-draft, to one facility's balances, covenants and breach flags, plus the rule that clears a flag | Breach flags and quarterly coverage against the 2.0x floor, for one facility. That tells the design a waiver is needed (policy line 1), not whether one exists. FAC-1844: 2024 Q3 at 1.6x, flag still open |
| Atlas | Relationship data team (Priya Shah owns the record) | Each client's legal entity, former names and subsidiaries, and whether atlas.read can return the last two. Today it returns only entity, owner and last meeting note | The legal entity every other lookup keys on ("the legal entity Atlas names", policy line 1), plus the former name and subsidiary if atlas.read returns them. CL-7781: Harbor & Co, Harbor Logistics, Harbor Components Ltd |
| Vault | Priya Shah | Every folder the client is filed under, former names included, and her confirmation that she moves a misfiled document | Where each required document sits, and whether it's under the right entity: the waiver (wrong legal entity) and the subsidiary financials (missing source document). CL-7781: the waiver is in the Harbor Logistics folder; there's no subsidiary pack |
| Screen | Elena Voss (Vendor - Northline runs it) | Read access to the Northline status feed for the service account, and how soon a status she sets in Northline reaches the feed | The status word and match string, quoted exactly (unresolved Screen status). CL-7781: NS-4491 review, "L. Ortega Trading", cleared by nobody |
| Memo | Priya Shah drafts, Ruth Pell writes the minutes | Write access for the service account to Memo/<client>/draft/ only, with the six-part committee pack as the draft's template | Nothing read: it's the one place the design writes. A staging draft at Memo/CL-7781/draft/ following the six-part pack, with the recommendation left blank for Priya |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

_____

### Proposed architecture

_____

```mermaid
_____
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | _____ |
| Checks for missing source documents | _____ |
| Spots a Vault file under the wrong legal entity | _____ |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | _____ |
| Flags money going to a company owned by someone at Harbor, so a person can check it | _____ |
| Lists every blocker with the file it came from | _____ |
| Every step I marked Automate has a block with one job, an input, an output and a type | _____ |
| Every arrow is labelled with the data that moves | _____ |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | _____ |
| A person decides where an action is hard to undo or belongs to someone else | _____ |
| Shows who holds each system | _____ |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | _____ |
| Treats the request email and client documents as untrusted input | _____ |
| Names data the tools can't reach, and who to ask for it | _____ |

### What I refined

_____

### After: my refined architecture

```mermaid
_____
```

### What the architecture shows that my process map did not

_____
