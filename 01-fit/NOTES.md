# Module 1 notes: Choose the Right Client and Pitch the Plan

1 Dec 2026. Draws on module 1 of Product School's Forward Deployed Engineering course. Output: [fit-test.md](fit-test.md) and [pitch.md](pitch.md).

## The big idea

- **Take an engagement only if it passes the fit test:** an embedded engineer is the scarcest thing the company has, so a client gets one only when six questions answer yes from evidence in the request. A feeling isn't a yes, and a question the request can't answer is a question for the client before anyone is committed. Missed: the test scores the request, not the people behind it. A request can pass on paper and still stall on a sponsor who won't open access, which only shows in discovery.
- **Pitch before you have the facts:** a day-one pitch says what you know, what you would build and what you still need to find out, and the unknowns become the first week's discovery questions. Missed: a list of unknowns can read as weakness to an executive. Tying each one to the ask (what I need from you before I can promise the number) turns it into a commitment from the sponsor instead.

## What a forward deployed engineer does

- **Embed, build, bring lessons back:** work inside the customer's organisation on their own data, ship production AI where an off-the-shelf tool can't, then take what repeats back into the core product. Missed: services teams often skip the third step, and it's the one that makes the next deployment cheaper. Marlow's letter writes it in as a clause, which is rare.
- **Two skill sets:** technical (connecting older systems, retrieval and agent workflows, evaluations that show the system works) and customer (product sense and consulting, so the deployment fits, matters and gets used). Missed: for a product manager the customer half is home ground. The evaluation half is where trust with compliance is earned, and Module 2's success agreement tests it.
- **Five stages, each with a different lead:**

| Stage | What happens | Led by |
|---|---|---|
| Discovery | Choose the client and the workflow, learn how the work is done today | Deployment strategist or account lead, with the engineer |
| Proof of concept | Show on a small set of real cases that the workflow can be done | The engineer |
| Integration | Connect to the customer's systems and data, inside the access they allow | The engineer, with the customer's engineers |
| Pilot | Real users run real work in stages, measured against a bar agreed up front | The engineer, with the named owner |
| Handover | The customer's team runs it without you; what repeats goes back to the platform | The owner, with the engineer |

- **The owner arrives before handover:** the owner co-leads the pilot, not just the handover. Missed: an owner who first appears at handover is too late. Sam has to be in the room from the pilot, not handed a pack on 18 December.

## Choosing a client

| Test | The question |
|---|---|
| 1 · Unknown | Does someone have to work inside the workflow to learn how it runs? |
| 2 · Worth it | Is the value large enough to pay for an embedded engineer? A slogan isn't a value. |
| 3 · An owner | Will a named person inside the business own the result after you leave? The user is a different role. |
| 4 · A way home | Can what you learn change the core product? |
| 5 · An end | Is there a fixed end date? |
| 6 · Alignment | Does the client fit the company's priorities, given how scarce the engineers are? |

- **Make the call:** all six yes means Proceed. One no or can't tell means Proceed with caution: write down what's open and check it again at the checkpoint. Two no answers, or a no on alignment, means Decline, and declining is a complete result. Contract size and a famous logo don't turn a no into a yes. Missed: the rule weighs all six tests equally. I'd weigh the owner more heavily, because it decides whether anything survives the handover.
- **Building blocks, the extra question:** if the platform already has the connectors, tools and checks, the first result comes within weeks; if not, the start is slower, needs more people and delays what the sponsor sees. It sets scope, timeline and headcount rather than the yes or no. Missed: it feeds the yes or no indirectly. Halden Health's 10-week connector build pushes its first result past the half, which is why it fails on the end date and alignment too.

## Pitching a first plan

- **Six parts:** the problem or use case, how the work is done today, a rough system sketch, how we will know it works, at least three unknowns, and the ask of the sponsor, the owner and compliance. Two minutes to present. Missed: the ask is the part a sponsor remembers. If it's vague, the pitch ends without a single commitment.
- **The sketch:** what the system reads, what it drafts and where a person decides, readable in seconds, with system steps and person steps shown in different colours. Missed: the hard line to draw is between drafting and deciding. Placing every person's decision first, then fitting the system's steps around them, avoids a sketch that quietly lets the system send, clear or book.

## What I ran and decided

