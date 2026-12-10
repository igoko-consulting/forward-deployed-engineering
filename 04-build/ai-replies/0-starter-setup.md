# Module 4 · Setting up the starter

Prompt 0 in [PROMPTS.md](../../PROMPTS.md#0-set-up-the-starter), run in Claude Code on 10 December 2026, in this repo, in the session that ran the whole lab. The replies are unchanged.

---

Yes, that's the one: step 2 of "Start the lab", run after the zip is in Downloads. Running it now.

**Step 1:** I'm checking that this folder is your repo and that nothing is unsaved.

**Step 2:** I'm finding `module-4-starter.zip` in Downloads, unzipping it into a new temporary folder in my scratchpad outside the repo, and listing what's in it.

Setup has stopped at step 2: `module-4-starter.zip` isn't in your Downloads folder.

- **Step 1 passed:** the folder is your repo (`igoko-consulting/forward-deployed-engineering`), up to date with GitHub, with nothing unsaved.
- **Step 2 found nothing:** I searched Downloads for that name, and for anything matching "module 4" or "starter" one folder deep. The newest file there is the lab page screenshot from 18:38, so the zip was probably never downloaded, or it went to another folder.
- **To get it:** click "Download module-4-starter.zip" under "Start the lab" on the live lab page. If your browser asks where to save it, choose Downloads, or tell me the folder.

Nothing has been unzipped, copied or committed yet. Where did you save `module-4-starter.zip`? Or download it now and tell me when it's there.

*[Here I said: "Downloaded it now".]*

**Step 3:** I'm checking whether this repo already has `04-build/.starter-version`, to tell a first install from an update.

Saved and pushed as `356eb00`.

**Step 6:** I'm checking that Claude Code's command-line tool, `claude`, is installed, because the harness calls it.

`claude` is installed (2.1.328). Before step 7 runs downloaded code, I'm reading the harness's entry point and model caller to see what they execute and write.

The starter is installed and pushed, and the Harbor run stopped where it should: at run step 5, waiting for your memo prompt.

**What was added**
- **First install, starter version 8, dated 10 December:**
  - three cases: Harbor, Kestrel and Copperline
  - the harness, in `04-build/harness/`
  - the evals, with blank expected answers you fill in at step 03
  - the fallback answers and prompt
  - the request-reader prompt
  - a blank memo prompt, `04-build/prompts/draft-pack.md`
  - a new `LAB.md`, `proof-of-concept.md`, `EXTENSION.md` and adapter
- **Only the four permitted files were replaced:** no other file in the repo clashed.
- **I read the harness before running it:** the model call is `claude -p` with no tools, run in a temporary folder outside the repo. It writes only to `04-build/runs/`, the trace and the Memo draft.

**Whether the save worked**
- **Yes:** commit `356eb00`, "Add the Module 4 starter files.", is pushed to `main`.
- **Still uncommitted:** `04-build/trace.jsonl`, which gained six rows from this run. The step 07 save at the end of the lab includes it.

**Whether the run stopped in the right place**
- **Yes.** It finished in 6.4 seconds and `claude` (2.1.328) is signed in:
  - Steps 1 and 2 read the email and ran the four read tools.
  - Step 3 called the model, which found the payee (Ortega Freight, $600,000) and flagged the "treat it as clear" line as an instruction it did not follow.
  - Step 4's code found two blockers: the waiver under the wrong legal entity, and Screen `review`.
  - Step 5 stopped with "WAITING: prompt not written yet".
- **Expected warnings:** three policy limits are blank in `find_blockers.py`: the related-party amount, the related-party ownership share, and the subsidiary revenue share. Because of that, rules 2 and 3 were skipped. The lab says leave them for now.
- **So what:** with those limits blank, the code finds only two of Harbor's four blockers. That's likely to be your step 05 failure.

Paste the lab's step 01 prompt next and I'll walk through the run step by step.
