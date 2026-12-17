# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the embedded engineer on the Marlow pilot

## What happened, and when

- The cause: Northline moved the Screen feed to v3 at midnight on Sunday, and the pilot was still calling the old feed (Elena, 10:22).
- The effect: from 00:02, every draft showed "review, case: none" instead of saying Screen had not answered. The one trace I read, Kestrel Tools at 09:04, shows the Screen call waiting 30 seconds with no answer.
- How long: from 00:02 until Marlow IT pointed the pilot at v3 at 10:52, about 11 hours. I found where it failed at 10:05 and triaged it as Fix today at 10:07.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Kestrel Tools' Screen call times out, the one trace I read.
- 09:30 Priya reports that every draft says Screen review.
- 10:05 Found where it fails: the Screen call gets no answer, since midnight.
- 10:07 Triage call: Fix today.
- 10:10 Holding message to Priya.
- 10:17 Messaged Elena with the evidence.
- 10:22 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 10:52 Marlow IT points the pilot at the v3 feed.
- 10:55 Re-drafted Kestrel Tools on its own as a test: Screen clear.
- 11:03 Re-drafted every file from the outage window (six files).
- 11:10 Priya confirms the re-drafted queue.

## What we first thought

I think the Screen feed from Northline is failing, since every draft from 00:02 onwards says 'review, case: none' and Kestrel Tools' trace shows the Screen step waited 30 seconds with no answer, because the system writes review when it gets no answer, so none of the six is a real Northline review.

The cause was right, but two of the six turned out to be real reviews: see Who it affected.

## Triage

Fix today. Why: Priya caught a wrong output and Screen is returning nothing, but no draft has left the desk and the system only read and drafted, so no Stop trigger is met.

## Who it affected

- Six files, all showing "review, case: none":
  - Drafted at 00:02: Albury Tooling (CL-6610) and Fenmore Dairy (CL-6633).
  - Drafted at 09:04: Kestrel Tools (CL-5120), Harbor & Co (CL-7781), Copperline Foods (CL-7045) and Ridgeway Print (CL-6702).
- People: Priya worked from suspect drafts from 09:10 to 11:10. Every draft named Elena as the blocker.
- What did not happen: no draft left the desk. Priya held the 09:04 Kestrel Tools draft and warned the committee it might be late. No false status reached the committee or a client, and no file was shown as clear when it wasn't.
- Two of the six, Harbor & Co and Copperline Foods, were real reviews. The outage hid their case numbers, not their status.
- No file went to compliance or committee with a false status, so today adds no return to Dana's count of compliance returns.

## What we did and what happens next

- The fix: Elena traced the cause and called Marlow IT, who pointed the pilot at the v3 feed at 10:52.
- Re-drafts: Kestrel Tools on its own first at 10:55 (clear), then all six at 11:03. Four came back clear, and two are real reviews: Harbor & Co NS-4491 and Copperline Foods NS-5102.
- Harbor & Co's review, NS-4491, a partial match on Lina Ortega set by Northline on 14 October, was there before the outage and stays with Elena; Copperline Foods' NS-5102 goes to her as usual.
- Confirmed: Priya confirmed the queue at 11:10.
- Priya is taking Kestrel Tools to the 14:00 committee on the 11:03 draft.
- One change so it doesn't happen again, with an owner and a date:
  - Fail closed: when Atlas, Ledger, Vault or Screen doesn't answer, the trace records "no answer", no draft is written for that file, and Sam's team gets an alert. Owner: me until 18 December, then Sam. Date: before tonight's 00:02 batch, tested first by forcing a timeout on a test file.
  - Why: it's the part of the fault we own. Sources will fail again, and a draft written without one is a guess, however it's labelled. No draft and an alert can't be misread, and the alert reaches someone at 00:02, not 09:30.
  - Evidence: the 09:04:02 trace row shows the Screen step turning 30 seconds of no answer into review, and the trace itself logged it as review.

## When you will hear from us again

I will update you by tomorrow at 09:15, after checking the trace for tonight's 00:02 batch. That batch is where this started, and it runs unattended, so it's the first proof that the v3 feed and the change above both hold.
