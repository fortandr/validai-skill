---
name: validai
description: Prepare a prototype for user validation in ValidAI — read the prototype, recommend Task Flows from the PM's goals and validation evidence (in-person notes, transcripts, PRD), tag click targets with data-validai-target, then push to ValidAI or package a .validai file; also analyze ValidAI test results with your own AI (export the request, answer it, import the result). Use when the user mentions ValidAI, wants to test or validate a prototype with users, wants task flows created, or wants usability test results analyzed.
metadata:
  version: "2026.12.15"
---

# ValidAI: prepare a prototype for validation

Use this when a PM wants to test a prototype in ValidAI: upload it, turn their goals and validation evidence into recommended **Task Flows**, and make testers' clicks register reliably.

ValidAI app: https://validai.lukantan.com · Skill version: 2026.12.15

**Keeping this skill current.** The helper prints a notice after a push when a newer skill is out. In Claude Code, turn on auto-update (`/plugin` → Marketplaces → lukantan → Enable auto-update) or run `claude plugin update validai@lukantan`. In Claude.ai or Cowork, turn on **Sync automatically** for the plugin. Other assistants: download `AGENTS.md` and `validai-share.mjs` again from https://validai.lukantan.com/prototypes/new#assistant. When the PM asks which version they have, it's the one above.

## Ground rules

- **The PM decides.** Draft, then ask. Never push or pack anything until the PM has confirmed every flow (or, for a new iteration, every change).
- Recommend flows from **evidence** (in-person notes, transcripts, PRD, support tickets) plus the PM's goals, and quote the evidence in each flow's `rationale`. If there's no evidence, say so and set `source.kind` to `prototype-analysis`.
- Only tag elements that exist in the source. Reuse existing `data-validai-target` values. **Never rename an existing tag silently**, because tested flows may depend on it.
- Keep `validai-flows.json` in the prototype repo root, next to `.validai.json` if it exists. On re-runs, edit it and keep the flow and step `key`s stable.

## 1. Read the prototype

- Detect the stack (static HTML, Vite/React or another bundler, other). Find the build command and the build output folder (`dist/`, `build/` or `out/`, which must contain `index.html`).
- Testers can download every file in the build folder, so **never use the project root (`.`) as the build folder**. For a static-HTML prototype with no build step, copy only the files the page loads (HTML, CSS, JS, images) into a `dist/` folder and use that. Keep evidence notes, transcripts, `.env` and other project files out of it.
- Map the screens/routes and the interactive elements a tester would use.
- If `validai-flows.json` exists, read it first. You're updating, not starting over.

## 2. Gather the PM's input

Ask in one message:
1. What do you want to learn? (goals / hypotheses)
2. What validation evidence do you have — in-person notes, transcripts, PRD, analytics? Paste it or point me to files.
3. Who are the testers, and about how long should a session take?

## 3. Draft flows — one at a time

