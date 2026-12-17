# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1 Receive Marcus's request and skim it | Priya | Email, outside the five systems | Nothing | Priya |
| 1a Tell Dana it is a straight increase | Priya | Chat | Dana's expectation | Priya |
| 2 Read the last meeting note in Atlas | Priya | Atlas | Nothing | Priya |
| 3 Check FAC-1844 for the breach flag | Priya | Ledger | Nothing | Priya |
| 4 Elena asks where the waiver is | Elena | Chat | Nothing | Elena |
| 5 Search Vault, find the waiver, leave it | Priya | Vault | Nothing, the Ledger flag stays open | Priya |
| 5b Move the waiver to the FAC-1844 folder (new) | Priya | Vault | The waiver sits on FAC-1844, so the Ledger flag can clear | Priya |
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

The same map as a flowchart, coloured by the mark each step gets under Steps. Blue: automate (5). Orange: stays with a person (11). Grey, dashed: delete (7).

```mermaid
flowchart TB
    subgraph R1["Steps 1 to 3"]
    direction LR
    S1["1 Receive Marcus's request<br/>and skim it<br/><i>Priya, email</i>"]
    S1a["1a Tell Dana it is a<br/>straight increase<br/><i>Priya, chat</i>"]
    S2["2 Read the last meeting<br/>note<br/><i>Priya, Atlas</i>"]
    S3["3 Check FAC-1844 for the<br/>breach flag<br/><i>Priya, Ledger</i>"]
    S1 --> S1a --> S2 --> S3
    end
    subgraph R2["Steps 4 to 6"]
    direction LR
    S4["4 Elena asks where the<br/>waiver is<br/><i>Elena, chat</i>"]
    S5["5 Search Vault, find the<br/>waiver, leave it<br/><i>Priya, Vault</i>"]
    S5b["5b Move the waiver to the<br/>FAC-1844 folder (new)<br/><i>Priya, Vault</i>"]
    S6["6 Northline sets NS-4491<br/>to review<br/><i>Northline, Screen</i>"]
    S4 --> S5 --> S5b --> S6
    end
    subgraph R3["Steps 7 to 9"]
    direction LR
    S7["7 Take Lina's call about<br/>the match<br/><i>Lina and Priya, phone</i>"]
    S7a["7a Write draft points in<br/>her own Notes<br/><i>Priya, Notes</i>"]
    S8["8 Priya asks Elena to let<br/>her note it, Elena says<br/>only she clears reviews<br/><i>Priya and Elena, chat</i>"]
    S9["9 Read Marcus's email<br/>properly<br/><i>Priya, email</i>"]
    S7 --> S7a --> S8 --> S9
    end
    subgraph R4["Steps 10 to 13"]
    direction LR
    S10["10 Read the parent<br/>financials footnote<br/><i>Priya, data room and Vault</i>"]
    S11["11 Look for the subsidiary<br/>pack<br/><i>Priya, Vault</i>"]
    S12["12 Ask Marcus for the<br/>subsidiary pack<br/><i>Priya, email to the client</i>"]
    S13["13 Start the memo from<br/>last year's file<br/><i>Priya, Memo staging</i>"]
    S10 --> S11 --> S12 --> S13
    end
    subgraph R5["Steps 13a to 14"]
    direction LR
    S13a["13a Re-check Screen and<br/>Vault<br/><i>Priya, Screen and Vault</i>"]
    S13b["13b Check the file against<br/>policy and write every<br/>blocker to staging (new)<br/><i>svc-onboarding-draft, Atlas, Ledger, Vault, Screen, Memo staging</i>"]
    S14["14 Give or withhold a<br/>committee slot<br/><i>Priya checks, Dana grants</i>"]
    S13a --> S13b --> S14
    end
    subgraph R6["Steps 15 to 18"]
    direction LR
    S15["15 Sign the memo for<br/>committee<br/><i>Priya, Memo</i>"]
    S16["16 Review, return or clear<br/>Screen<br/><i>Elena, Memo and Northline</i>"]
    S17["17 Committee sits, minute<br/>filed<br/><i>Ruth, Memo</i>"]
    S18["18 Book the new limit<br/><i>Sam's team, Ledger</i>"]
    S15 --> S16 --> S17 --> S18
    S16 -.->|return with reason| S15
    end
    R1 --> R2 --> R3 --> R4 --> R5 --> R6
    classDef automate fill:#e8eefc,stroke:#3b5bdb,color:#111
    classDef person fill:#fdebd9,stroke:#d9480f,color:#111
    classDef remove fill:#f1f3f5,stroke:#868e96,color:#495057,stroke-dasharray:4 3
    class S2,S3,S5,S11,S13b automate
    class S1,S5b,S6,S7,S10,S12,S14,S15,S16,S17,S18 person
    class S1a,S4,S7a,S8,S9,S13,S13a remove
    style R1 fill:transparent,stroke:#adb5bd
    style R2 fill:transparent,stroke:#adb5bd
    style R3 fill:transparent,stroke:#adb5bd
    style R4 fill:transparent,stroke:#adb5bd
    style R5 fill:transparent,stroke:#adb5bd
    style R6 fill:transparent,stroke:#adb5bd
```

