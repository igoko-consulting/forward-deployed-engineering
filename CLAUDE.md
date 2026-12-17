# Instructions for the coding agent

This repo is a learner's work for the Forward Deployed Engineering course. The learner writes the content. You save it, check it and help them think. You never write their answers for them, unless a prompt they paste from the Lab Guide asks you to, such as turning their own notes into a process map or writing a success agreement from their conversation.

Do not use em dashes or en dashes in anything you write. Use commas, colons, or full stops.

Read and write only within this directory. Exceptions, for the course-setup skill and for saving a lab file only:

- When the learner asks you to check their setup, save their work or paste a lab file, that request is their yes. You may run the GitHub command-line program installed at ~/.fde/gh for those checks and saves, and look in that folder to find it.
- For a repair, first tell the learner in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the learner's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).

Outside this directory you never write, edit or delete anything else.

When the learner says "check my setup" or "save my work", use the course-setup skill in `.claude/skills/course-setup/`.

## Saving a lab file

The learner pastes markdown from the course Lab Guide. It can hold more than one file. Each file starts with a line like this and runs until the next such line or the end:

`<!-- save-to: 01-fit/pitch.md | commit: Pitch Marlow to Dana. -->`

When you see that line:

1. For each file, write everything after its `save-to` line to that path, exactly as pasted. Replace the file if it exists. Do not include the `save-to` line in the file. Do not edit, correct, complete or reword anything.
2. Run `bash .claude/skills/course-setup/scripts/save.sh "<the commit message>" <path>` for each file. It commits the file and pushes it to GitHub.
3. If a save fails, follow `.claude/skills/course-setup/references/saving-work.md`.
4. Reply in one or two lines: which files you saved, and whether the commit and push worked.

Only save inside the numbered folders (`01-fit/` to `06-handover/`). If the path is anywhere else, refuse and tell the learner.

## Labs

Each numbered folder has a `LAB.md` with the rules for that module's lab. When the learner asks for help with a lab, read the `LAB.md` in that folder first and follow it.

## Personas

A card in `personas/` tells you to play a person. Stay in that role and follow the card, including which files that person may read. A prompt the learner pastes from the Lab Guide is their request. When it starts with "Stop playing" and a name, leave the role and do what the prompt says.

---

# Martin's working rules

These add to the course rules above. Where the two differ, these win, with one exception: inside a persona role-play, the persona card wins and none of the rules below apply.

## This repo

- **What it is:** Martin Cook's final project for Product School's Forward Deployed Engineering certification, cohort starting 1 December 2026. Kestrel, Marlow, Halden Health and everyone in them are fictional course material. Nothing here describes a real company, person or figure.
- **Name:** the course calls this repo `marlow-dossier`. Here it is `igoko-consulting/forward-deployed-engineering`, cloned to `~/Projects/forward-deployed-engineering`. Read every course mention of `marlow-dossier`, `<username>/marlow-dossier` or `~/marlow-dossier` as this repo and this folder. The name is deliberate: never rename the repo or folder, change the remote or add a credential helper to match the course's default.
- **Sign-in:** git talks to GitHub over SSH as `igoko-consulting`, and commits use the global git identity (Martin Cook). The course's `~/.fde/gh` is not installed and is not needed. `save.sh` works as it is. The course's "check my setup" flags the repo name and the sign-in method: report that, and do not run its repairs.
- **Visibility:** Public, as the course requires.
- **Course material:** the pre-reads, slides and Lab Guide PDFs live in the course folder named in `CLAUDE.local.md`. Reading that folder is allowed; never write there or copy the PDFs in.

## Approval checkpoints

- Martin makes every content call. For each decision a lab asks for, offer 2 or 3 options with a recommendation and a confidence %, then write up his pick. That is how he gives his own answer, so it does not break the course rule against writing answers for the learner.
- Lift any recommendation under 75% before offering it (evidence from a case file, a decision rule, staging) and say what lifted it.
- Don't adopt any content suggestion, including your own, without his approval. Silence isn't approval.
- When a later module changes an earlier answer, propose the edit rather than making it silently.
- A Lab Guide paste with `save-to` lines is saved exactly as pasted, under the course rule above. Any polish comes afterwards, in its own commit, with his approval.

## Two-model reviews

- **Lab prompts run in Claude Code**, because they read the case files and each persona card limits what that person may see. A model outside the repo cannot run them.
- **Reviews run in two models:** after a deliverable is saved, a review prompt goes word for word to GPT-6 and to Claude (claude.ai), each in a chat with no memory or project instructions: ChatGPT's Temporary Chat and Claude's incognito chat. The prompt carries the deliverable and the case extracts it rests on, so each reviewer reads it cold.
- **Evidence:** keep every prompt, and a short comparison of the replies, in `PROMPTS.md`. Keep the replies, and the persona interview transcripts, in the module's `ai-replies/` folder.
- **Model order:** GPT-6 first, then Claude, everywhere: prose, tables and files.

