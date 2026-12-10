# `validai-flows.json` reference (schemaVersion 1)

```jsonc
{
  "schemaVersion": 1,
  "prototype": { "name": "Checkout v3", "builtWith": "Claude Code" }, // optional; see below
  "source": { "kind": "in-person-validation", "notes": "Round 2, 2026-09-28" },
  "iteration": {                                    // only when shipping a new iteration; see below
    "changes": "Moved fee cover above the Pay button",
    "addressedFindings": ["ai_HpKXkF07TbffwVMyP3LG_f1a2b3c4"]
  },
  "taskFlows": [{
    "key": "checkout-happy-path",                   // stable id — keep it the same across re-runs
    "name": "Checkout happy path",
    "description": "Buy a ticket as a returning donor",
    "rationale": "3 of 5 in-person participants stalled at fee cover",
    "testTitle": "Buying event tickets",           // tester-facing; heads the invite link
    "testIntro": "Thanks for helping us test our new ticketing site. You'll buy a ticket to an upcoming gala. There are no wrong answers, so please think aloud as you go.",
    "steps": [{
      "key": "choose-ticket",
      "instruction": "Pick a General Admission ticket",
      "completionMessage": "You picked a General Admission ticket.", // optional; shown when the step completes
      "hint": "Tickets are listed on the event page.",  // optional; revealed only if the tester asks
      "completionType": "interaction",              // interaction | appearance | checklist | self-report
      "target": { "tag": "ticket-ga", "label": "General Admission", "context": "Tickets" },
      "intercept": { "trigger": "step-complete", "question": "How easy was that?", "responseType": "scale", "escalateOnLowScore": true }
    }],
    "endIntercepts": [
      { "trigger": "session-end", "question": "Anything confusing?", "responseType": "text" },
      { "trigger": "session-end", "question": "Who on your team usually buys tickets?", "responseType": "choice", "choices": ["Just me", "Me and one other person", "A small team", "Someone else"], "purpose": "context" }
    ],
    "dryRunSteps": [                                // optional; the skill's final dry run of this flow, see below
      { "step": "choose-ticket", "outcome": "completed", "hintUsed": false }
    ]
  }]
}
```