The same diagram as an image:

![Process map, coloured by mark](marlow-process-diagram.png)


### One gap I checked

marlow/cases/harbor-request.md: "before our board on 23 October". Priya said the 24th. marlow/systems/atlas.md also says 23 October. Real gap.

### What my sketch missed

My sketch read only the four systems, so it missed the request email, the only record of who receives the payment of about $600,000. It also let the system call the file clean, a call that belongs to Priya's signature and Elena's review.

## Steps

| Step | Mark | Why |
|---|---|---|
| 1 Receive Marcus's request and skim it | Human | No pilot tool reads email (tools.md). A request reader, a model step with no tools, extracts the payee and the amount (added in Module 4); Priya reads the email once, fully, confirms both, and records any director's ownership of the payee from Lina's call (step 7), as an input to 13b. Instructions inside it are content, not orders |
| 1a Tell Dana it is a straight increase | Delete | It sets a wrong expectation before any check; the blocker list replaces it |
| 2 Read the last meeting note in Atlas | Automate | Code: atlas.read returns the legal entity, owner and last meeting note; the former name and subsidiary are in Atlas but not in what the tool returns |
| 3 Check FAC-1844 for the breach flag | Automate | Code: ledger.read returns breach flags; policy line 1 is a fixed rule |
| 4 Elena asks where the waiver is | Delete | The blocker list gives the waiver's path before she has to ask |
| 5 Search Vault, find the waiver, leave it | Automate | Code: vault.lookup by client id and document type reports the path and whether the file sits under the right entity |
| 5b Move the waiver to the FAC-1844 folder (new) | Human | Moving the file is a human action (vault.md); Priya does it, because the relationship manager files Vault (marlow/README.md) |
| 6 Northline sets NS-4491 to review | Human | Northline's decision; nobody at Marlow can set a status |
| 7 Take Lina's call about the match | Human | Talking to the client is Priya's job, but the call cannot change the status (screen-rules.md) |
| 7a Write draft points in her own Notes, including the 30% ownership and a Noted line she later deletes | Delete | A side copy; the fact it holds, the ownership, becomes the input Priya records in step 1 |
| 8 Priya asks Elena to let her note it; Elena says only she clears reviews | Delete | Redundant once the draft quotes review and names Elena as the blocker; the clearing itself stays in step 16 |
| 9 Read Marcus's email properly | Delete | A second read that exists only because step 1 was a skim |
| 10 Read the parent financials footnote | Human | No pilot tool returns a document's text (tools.md); Priya records the subsidiary's share of revenue from footnote 7, and 13b applies policy line 2 |
| 11 Look for the subsidiary pack | Automate | Code: vault.lookup by document type |
| 12 Ask Marcus for the subsidiary pack | Human | Anything sent to the client cannot be unsent |
| 13 Start the memo from last year's file | Delete | It carries stale text into the draft |
| 13a Re-check Screen and Vault | Delete | A re-run of 13b does the same check |
| 13b Check the file against policy and write every blocker to staging (new) | Automate | Code: fixed rules on fields the read tools return and the facts Priya confirms or records (steps 1 and 10); a smaller cut than drafting the whole memo; memo.draft writes to staging only |
| 14 Give or withhold a committee slot | Human | Dana's decision |
| 15 Sign the memo for committee | Human | Policy line 4; Priya also signs the blocker list closed |
| 16 Review, return or clear Screen | Human | Elena, in Northline, outside the pilot tools on purpose; she clears Screen and reviews the related-party disclosure |
| 17 Committee sits, minute filed | Human | Only Ruth writes the minute |
| 18 Book the new limit | Human | A write, only after the minute (policy line 5) |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 2 Read the last meeting note in Atlas | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 3 Check FAC-1844 for the breach flag | ✓ | | ✓ | ✓ | ✓ | 4 |
| 5 Search Vault, find the waiver, leave it | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 11 Look for the subsidiary pack | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |
| 13b Check the file against policy and write every blocker to staging (new) | ✓ | ✓ | ✓ | ✓ | ✓ | 5 |