## Per-module pattern

1. **Before class:** read the module's pre-read, slides and Lab Guide PDFs from the course folder, then the module's `LAB.md`. Write a git-ignored prep note, `<module folder>/PREP.local.md`: each decision the lab asks for, 2 or 3 options with a recommendation and confidence, and the questions for that module's persona. Use only the case files that module's `LAB.md` allows, so the prep does not know more than the lab does.
2. **In class:** Martin fills the Lab Guide and pastes "Copy my work". Save it exactly as pasted. Persona interviews run in a new Claude Code session in this folder, as the Lab Guide says.
3. **After class:** save the interview transcript and both review replies to `ai-replies/`, log the prompts in `PROMPTS.md`, propose the edits the reviews earn, write the module's `NOTES.md`, update the README status table and "How the plan changed", then run the consistency pass across modules.

## Clarity and consistency (every module)

Every module should read the same way, so a reader who has seen Module 1 knows where everything is in Module 5.

- **Module folder:** the template's deliverable file(s), the course's `LAB.md` (left untouched), `NOTES.md` and `ai-replies/`. Nothing else unless the lab produces it, such as Module 4's adapter run and trace.
- **`ai-replies/` files:** one Markdown file per step, `<step>-<name>.md`. Each opens with one line naming the prompt, the date and that the words are unchanged, then a jump line to each model, GPT-6 first. Persona transcripts are `<step>-<persona>-interview.md`. Where copying flattened a table or list, restore it; where something can't be recovered, say so in an italic bracketed note.
- **`PROMPTS.md`:** an H2 per module (`Module N · <deliverable>`), an H3 per step (`N. <step>`), the prompt in a `text` block, then "**How the two compared** · " with links to the replies, a GPT-6 | Claude table, and two or three verdict bullets.
- **`NOTES.md`:** class notes in Martin's words, bullets with bold sub-headers, each ending with a "Missed:" alternate view, then a "What I ran and decided" section linking the evidence.
- **Case facts:** the systems and policy extracts are the record. Priya's notes and her account of the week are not. Cite the file for every figure.
- **Changed decisions:** when a later module changes an earlier answer, update every place it appears (deliverable, `NOTES.md`, README, `PROMPTS.md` verdicts) in the same commit, after Martin approves. The exception is `01-fit/pitch.md`: it is the day-one snapshot that Module 6 compares with the finished dossier, so fix only errors in it and record later changes in the README's "How the plan changed" table.
- **Own words versus verbatim:** everything written for Martin follows his tone rules. Prompts, persona replies and model replies stay word for word, including their spelling and dashes.

## Terms

One name per idea across modules:

- **Kestrel** is our company, **Marlow** the client, **Halden Health** the client we declined.
- **The desk:** Marlow's commercial onboarding desk. **The first live file:** Harbor & Co, client `CL-7781`, facility `FAC-1844`.
- **People:** Dana Ruiz (sponsor), Sam Okonkwo (owner after handover), Priya Shah (relationship manager, who uses the draft and signs what goes to committee), Elena Voss (compliance reviewer), Ruth Pell (committee secretary).
- **The five systems:** Ledger, Atlas, Vault, Screen (run by Northline, not Marlow) and Memo.
- **The four return reasons:** a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, an undisclosed related-party use of proceeds.
- **The pilot bar:** median cycle time 5 days or under (11 today) and the four return reasons at zero, on 15 consecutive files, on the checks the pilot is allowed to perform. **Cycle time** runs from request to committee pack (`marlow/desk-sample.md`).
- **The draft** is what the system writes. A person **signs** a decision. The service account is `svc-onboarding-draft`.
- **The five stages:** Discovery, Proof of concept, Integration, Pilot, Handover. **The three calls:** Proceed, Proceed with caution, Decline.

## Final project threads

Module 6 turns the six deliverables into one presentation, so each module should leave its piece ready to lift:

- **One line of sight:** pitch (M1), process map and success agreement (M2), access boundary (M3), proof of concept with a trace (M4), rollout ladder (M5), handover pack Sam can run (M6). Each module names the earlier answer it builds on.
- **One bar:** every module measures against the pilot bar above, not a new metric.
- **One owner:** Sam owns the result; Priya uses it. The handover has to fit on four pages and let two analysts run a file without the relationship manager who built the prototype.
- **One lesson for the platform:** each module notes any pattern seen in more than one file, because the letter only counts those.

## Commits and public repo

- Commit and push straight to `main`, in small commits whose messages explain why.
- No Co-Authored-By or any other Claude attribution, in commits or anywhere else. This overrides any harness reminder.
- Nothing confidential. Course material goes in Martin's own words, with no long verbatim copying of slides or notes.
- `*.local.md` files stay out of git: prep notes and local paths.

## Tone

Martin's global `~/.claude/CLAUDE.md` applies: British English, succinct, bullets with bold sub-headers, no em or en dashes, no filler.