- **Fit test: Proceed with Marlow, decline Halden Health.** Marlow passes all six on evidence in the engagement letter. Halden fails five, including alignment: no target, no owner after 15 January 2027, two engineers running into 2027, and a connector to build first. Missed: Halden is the bigger contract ($4.8m) and a conference reference. A vendor short of revenue might take it with caution and two hires, which is exactly the pull the test is there to resist.
- **The two closest calls:** Sam as owner is conditional (four pages, two analysts running a file without the relationship manager who built the prototype). I scored it yes because the condition is ours to meet, but a stricter reading makes Marlow Proceed with caution, with the owner checked again on 20 November. Halden's end has a date, 31 March 2027, but the option to extend and the overrun past the half make it not fixed. Missed: on a literal reading, Halden's end date is a yes. The overrun then counts against alignment instead, and the call is the same.
- **Pitch: a check for the four return reasons before compliance sees the file,** starting with Harbor & Co. The system reads Atlas, Vault, Screen and Ledger and drafts a gap list or a staging memo. It never sends, clears Screen or books a facility; Priya signs (from Module 6, each file's relationship manager), Elena clears or escalates, Ruth minutes, Sam's team books. Measured on Dana's bar, plus a back-test on the 30 returned files in the desk sample, labelled by compliance. Missed: all four reasons in one first build is ambitious. The wrong-entity check alone would be the cleanest start, but Dana's bar needs all four at zero, so one check can't earn the pilot.
- **The unknown that matters most:** whether 15 consecutive files can close before 18 December depends on the slice. At about 40 files a month across the desk it fits easily; on one relationship manager's files it may not. Missed: the slice is also a scope decision. A wider slice reaches 15 files sooner but means more relationship managers to train before the checkpoint.
- **Sponsor interview:** Dana sets the bar and leaves the scope to us. The slice is our proposal; the clock must match the 11 days; the allowed checks are agreed with compliance and each system's owner; one return reason fixed with three open is a failed pilot. She would stop on 20 November with no believable path to 15 files, scope creep towards "AI for credit", or an owner still out of sight. Missed: she couldn't define cycle time or rank the four reasons by days, so the first discovery questions go to the desk and compliance, not the sponsor.
- **Cold review, and three changes:** GPT-6 and Claude, each as a sceptical head of commercial banking, both said no, for the reasons Dana gave. I took three changes forward, recorded in the README rather than the pitch. First, the system never calls a file clean or closes its own gap list: it reports "no blockers found on the checks it may run", Elena signs that Screen and the related party are clear, and Priya signs the gap list closed (from Module 6, each file's relationship manager). Second, a timing breakdown of the 11 days becomes the first data request, because if rework is under six days the checks alone can't reach 5. Third, the back-test counts misses and false alarms for each check. Missed: both models read only the letter and the pitch, so their agreement isn't independent evidence, and GPT-6's point about the clock came from not seeing the desk sample, which defines the 11 days as request to committee pack.
- **Evidence:** the lab prompts, word for word: [PROMPTS.md](../PROMPTS.md#module-1--fit-test-and-day-one-pitch); the four-line summary of Marlow: [ai-replies/1-tldr.md](ai-replies/1-tldr.md); the sponsor interview: [ai-replies/2-dana-interview.md](ai-replies/2-dana-interview.md); both cold reviews: [ai-replies/3-cold-review.md](ai-replies/3-cold-review.md).

## What this means for Marlow

- **Harbor is the discovery case, not file 1 of the pilot:** its board meets on 23 October, a week after today in the case, so Harbor's file goes to committee before any check is built (Module 5: Harbor was still on the desk at go-live, with NS-4491 still on review). Missed: Harbor still matters more than any other file. It's the one real file to learn the workflow from, which is what Module 2 does.
- **Sam's condition shapes the build from day one:** four pages, two analysts, nothing that lives on one person's laptop. The pilot tools already act through a service account, not Priya's login, which suits an owner who isn't the user. Missed: four pages is a design constraint as much as a handover one. Every feature added before 18 December has to fit in it.
- **There is already a lesson for the platform:** nine wrong-entity filings came from nine different relationship managers, so it's a desk pattern, not a person's habit, and the letter's review clause applies. Missed: one bank's pattern isn't yet a pattern across customers, and the letter only promises a review.
- **Next:** Module 2 takes the open questions to the desk: how Priya works the Harbor file, and how compliance will test the draft.