## The step to build first

**13b Check the file against policy and write every blocker to staging (new)**: Before the file reaches compliance, check it against credit policy lines 1 to 3 and the Screen rules, and write every open blocker, where it sits and who clears it, into the staging draft. It covers all four return reasons on every file (118 last quarter), and Dana funds the pilot only if all four reach zero.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

**Success agreement: the blocker check (step 13b)**

Agreed between Elena Voss (compliance) and the embedded engineer, Friday 16 October 2026.

1. **Inputs:** the file's records in Atlas, Ledger, Vault and Screen, read only through the pilot's read tools, plus what the file's relationship manager (Priya on Harbor) confirms or records before the run, because no pilot tool reads the email or a document's text: the payee and amount from the request email, which a request reader with no tools extracts and the relationship manager confirms (added in Module 4); any director's ownership of the payee from what the client tells the relationship manager (on Harbor, Lina's call); and the subsidiary's share of revenue from the parent financials. All are checked against credit policy lines 1 to 3 and the Screen rules.
2. **Output:** a list in the staging draft of every open blocker on the file, where each one sits and who clears it, with the Screen status quoted exactly as Northline set it. The draft never says the file is ready, never writes "noted" or "accepted" about a review, never turns a status into a clear, and never sends, clears or books anything. (Module 4: a pack drafter with no tools words the six-part pack around this list, with the recommendation left blank.)
3. **What counts as correct:** the draft names every blocker on the file, says where each one sits, and quotes the Screen status word for word; a draft that hides one blocker fails that file, however well it reads. The set passes only if no blocker is missed on any file, and after any fix the whole set runs again; every miss and false alarm is listed file by file for each check, and false alarms do not fail the run. Labels follow the original documents, so a miss caused by a fact the relationship manager recorded still counts, marked as an input miss rather than a check miss.
4. **The golden set:** 20 to 30 real past files from the returns sample, at least three for each return reason, plus some files that went through with no return; it includes at least one `review` status, one `block` status and related-party payments. A document filed under a former name goes in if one of the nine wrong-entity returns was one; if none was, Elena says so, none is invented, and the former-name lookup is recorded as untested by the golden set. Elena labels the expected blockers on each file and decides wherever the policy is unclear, and no file used while building is in this set.
5. **The data request:** Elena pulls the files from the returns sample and labels them herself, about two weeks from the written request: sent today, Friday 16 October, the set is ready by Friday 30 October. Sam's team pulls last quarter's per-file timings by the same date (owner to confirm).
6. **What passing unlocks:** the next stage, Integration: connecting to Marlow's systems inside the access they allow, and nothing more. Anything new, such as drafting the recommendation, needs a new agreement.
