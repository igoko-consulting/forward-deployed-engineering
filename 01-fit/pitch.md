# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

Marlow's commercial onboarding desk takes a median 11 days to get a credit file to committee, and compliance sends each file back 2.3 times on average. The returns have four recurring reasons: a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, and an undisclosed related-party use of proceeds (marlow/engagement.md, marlow/desk-sample.md). First use case: check each file for those four before it reaches compliance, starting with Harbor & Co (CL-7781). This is not "AI for credit". Dana pays on these four returns.

## 2. How the work is done today

A relationship manager, Priya on Harbor, builds each file from five systems: Atlas (legal entity and owner), Vault (documents, often in the wrong folder), Screen (sanctions and KYC status, run by the vendor Northline), Ledger (facilities and covenants) and Memo (the paper the committee reads). Elena in compliance reviews the file and returns it, or clears or escalates Screen. After the committee sits, Ruth records the minute, and only then does Sam's team book the facility in Ledger (marlow/README.md, marlow/cast.md).

## 3. A rough system sketch

```mermaid
flowchart TD
    A([New credit file on the desk]) --> B[Read the file: Atlas entity, Vault folders, Screen status, Ledger facility]
    B --> C{Any of the four return reasons?}
    C -- Yes --> D[Draft a gap list for Priya]
    D --> E[Priya fixes the file]
    E --> B
    C -- No --> F[Draft the memo in staging]
    F --> G[Priya checks and signs]
    G --> H[Elena reviews, and only she clears Screen]
    H --> I[Committee decides, Ruth writes the minute]
    I --> J([Sam's team books the facility in Ledger])
    classDef system fill:#e8eefc,stroke:#3b5bdb,color:#111
    classDef person fill:#fdebd9,stroke:#d9480f,color:#111
    class B,C,D,F system
    class E,G,H,I,J person
```

## 4. How we will know it works

Median cycle time, request to committee pack, on 15 consecutive live files: 5 days or under, against 11 today. Compliance returns for the four reasons on those files: zero, on the checks the pilot may run. Before any live file, run the four checks on the 30 returned files in the desk sample and count how many known reasons it catches, labelled by compliance, not by us.

## 5. What we don't know yet

1. Which slice of the desk the pilot covers, and whether 15 consecutive files can close before 18 December.
2. Where in the desk each return starts: who files to Vault, and why nine different RMs file under the wrong entity.
3. Which record shows a related-party use of proceeds, and whether the pilot may read it.
4. What the pilot may check in Screen, a system Northline runs and Marlow doesn't own.

## 6. The ask

From Dana: the pilot slice, the cycle-time definition, and 30 minutes a week until 20 November. From Sam: the two analysts who will run a file without the relationship manager who built the prototype, and where the system must run for him to own it. From compliance: last quarter's returns log with reasons, the policy extract that defines a source document and a related-party disclosure, and someone to label past files as our test set.
