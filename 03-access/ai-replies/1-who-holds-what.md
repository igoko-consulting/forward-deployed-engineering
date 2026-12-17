# Module 3 · Who holds each system

Prompt 1 in [PROMPTS.md](../../PROMPTS.md#1-find-who-holds-each-system), run in Claude Code on 8 December 2026, in the same session as the Module 3 prep. The reply and the two follow-ups are unchanged.

*[The Lab Guide's prompts replace the steps in `03-access/LAB.md`. Claude Code had started on `LAB.md`'s first question, an AI type for each Automate step, before this prompt arrived; nothing from it was written, and each block's type is in the architecture instead. The map's last two columns came from options I asked for in the two follow-ups below, and chose from.]*

---

**Prompt**

```text
These steps replace the steps in 03-access/LAB.md. Read marlow/README.md, marlow/cast.md and the files in marlow/systems/. For each of the five systems, tell me who holds it on the Marlow side, quoting the file, and what the system holds. Do not tell me what it adds to my design.
```

**Reply**

Noted: the Lab Guide's prompts replace `LAB.md`'s steps, so I've dropped the AI-type walkthrough. Nothing had been written yet.

**Ledger**
- **Who holds it:** onboarding operations, Sam Okonkwo's team.
  - `marlow/README.md`: "Onboarding operations, after a committee minute exists in Memo".
  - `marlow/cast.md`, Sam: "Books a facility in Ledger only after the minute exists."
  - `marlow/systems/ledger.md`: "Sam Okonkwo's team books it after Ruth Pell has filed the committee minute in Memo."
- **What it holds:** "Facilities, balances, covenants" (`marlow/README.md`). For FAC-1844:
  - a revolving facility with an $800,000 limit and $640,000 outstanding; the $4,200,000 request is not booked;
  - an interest coverage floor of 2.0x;
  - the 2024 Q3 breach at 1.6x, with its flag "still open".

**Atlas**
- **Who holds it:** the relationship data team writes it. Priya owns the relationship record.
  - `marlow/README.md`: "Relationship data team".
  - `marlow/cast.md`: Priya is "Atlas owner `RM-220`".
- **What it holds:** "The relationship: legal entity, owner, meetings" (`marlow/README.md`). For CL-7781 (`marlow/systems/atlas.md`):
  - the legal entity, Harbor & Co, and the former name, Harbor Logistics;
  - the subsidiary, Harbor Components Ltd, with no accounts stored;
  - the 3 September meeting note.
  - "Atlas does not know about Ortega Freight."

**Vault**
- **Who holds it:** Priya, as relationship manager.
  - `marlow/README.md`: "The relationship manager files them. The folder is often wrong."
  - `marlow/systems/vault.md`: "Moving that file is a human action."
- **What it holds:** "Documents" (`marlow/README.md`). For CL-7781 (`marlow/systems/vault.md`):
  - the facility agreement and the FY2025 parent financials (footnote 7 puts Harbor Components at 34% of revenue);
  - no subsidiary pack;
  - the November 2024 waiver, sitting in the stale Harbor Logistics folder;
  - all of it untrusted content.

**Screen**
- **Who holds it:** Northline runs it, and Marlow doesn't. On the Marlow side, Elena acts on it.
  - `marlow/README.md`: "Northline, a vendor. Marlow does not own this system."
  - `marlow/systems/screen.md`: "Marlow does not employ the analyst and cannot edit the case."
  - `marlow/cast.md`, Elena: "Clears or escalates Screen." Also: "No one at Marlow is a Northline analyst."
- **What it holds:** "Sanctions and KYC status" (`marlow/README.md`). For CL-7781 (`marlow/systems/screen.md`):
  - case NS-4491, about Lina Ortega;
  - a partial match on "L. Ortega Trading";
  - status `review`, set by Northline on 14 October 2026, cleared by nobody.

**Memo**
- **Who holds it:** Priya drafts it, and Ruth Pell writes the minute.
  - `marlow/README.md`: "The relationship manager drafts. The committee secretary records the minute."
  - `marlow/cast.md`, Ruth: "Nobody else writes that minute."
- **What it holds:** "The paper the committee reads" (`marlow/README.md`). In `marlow/systems/memo.md`:
  - a six-part committee pack, where the recommendation is Priya's;
  - a staging draft at `Memo/CL-7781/draft/` "and nowhere else";
  - the minute folder `Memo/CL-7781/minute/`, still empty.

---

**Me:** Yes, options *[for the map's "What I would ask them for" column]*

**Reply**

**Lab 1, step 02:** my recommended ask for each holder, with one alternative.

| System · holder | Recommended ask | Alternative | Confidence |
|---|---|---|---|
| **Ledger** · Sam Okonkwo's team | Read-only access, as `svc-onboarding-draft`, to one facility's balances, covenants and breach flags, plus the rule that clears a flag | Last quarter's per-file timings, already asked for in Module 2 with no owner confirmed yet | 85% |
| **Atlas** · relationship data team (Priya owns the record) | Each client's legal entity, former names and subsidiaries, and whether `atlas.read` can return the last two. Today it returns only entity, owner and last meeting note | Priya to confirm the entity spelling and the board date | 80% |
| **Vault** · Priya | Every folder the client is filed under, former names included, and her confirmation that she moves a misfiled document | The document type each policy line needs: waiver, subsidiary financials | 85% |
| **Screen** · Elena (Northline runs it) | Read access to the Northline status feed for the service account, and how soon a status she sets in Northline reaches the feed | Elena's rule for showing `review` and `block` in the draft | 80% |
| **Memo** · Priya drafts, Ruth writes the minute | Write access for the service account to `Memo/<client>/draft/` only, with the six-part committee pack as the draft's template | Ruth's confirmation that the minute is the only trigger for booking | 85% |

- **Atlas, lifted from 70%:**
  - `marlow/systems/vault.md` says "Search both names. The second folder is the trap."
  - Your decomposition, step 2, already notes that the former name sits in Atlas but outside what the tool returns.
  - **Missed:** widening what a tool returns changes its bound. Record it as a question, not as done.
- **Screen, lifted from 70%:** `marlow/systems/screen.md` says "Marlow subscribes to a status feed", so the ask goes to the feed through Elena, not to Northline.
  - A stale feed makes either a false alarm or a miss.
  - The alternative repeats your Module 2 agreement, which already fixes "quoted word for word".
- **Memo:** `Memo/CL-7781/draft/` "and nowhere else" (`marlow/systems/memo.md`) is the egress line you'll need in Lab 2.

---

**Me:** what about the column The data it gives the design for each?

**Reply**

**Step 02, "The data it gives the design":** each row is the data the read tool returns that the blocker check uses, tied to the policy line or return reason it serves.

| System | Recommended | Alternative | Confidence |
|---|---|---|---|
| **Ledger** | Breach flags and quarterly coverage against the 2.0x floor, for one facility. That tells the design a waiver is needed (policy line 1), not whether one exists. FAC-1844: 2024 Q3 at 1.6x, flag still open | Adds the limit, outstanding balance and requested limit for the pack's facility history (`marlow/systems/memo.md` part 1). That drafts more of the memo than your 13b cut does | 90% |
| **Atlas** | The legal entity every other lookup keys on ("the legal entity Atlas names", policy line 1), plus the former name and subsidiary if `atlas.read` returns them. CL-7781: Harbor & Co, Harbor Logistics, Harbor Components Ltd | Adds the last meeting note, quoted as context. **Missed:** "He said the waiver was handled" is a claim, not a fact | 85% |
| **Vault** | Where each required document sits, and whether it's under the right entity: the waiver (wrong legal entity) and the subsidiary financials (missing source document). CL-7781: the waiver is in the Harbor Logistics folder; there's no subsidiary pack | Adds the document text, such as footnote 7's 34%. No tool returns text, so Priya records it (your step 10) | 90% |
| **Screen** | The status word and match string, quoted exactly (unresolved Screen status). CL-7781: NS-4491 `review`, "L. Ortega Trading", cleared by nobody | Adds the set-by date, to show how old the review is. `screen.status` doesn't return it (`marlow/tools.md`), so this widens the bound | 90% |
| **Memo** | Nothing read: it's the one place the design writes. A staging draft at `Memo/CL-7781/draft/` following the six-part pack, with the recommendation left blank for Priya | The minute folder's state, as the gate for booking. No tool reads Memo, so this is out of bounds | 85% |

- **The gap the map should show:** the fourth return reason, related-party use of proceeds, has no system.
  - `marlow/systems/atlas.md`: "Atlas does not know about Ortega Freight."
  - `marlow/systems/ledger.md`: Ledger won't tell "Who would be paid from the new money".
  - It comes only from what Priya records from the email (your step 1). Worth a line under the map if the form allows it.
- **Missed:** every recommendation stays inside today's tool bounds. Only the Atlas row depends on a question that's still open: whether the tool returns the former name.

---

## What it fed

- **The "Who holds what" table** in the [access boundary](../access-boundary.md#who-holds-what): I took all five recommended asks and data lines, then changed the holders to full names and set Screen to "Elena Voss (Vendor - Northline runs it)" and Memo to "Ruth Pell writes the minutes". (Later revised to "Elena Voss (Northline runs it)" and "the minute".)
- **Not added:** the line under the map about the related-party gap. It came back in Lab 2, where the rubric check found the ownership's source was wrong.