For each recommended flow, show the PM:
- a name, a one-line description (the goal), and a `rationale` that quotes the evidence
- what testers see before they start: a `testTitle`, a short, friendly name for the test in plain words (e.g. "Buying event tickets", never a repo or file name like `checkoutFlow_v3`; ≤ 120 characters), and a `testIntro`, 2–4 short sentences that thank the tester, say what the app is for, and describe the task without hinting at how to do it, ending with an invitation to think aloud (≤ 2000 characters). ValidAI uses them as the title and intro on the invite link, and the PM can edit both there
- the steps. For each: the instruction (what the tester is asked to do, in the tester's words, with no UI hints that give the answer away), a completion type, a target, and a `completionMessage`: one neutral sentence, in the tester's terms, saying what they just found or did (e.g. "You found the inventory summary showing the auction is light."). It's shown right before the ease rating, so no praise ("Great job!") and no hints about later steps; ≤ 200 characters. For a `self-report` step, describe what the tester was asked to do ("You looked at the dates this report covers."), never what they found or said ("You described the dates…"): Done is a button, so ValidAI hasn't captured an answer. When the answer matters, add an `intercept` with a `text` question right after that step to capture it (e.g. "What dates does this report cover, and what are they based on?")
- a `hint` for any step whose target isn't on the screen the tester is on when the step begins (they have to navigate to find it): one sentence pointing to the area, not the exact control (e.g. "Organization-wide options live under Settings in the left menu."); ≤ 300 characters. Write it so it helps from wherever the tester might be: name the place they need to reach, not a route from one starting point ("Start from Reports in the left menu" misleads a tester who already got there another way). Testers see it only if they ask, and ValidAI records who did
- an optional question after one step (`intercept`) and 1–2 session-end questions (`endIntercepts`)
- 1–2 **context questions** about the tester, as extra `endIntercepts` with `"purpose": "context"`. Ask about their situation, not about the prototype: their role, team size, how often they do this task, or the tools they use for it (e.g. "Who on your team closes out an event?", "What do you reconcile deposits against?"). Choose questions whose answers would tell apart the different kinds of people this prototype is for. Prefer `choice` with 3–5 options plus a `text` follow-up only when the options can't cover it. Never ask for anything identifying (name, employer, email). ValidAI labels these answers "About the tester" in the session's notes and in the findings export

| Completion type | Use when | Needs |
|---|---|---|
| `interaction` | the step ends with a click or selection on one element | `target` |
| `appearance` | the step ends when something shows up (confirmation, result) | `target`: the element that appears |
| `checklist` | any N of several elements count | `targets` (+ optional `threshold`) |
| `self-report` | nothing clickable proves it (reading, judging) | nothing |

Word each instruction for what that step tests. Most steps are plain tasks ("Change the fiscal year to start in January."). Only when the step is about *finding* something the tester can't see yet, a question about where to go can fit ("Where would you go to change your fiscal year? Go there now."). Don't use that form by default. Either way, if the target isn't on screen when the step begins, give the step a `hint`, because a tester who can't find it skips the step and often can't do the steps after it.

Keep flows to 3–7 steps, and ask sparingly. Wait for the PM's "yes" (or edits) before drafting the next flow.

## 4. Tag the targets

- Add `data-validai-target="<tag>"` to each target: the control itself (button, link, input, select), not a layout wrapper. Tags are lowercase kebab-case, ≤ 64 characters (e.g. `ticket-ga`, `pay-now`).
- When a step expects a specific choice in a `<select>`, tag the `<option>` (e.g. `<option data-validai-target="ticket-vip">`), not only the select. A tag on the select alone matches a choice only when the target's `label` equals the chosen option's text; if any choice counts, tag the select and leave `label` out.
- **How `label` is matched:** only for a `<select>` tagged on the select itself, as above. On every other control (buttons, links, chips, options with their own tag) the tag alone decides and `label` is ignored, so a chip whose text differs from `label` still counts. Use `label` there only as a note for the PM.
- JSX: `<button data-validai-target="pay-now">`. If a custom component doesn't pass unknown props through to the DOM, put the attribute on the DOM element inside it.
- **Other ways to the same place.** For each target that opens a page or route, search the source for every other link or button that leads there (same `href`, route or handler). If one has no tag, a tester who uses it reaches the right place without completing the step. List them for the PM and ask whether to give each the same tag (then it counts) or leave it untagged (then it doesn't). Do this again on every iteration, because new links get added. For a target that opens its own page or route, set `target.destination` to that path or hash route (`reference/manifest.md`), so ValidAI can tell testers who reached the page another way from testers who got lost.
- **Shared tags.** When one tag is on more than one control, list them and confirm with the PM that any of them should count. Otherwise give each its own tag.
- Show the PM the diff before applying it. Then run the build.

## 5. Dry run

First, write `validai-flows.json` (format and rules: `reference/manifest.md`). Set `prototype.builtWith` to the assistant you are running in (e.g. "Claude Code", "Claude.ai", "Cursor", "Codex") — ValidAI shows it as the prototype's "Built with" label. Also set `"generator": { "name": "validai-skill", "version": "2026.12.15" }` exactly as written here, so ValidAI can tell the PM when this skill is out of date.

Before anything is uploaded, walk every flow the way a tester would, against the local build. This catches steps that can't be done, controls that don't count when clicked, and instructions that give the answer away, so they're fixed before real testers spend time on them.

1. **Check for a browser tool** you can drive: Claude in Chrome, the Claude desktop app's built-in browser, or a Playwright MCP server. If you have none, tell the PM the dry run needs one of these, set `"dryRun": "skipped"` in `validai-flows.json`, remove every flow's `dryRunSteps` (they'd be an earlier build's run), and go to **6. Verify and hand off**.
2. **Start the local server** in the background, in the folder holding `validai-flows.json`:

   ```
   node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs serve --flows validai-flows.json [build-dir]
   ```

   It prints one URL per flow. Each opens a tester screen: a bar with the step, **Show hint** (when the step has a hint), **Skip step** and (for self-report steps) **Done**, above the prototype. A step completes only when ValidAI would count it for a real tester. Every step outcome is printed by the server and saved to `validai-dryrun.json` next to the flows file. The file itself is never uploaded; item 7 copies each flow's final step results into `validai-flows.json`. Add `validai-dryrun.json` to the project's `.gitignore` if it has one.
3. **Walk each flow blind.** If you can start subagents, give each flow to a fresh one whose brief holds only the flow's URL, the browser tool, and this role: *"You are a first-time tester. Do each step from its instruction, as a tester would. Don't read page source or `data-` attributes. If you're lost after a fair try, use Show hint (if the step has one). If you're still lost, use Skip step. After 3 failed actions on one step, skip it and say why. Note anything confusing: wording, labels, what you expected to happen. Report, per step, what you tried and what confused you."* Without subagents, walk it yourself without opening source files during the walk, and say in the report that the run wasn't blind.
4. **Combine** the walker's notes with `validai-dryrun.json`. Give each problem one type:
   - **Not tracked:** the walker did the right thing but the step didn't complete. Use the recorded events and the source to find out why (a tag on a wrapper instead of the control, a tag on a `<select>` but not the chosen `<option>`, a `label` that doesn't match). If the flow has `"trackerMissing": true` **and** no step recorded any events, the cause is the build blocking injected scripts (often a Content-Security-Policy meta tag). If events were recorded, tracking works and the warning was a slow first load: ignore it.
   - **Couldn't complete:** a dead end, a missing screen, a page error, or steps in an order that can't be done.
   - **Needed the hint:** flag it; it's fine for "find it" steps and never blocks.
   - **Wording:** the instruction names the control it asks the tester to find, is ambiguous, or doesn't match the screen; or a question reads poorly.
   Known limits of a walker: native `<select>` lists don't show their options in screenshots, so walkers pick by typing the value; that's fine and isn't a problem with the flow. A step's done message appears about as fast as for a real tester; if it's more than a second late, mention it in the report.
5. **Show the PM the report.** Start with this line, exactly: *"This checks that each flow works and reads clearly. It doesn't predict how testers will find it. Claude is more patient and more literal than real testers."* Then one block per flow: its name and how many steps worked, each step with ✓ or ✗ and any problem type, and for each problem the fix you propose.
6. **Fix loop.** Make the fixes the PM approves (code, tags or flow text), rebuild, and run the dry run again on the flows you changed. Repeat until the PM is satisfied.
7. **Record the result** in `validai-flows.json`: `"dryRun": "passed"` when every step completed without a skip, `"issues-accepted"` when the PM chose to go ahead with open problems, or `"skipped"` (item 1 above). For each flow you walked, also add its final run as `dryRunSteps` (format: `reference/manifest.md`): from `validai-dryrun.json`, each step's `outcome` and `hintUsed`, and, for a step with a problem from item 4, its `problem` (`not-tracked`, `couldnt-complete`, `needed-hint` or `wording`) and a one-line `note` (≤ 200 characters) saying what went wrong. Use only each flow's last run, never the fix loop's earlier attempts. ValidAI shows it on Insights → Compare next to real testers' results. When the dry run was skipped, or a flow wasn't walked on this build, remove that flow's `dryRunSteps` (and its entry in `validai-dryrun.json`) before upload: they describe an earlier build. Stop the server.

## 6. Verify and hand off

Then choose the hand-off:

**A. Push**, when you have a shell and network access and the PM has a CLI token (ValidAI → Settings → CLI token). They run `node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs login` once, or set `VALIDAI_TOKEN`. Then:

```
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs --flows validai-flows.json [build-dir]
```

`[build-dir]` is the build output folder from step 1 (e.g. `dist`), never `.`. The helper always leaves out hidden files (`.env`, `.git/`), `node_modules/`, `.validai` packages, keys and source maps, and refuses a folder that looks like the project root. Don't pass `--allow-root` unless the PM confirms that folder holds only what testers should load.

This validates the file, checks that every tag exists in the build, uploads a new version, and imports the flows. If the upload succeeded but the import failed, fix the file and run `node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs --flows-only`.

**B. Package**, when there's no token or no network:

```
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs pack --flows validai-flows.json [build-dir]
```

Give the PM the `.validai` file. They upload it in ValidAI → New Prototype → **drop the .validai file**.

**C. No shell** (e.g. Claude.ai): assemble the package as described in `reference/package.md` and give it to the PM to upload. ValidAI validates it again on upload.

When re-importing: a flow whose `key` already exists on the prototype's current iteration is replaced in place if nobody has tested it; otherwise ValidAI keeps it and adds a new version of it (same name, shown as "Version 2"). Flows on earlier iterations are never changed.

Finish by telling the PM what was created, with the link https://validai.lukantan.com/prototypes.

## Create invite links

An invite is the link remote testers open to take a test, one per task flow. After a push (hand-off A), offer to create them. Ask in one message, and create nothing until the PM answers:
1. Which flows need a link? (Usually every flow you just pushed.)
2. When should each link open and close? (Testers can only start between those times; tests already started can finish.)
3. Anyone with the link, or only certain emails or `@company.com` domains?
4. A time limit per test? (Default: none. 30 minutes suits most flows.)
5. Should the join form ask testers if the PM can follow up? (Default: no.) Will a Pendo guide link to it? If so, its guide ID.

Then, for each flow, in the folder holding `.validai.json`:

```
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs invite --flow <flow key> [--replace] [--name "<label for the PM>"] [--closes 2026-11-22T23:59] [--opens 2026-11-15T09:00] [--allow "jane@company.com,@company.com"] [--minutes 30] [--follow-up] [--pendo-guide <guide id>]
```

- `--flow` is the flow's `key` from `validai-flows.json`. The invite uses that flow's version on the current iteration, and its `testTitle` and `testIntro` (`--title` and `--intro` override them).
- Dates are the PM's local time. A date alone means the end of that day.
- The helper prints each join link, and the task's **latest-invite link**. Give the PM both with the flow name and dates.
- The latest-invite link stays the same across iterations: it opens the task's newest open invite. Recommend it for anything that's hard to edit later (a Pendo guide, a help article, a recurring email). When no invite for the task is open, testers see that the test isn't open right now.
- `--replace` closes the task's other open and scheduled invites once the new one is made (testers already mid-test can finish). Use it when the new invite replaces an earlier one, which is the usual case on a new iteration; ask the PM first.
- `--follow-up` adds an unticked box under the tester's email: "You can contact me about my answers." The PM sees "OK to follow up" on sessions where it was ticked. Only the PM sees testers' emails.
- `--pendo-guide <guide id>` (1 to 100 letters, digits, `_` or `-`) prints a **link for the Pendo guide** that adds `?pendo_guide=<id>&pendo_visitor={{visitor.id}}`. Give it to the PM to paste as the guide button's link; Pendo fills in the visitor. Each session from that link records the guide and the Pendo visitor ID, which the PM can download from the flow's Results page. The latest-invite version only records them while the open invite has the same guide ID, so pass the same `--pendo-guide` on later invites for the task.
- Follow-up permission, emails and Pendo visitor IDs never reach the connector, the AI analysis or the shared exports. Don't ask for them.

To see or close invites:

```
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs invite list [--flow <flow key>] [--all]
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs invite close <invite id>
```

`list` shows open and scheduled invites (closed ones too with `--all`), each with its id, iteration, testers so far, link, follow-up ask and Pendo guide link, then each task's latest-invite link. Close an invite only when the PM asks.

An invite stays on the iteration it was created for. After a new iteration, create new links for the new flows with `--replace`. Without a CLI token or a shell, the PM creates and closes invites in ValidAI → Invites → **New Invite**, and copies a task's latest-invite link from an invite's **⋯** menu.

## Ship a new iteration

Use this when the PM wants the prototype changed to fix what testing found. They usually give you a findings brief from ValidAI (Insights → **Export validated for AI**, or **Iterate** on one finding). Each finding in it has a `Finding id`.

Every iteration should name the findings it addresses: that is how ValidAI's Compare marks the steps each fix targeted. If the PM describes the problems in their own words, pastes titles, or gives no brief, get the ids yourself. With a CLI token, in the folder holding `.validai.json`:

```
node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs findings
```

It lists the prototype's open findings (tracked, not yet addressed by an iteration), most important first, each with its `Finding id`. Match what the PM asked for to these findings. Without a CLI token, ask the PM for the findings brief.

1. Read the brief (or the findings list) and the prototype. For each finding, restate the problem in a sentence and propose the smallest change that fixes it. Wait for the PM's "yes" (or edits) before changing anything. If the evidence is too thin, or a fix needs a redesign, say so.
2. Make the changes. **Keep every existing `data-validai-target` on the same control**, because the tested task flows depend on it: if a control moves or is replaced, move its tag with it. Then run the build.
3. Write down what changed and what it addresses. You pass both on the push or pack command (step 4), so `validai-flows.json` doesn't change for them:
   - **What changed** (`--changes`): what a tester will notice, in plain words, one sentence per change (≤ 2000 characters). The PM reads it on Insights → Compare next to the before-and-after numbers.
   - **Findings addressed** (`--addresses`): the `Finding id` of each finding your changes address, copied exactly from the brief or from `findings`, comma-separated. Leave out findings you didn't address. Before handing off, show the PM the list as titles ("These changes address: …") and let them add or remove any. Leave it out only when the changes address no tracked finding (say so to the PM); the push then warns that the iteration isn't linked.
   - Keep `taskFlows` up to date for the new build: in ValidAI, task flows and invites are locked to the iteration they were made for, so a flow whose steps changed is set up fresh on the new iteration. Keep each flow's `key` and step `key`s the same, so results still line up with the earlier iteration. Update a flow only where your changes affect its steps, and show the PM those step changes before handing off.
4. Run the dry run (**5. Dry run**) on every flow, since a change to one screen can break steps in other flows. First delete `validai-dryrun.json` and every flow's `dryRunSteps`: they're the previous build's run, and only this build's run may be uploaded. If the dry run is skipped this time, set `"dryRun": "skipped"` and leave `dryRunSteps` out. Then hand off the same way as **6. Verify and hand off** (A, B or C), adding what changed:
   - **Push** starts the next iteration with the new build, then sets up the flows on it. It prints the new iteration number. Earlier iterations keep their flows, sessions and invites.

     ```
     node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs --flows validai-flows.json [build-dir] --changes "<what changed>" --addresses <finding id>,<finding id>
     ```

     A flow whose tester-facing content is unchanged stays on its own iteration and build, with its testers and invites. The push report lists these as `Kept on iteration N (unchanged, M sessions)`. If every flow was kept, it warns that no flow moved. Add `--move <key>[,<key>]` to move a kept flow to the new build anyway. Use it when your changes alter screens a flow passes through but the flow's steps are the same. Don't use it otherwise: it starts that flow's sample of testers over.

   - **Package**: the same flags on `pack`. The PM opens the prototype in ValidAI → **New Iteration** and drops the `.validai` file. It fills in what changed, ticks the findings, and sets up the flows.
   - **No shell** (C): put the same two things in the package's `iteration` block (`reference/package.md`).
   - Invites stay on their iteration: offer to create new invite links for the new flows with `--replace` (see **Create invite links**). The task's latest-invite link moves to the new invite by itself.

   Older files may still hold an `iteration` block from before these flags existed. Remove it; the flags replace it anyway, with a warning.

Finish by telling the PM the iteration number and what it addresses, with the link https://validai.lukantan.com/prototypes. If the push printed that the iteration isn't linked to any findings, or left out finding ids, tell the PM and point them to ValidAI → Insights → **Compare** → **Link findings** for that iteration.

## Read results between iterations

When the PM asks how an iteration did (ValidAI → Insights → **Compare**, or the connector's `compare` tool):
- Read the count next to every number: ease, time and hint use each say how many testers they're over. Under 10 testers on a side, ValidAI marks the comparison interim; call every "better" or "worse" an early sign, not a result.
- Quick exits (testers who skipped or never reached at least half the steps, or left within a minute without finishing) count in completion but not in ease or time. Say how many there were when they could change the reading.
- Flag any step where hint use rose by more than 15 points, or ease fell by more than 1 point, even when completion improved. That's often a fix that moved the problem rather than solving it.
- Before building the next iteration, check the steps the last one didn't target for drops, so a fix in one place didn't break another.

## Analyze test results with your own AI

When the PM wants test results analyzed by you instead of ValidAI's AI key (or has no key), ValidAI hands over its own instructions and the data, and takes your answer back. Testers are numbered, never named: keep it that way in everything you write.

If the ValidAI connector's tools are available (`get_analysis_request` and `save_analysis`), use them instead of the export and import files below: read the request with `get_analysis_request`, then send your answer with `save_analysis`. Follow the same rules for the answer. Tell the PM the findings are saved as drafts, to review in ValidAI → Insights → Findings.

When the PM wants to validate or dismiss a draft finding through you, use the connector's `validate_finding` with the finding id from `list_findings`. Call it without `confirm` first: it shows the change and saves nothing. Show the PM that preview and ask; only after they say yes, call it again with `confirm: true`. It changes drafts only.

`validate_finding` also takes `reason`: pass the PM's own words when they give a reason, and ValidAI saves it as a note on the finding ("Validated: …" or "Dismissed: …"). Findings can carry notes from the PM and from you, and `list_findings` shows them. When a note asks something, answer it in the chat and offer to post the answer with `reply_to_finding`. Call it without `confirm` first to show the preview, and call it again with `confirm: true` only after the PM says yes.

1. Get the request files. With a CLI token, in the folder holding `.validai.json`:

   ```
   node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs analysis export [--flow <taskFlowId>] [--kind flow|sessions|all]
   ```

   This writes Markdown files to `validai-analysis/`: `validai-patterns-…md` (patterns across a task flow's sessions) and `validai-sessions-…md` (one analysis per session not yet analyzed). Without a shell, the PM downloads them in ValidAI → Insights → Findings → **Use your own AI** on the task flow's row.
2. For each file, follow its Instructions on its Data exactly. Write the answer as a JSON file shaped as the file's "What to do" section says: the `validaiRequest` object copied unchanged, plus `result` (patterns) or `results` (one `{ "tester", "result" }` per session). Base every finding on the data: count testers out of the total, and don't invent quotes or numbers.
   A patterns file's Data can also hold `existingFindings` (the flow's findings, with ids like `I2` and their status). Set each pattern's `existingFinding` to the id of the finding it is, or `""` for a new problem.
3. Send each answer back:

   ```
   node ${CLAUDE_SKILL_DIR}/scripts/validai-share.mjs analysis import validai-analysis/<name>.result.json
   ```

   ValidAI checks it like its own AI's output and files it: each pattern becomes a draft finding on Insights → Findings (or refreshes the draft it names), and session analyses feed the next patterns analysis. Without a shell, the PM imports the file in the same **Use your own AI** window. If the import reports a problem, fix that part of the JSON and import again.

Finish by telling the PM what was imported, with the link https://validai.lukantan.com/prototypes, and that the drafts wait on Insights → Findings to be validated or dismissed.