- `prototype.name` is informational: it names the `.validai` file and prefills the prototype name on upload.
- `prototype.builtWith` is the AI assistant you're running in (e.g. "Claude Code", "Claude.ai", "Cursor", "Codex"), ≤ 60 characters. ValidAI shows it as the prototype's "Built with" label.
- `generator` says what wrote the file: `{ "name": "validai-skill", "version": "<this skill's version>" }` (the version is printed in the skill's instructions). The helper's `pack` adds `{ "name": "validai-share", … }` when it's missing. ValidAI uses it to tell the PM when the skill is out of date. Both fields are optional strings ≤ 40 characters; other names are allowed.
- `iteration` (optional) makes the push or package a **new iteration** of an already-tested prototype: the build becomes the next version, the file's task flows are set up on it (earlier iterations keep their flows, sessions and invites), and ValidAI records what changed. `changes` is required (≤ 2000 characters): what a tester will notice, in plain words. `addressedFindings` (optional, ≤ 100) lists the `Finding id`s the changes address, from the findings brief or `validai-share findings`. Ids that aren't tracked findings on the prototype are left out with a warning. With the helper, pass these on the push or pack command instead (`--changes "…" --addresses id1,id2`), which leaves the file unchanged and replaces any block in it. Use the block itself only when assembling a package by hand (`package.md`).
- `move` (optional) lists flow keys to move to the new build even though their tester-facing content is unchanged. On a push, a flow that already has sessions and whose steps, intercepts, test title and intro are unchanged stays on its own iteration and build; a flow in `move` gets a new version on the current iteration instead. With the helper, pass `--move key1,key2` on the push command, which sets this list for that push.
- `source.kind`: `in-person-validation`, `transcript`, `prd`, `prototype-analysis`, or `other`. `source.notes` ≤ 500 characters.
- `testTitle` and `testIntro` (both optional) are what testers see on the invite link before they start: a friendly test name and a short intro (what the app is for and the task, with no hints). When the PM creates an invite with this flow, ValidAI fills the invite's title and intro from them. Without a `testTitle`, testers see a readable form of the prototype name.
- `notifyAt` (optional) is a session target: a whole number from 1 to 500. When that many sessions of the flow are finished, ValidAI emails the PM once and marks the target reached on the task flow. Set it only when the PM asks for one; the PM can also set or change it on the task flow page.
- `completionType` defaults to `interaction` when omitted.
- `completionMessage` (optional, ≤ 200 characters) is shown to the tester the moment the step completes, right before the ease rating. Write one neutral sentence, in the tester's terms, saying what they just found or did. No praise ("Great job!"), because praise right before a rating inflates it, and no hints about later steps. If you leave it out, the tester sees "Step complete — <first sentence of the instruction>" ("Marked done" on self-report steps).
- `hint` (optional, ≤ 300 characters) stays hidden until the tester taps "Need a hint?" on the task card. ValidAI records which testers used it, so results separate finding it unaided from finding it with help. Point to the area ("It's under Settings in the left menu"), not the exact control, and never give away later steps.
- `target.tag` is the element's `data-validai-target` value. `label` is its visible text, and `context` is text around it (for example, the section heading). Give a tag whenever you can: it's matched first, and it survives copy changes.
- `target.destination` (optional, `interaction` steps only, ≤ 300 characters) is the page or route the target opens, as a path or hash route in the prototype: `"/reports/donors"`, `"/reports.html"` or `"#/reports/donors"`. When a tester skips or gives up on the step but reaches that page through another control, ValidAI flags it ("reached the page another way") on the session and in the analysis. Leave it out for a target that opens a panel or dialog without changing the address. Without it, ValidAI learns the page from testers who clicked the target.
- Checklist steps use `"targets": [{…}, …]` and `"threshold": N` (default: all targets).
- `intercept` / `endIntercepts[]`: `responseType` is `scale` (1–5), `choice` (needs `choices`), `reaction`, or `text`. `escalateOnLowScore` applies to `scale` only and asks `followUpQuestion` after a low score.
- `purpose: "context"` (session-end questions only) marks a question about the tester rather than the prototype: role, team, tools, how often they do the task. The task flow editor marks it "About the tester"; ValidAI labels the answer "About the tester" in the session's notes and in the findings export.
- `dryRun` (optional) records the skill's dry run of this file: `passed` (every step completed without a skip), `issues-accepted` (the PM chose to push with open problems) or `skipped` (no browser tool was available). ValidAI doesn't use it yet, except that `skipped` makes ValidAI ignore any `dryRunSteps` in the file.
- `dryRunSteps` (optional, per flow) is that flow's final dry run, one entry per step walked: `step` (a step `key` of the same flow), `outcome` (`completed`, `skipped` or `self-reported`), `hintUsed` (`true` or `false`; default `false`), and, for a step with a problem, `problem` (`not-tracked`, `couldnt-complete`, `needed-hint` or `wording`) and a one-line `note` (≤ 200 characters) saying what went wrong. Only the last run of each flow, never the fix loop's earlier attempts, and never events or page errors. The helper's `pack` and push fill in `outcome` and `hintUsed` from `validai-dryrun.json` for a flow that has no `dryRunSteps` (unless `dryRun` is `skipped`). ValidAI stores it on the task flow and shows it on Insights → Compare next to real testers' results; a re-import replaces it.

## Validation rules

Every error names a JSON path, e.g. `taskFlows[1].steps[3].target.tag "Pay-Now": must be lowercase kebab-case (e.g. "pay-now")`. Warnings never block.

| Code | Rule |
|---|---|
| `not-object` | The file must be a JSON object. |
| `schema-version` | `schemaVersion` must be `1`. |
| `unknown-key` | *Warning only.* An unrecognized field is ignored. |
| `required` | Required fields are missing or blank: `taskFlows[].key`, `name`, `steps[].key`, `instruction`, intercept `question`, `iteration.changes`. |
| `type` | A field has the wrong JSON type. |
| `key-format` | Flow keys, step keys and tags must match `^[a-z0-9][a-z0-9-]{0,63}$` (lowercase kebab-case, ≤ 64). |
| `reserved-suffix` | Flow keys must not end in `--v<number>` (ValidAI uses it for versions). |
| `duplicate-key` | Flow keys are unique in the file; step keys are unique within their flow. A step appears at most once in a flow's `dryRunSteps`. |
| `empty-list` | At least 1 task flow, and at least 1 step per flow. |
| `too-many` | At most 50 task flows, at most 100 steps per flow, at most 100 `iteration.addressedFindings`, and at most 100 `dryRunSteps` per flow. |
| `too-long` | `name` ≤ 120, `instruction` ≤ 500, `completionMessage` ≤ 200, `hint` ≤ 300, intercept `question`/`followUpQuestion` ≤ 500, `rationale` ≤ 1000, `testTitle` ≤ 120, `testIntro` ≤ 2000, `source.notes` ≤ 500, `prototype.builtWith` ≤ 60, `generator.name`/`generator.version` ≤ 40, `iteration.changes` ≤ 2000, `dryRunSteps[].note` ≤ 200 characters, `target.destination` ≤ 300. |
| `completion-type` | `completionType` must be `interaction`, `appearance`, `checklist` or `self-report`. |
| `target-required` | `interaction`/`appearance` need `target`; `checklist` needs ≥ 1 `targets`; every target needs a `tag` or a `label`. |
| `target-forbidden` | `interaction`/`appearance` can't have `targets`/`threshold`; `checklist` can't have `target`; `self-report` can't have any of them. |
| `threshold-range` | `threshold` is a whole number from 1 to the number of `targets`. |
| `trigger-invalid` | A step `intercept.trigger` is `step-complete` or `struggle`; `endIntercepts[].trigger` is `session-end`. |
| `destination-format` | `target.destination` must start with `/` or `#`: a path or hash route in the prototype, not a full URL. |
| `move-key` | Each `move` entry must be the `key` of a flow in this file. |
| `notify-at-range` | `notifyAt` must be a whole number from 1 to 500. |
| `purpose-invalid` | `purpose` is only allowed on `endIntercepts[]` (session-end questions), and its only value is `"context"`. |
| `response-type` | `responseType` must be `scale`, `choice`, `reaction` or `text`. |
| `choices-required` | A `choice` question needs at least 2 non-blank `choices`. |
| `source-kind` | `source.kind` must be one of the kinds listed above. |
| `finding-id` | Each `iteration.addressedFindings` entry must be a finding id as the findings brief prints it: letters, digits, `_` and `-`, ≤ 200 characters. |
| `dryrun-invalid` | `dryRun` must be `passed`, `skipped` or `issues-accepted`. |
| `dryrun-step-invalid` | Each `dryRunSteps[]` entry's `step` is a step `key` of its flow, its `outcome` is `completed`, `skipped` or `self-reported`, and its `problem` (optional) is `not-tracked`, `couldnt-complete`, `needed-hint` or `wording`. |
| `missing-tag` | Every `tag` must appear as `data-validai-target="…"` in the build. It's an error for uploaded builds, and a warning for URL prototypes. |

## Re-importing

The flow `key` is the identity, within the prototype's current iteration. A flow with the same key is **replaced in place** if nobody has tested it yet. If it already has sessions, ValidAI keeps it and creates the flow's next version (same name, shown as Version 2, then 3, …). Step ids are kept for steps whose `key` didn't change.

Task flows are locked to the iteration they were imported on. After a new iteration, a key that exists only on earlier iterations becomes a new flow on the current one, linked to the earlier flow so results compare across iterations.
