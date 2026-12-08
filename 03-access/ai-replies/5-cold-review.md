# Module 3 · Cold review of the access boundary

Prompt 5 in [PROMPTS.md](../../PROMPTS.md#5-review-the-access-boundary-cold), run on 8 December 2026 in GPT-6 (Temporary Chat, Unpersonalized), then Claude Opus 5.5 (incognito chat), with the tool list, the cast, the letter and the access boundary pasted in. The replies are unchanged.

Jump to: [GPT-6](#gpt-6) · [Claude](#claude)

*[GPT-6 ran in a Chrome tab Claude Code drove; the page showed no model name, so the model is the account's default. The clipboard garbled two characters in the boundary's header line ("·" and "’") for GPT-6 only; nothing else changed. claude.ai would not keep a session in that tab, so I ran Claude myself and pasted its reply here. Lists flattened by copying are restored.]*

---

## GPT-6

1. **Tools, verbs and off switch:** No listed tool can send, book, clear or submit. `memo.draft` is the only write and is confined to staging. The dangerous verbs are in the human workflow: Priya sends/signs, Elena clears Screen, Ruth writes the minute, Sam books the facility. None is a pilot tool. However, the off switch is not adequately controlled before handover: the embedded engineer holds it until Sam takes ownership. Disabling `svc-onboarding-draft` must be an immediate, independently executable control, not dependent on the model or an engineer's cooperation.

2. **Auditability:** Not demonstrated sufficiently for same-day attribution. The proposed log distinguishes `svc-onboarding-draft` from Priya conceptually, but it does not establish that the existing logging infrastructure actually records and preserves that distinction. Missing:

   * Unique human identity for Priya's actions, including review, edits, signature and send.
   * Correlation IDs linking tool calls, generated draft versions and subsequent human decisions.
   * Timestamped, tamper-evident records.
   * Attribution of changes to the service account versus human edits.
   * Evidence that the audit trail is accessible to Security without vendor cooperation.

   The document itself acknowledges the unresolved logging question. An assertion that the log records something is not evidence that it does.

3. **Would I authorize it this week?**

   **NO — not until Marlow demonstrates an independently tested kill switch, controlled by Sam or Security from day one, and a tamper-evident audit trail attributing both service-account and human actions.**

---

## Claude

1. Send, book, clear, and the off switch

* None of the five tools sends, books or clears. Every verb that does (move, ask Marcus, sign, send, clear Screen, minute, book) sits with a named person. That is right.
* The gap is that the bounds are requests, not grants. Every row in "Who holds what" is something "I would ask them for". The limit on `memo.draft` writes to `Memo/<client>/draft/` exists on paper only. If the account can write anywhere else in Memo, it could create something that looks like Ruth's minute, and Sam books once a minute exists. That makes it an indirect route to booking.
* P1 is how Priya's recorded facts reach B5, but it isn't a tool, so nobody has defined it or logged it.
* Off switch: disabling `svc-onboarding-draft` doesn't need the model to agree, which is good. But until handover the vendor's embedded engineer holds it, not Marlow. It also isn't clear that Sam's team has the access rights to disable the account. And disabling it doesn't remove a draft that has already been written.

2. Can the trace tell the service account from Priya the same day?

* Partly. The log records the service account's calls. Priya's actions are in "Marlow's existing log", which the author leaves open.
* What it's missing:
   * Who started each run (Priya's ID on every call).
   * Who entered the P1 facts, and when.
   * A hash of each draft version, to show what changed between the account's draft and the memo Priya signed.
   * Refused and failed calls.
   * Events that disable or re-enable the account.
   * Where the log is stored, and confirmation that the service account cannot write to it.

3. Run it this week?

* No. The one change I'd need: Marlow's own team sets up the service account before go-live and gives it read-only access plus Memo writes to `/draft/` only. One logged test of a refused write elsewhere would prove it. Sam or security, not the vendor, holds the switch to disable it from the first day.
