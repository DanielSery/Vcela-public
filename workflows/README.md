# Včela's workflow files

These files are the workflow Včela runs: which steps a task goes through, what Claude is told at each, in which
session, with which model and effort, and what waits for the user. Each release ships this repository's main branch,
and Včela reads them from its install folder when it starts. A change holds once it is merged, released and installed;
Včela then says what changed.

- `default.json`: the workflow of every project without a file of its own, and of chats. It must hold all its parts.
  Its main lane is a loop: Investigate, Implement, the local review, then Commit, which builds and pushes, then Next
  feature, where the user's next request starts the next pass on the same worktree, on to Implement. No PR.
- `IdeaStatiCa.json`: IdeaStatiCa's own lanes and first messages, from the draft PR to Resolve.
- `<project>.json`: what one project sets otherwise. The name is the project's folder under the repositories folder, in
  any case (`IdeaStatiCa.json` for `C:\Repos\IdeaStatiCa`). Its `lanes` replace the default's whole. Its `auto`,
  `sessionEffort` and each first message hold on their own. Anything it leaves out comes from the default.

Change them in Včela, in a worktree of this project on a branch: the Workflow page's **Edit** writes the files, or
Claude edits them and runs `vcela workflow propose <file> [project]`. Both refuse a file that does not parse, or one
whose links do not hold, with the reason. Then open a PR here.

## A file

```json
{
  "version": 5,
  "sessionEffort": "high",
  "firstMessages": { "bug": "…", "story": "…", "existing": "…" },
  "auto": { "freshFrom": 100000, "compactFrom": 250000, "window": 400000 },
  "lanes": { "main": [], "comments": [], "check": [], "testBuild": [], "conflict": [], "fix": [] }
}
```

- **`sessionEffort`**: the effort Claude starts at (`low`, `medium`, `high`, `xhigh`, `max`). The user's own turns and
  a step without an effort of its own run at it.
- **`firstMessages`**: what `+` and `vcela delegate` start Claude with. `bug` is for a bug on a new branch, `story` is
  for any other work item on a new branch, and `existing` is for a work item whose branch exists. `{id}`, `{title}`,
  `{type}`, `{base}` and `{branch}` are filled in. Double quotes become single ones, because the text goes on Claude's
  command line.
- **`auto`**: the sizes in tokens by which a step under the Auto session keeps the conversation, compacts it, or
  starts fresh:
  - `freshFrom`: a cold conversation from this size starts fresh.
  - `compactFrom`: a conversation from this size is compacted first.
  - `window`: Claude Code's compaction window, 100k to 1M.

## Lanes

| Lane | Starts | Ends |
|---|---|---|
| `main` | `+`, `vcela delegate`, `vcela split` (at Implement) | Resolve |
| `comments` | unresolved PR threads Claude has not seen | back to the main track |
| `check` | a required build of the PR failed | back to the main track |
| `testBuild` | the test build of the PR's commit failed | back to the main track |
| `conflict` | the PR has conflicts with its target | back to the main track |
| `fix` | Claude fixes on an open PR what no event sent | back to the main track |

A lane is a list of blocks. Each block's `outcomes` link each way it can end to the `id` of a block in the same lane,
or to `"end"`, so branches and loops are links. A link may carry:

- `when`: a few words telling Claude when to end with it.
- `max`: how many times the block may run in the lane's pass (1 to 20).
- `then`: where to go instead once `max` is reached.

Block ids start with a letter and hold letters, digits, `-` and `_`. Outcomes are one lower-case word.

## Blocks

Every block has `id`, `type`, `title` and `outcomes`. Claude and Včela blocks have a `mode`:

| Mode | When the block is due |
|---|---|
| `auto` | it starts by itself |
| `ask` | a card pops up, Windows notifies, the phone rings |
| `show` | the row rings and the step's button lights up |
| `nothing` | it waits without a ring for the button |

**`"type": "claude"`**: a step Claude does, ended with `vcela done <outcome>`. It has these fields:

- `kind`: what the step is for. Each kind ends with fixed outcomes, and `custom` names its own:

  | Kind | Outcomes |
  |---|---|
  | `investigate` | `agreed` |
  | `implement` | `implemented` |
  | `review` | `clean`, `findings` |
  | `fixFindings` | `fixed` |
  | `askFindings` | `decided` |
  | `markTests` | `marked` |
  | `draftPr` | `committed` |
  | `fix` | `changed`, `nothing` |
  | `push` | `committed` |
- `session`: `auto` (keep, compact or start fresh by `auto`'s sizes), `same`, `fresh` (starts from the handoff note), or
  `subagent` (Claude runs the step with its Agent tool).
- `model`: `opus`, `sonnet`, `haiku`, or `null` for the session's. A `same` session takes no model of its own.
- `agent`: an agent type of the repository's `.claude/agents`, only with `subagent`, else `null`.
- `effort`: one of the efforts above, or `null` for the session's.
- `instruction`: what Včela types. It fills in:
  - `{branch}`, `{base}`, `{pr}`, `{id}`, `{title}`, `{type}`
  - `{firstMessage}`, `{threads}`, `{builds}`, `{log}`, `{message}`
  - `{findings}`, `{round}`, `{since}`, `{build}`, `{verification}`

  Any other brace is left as written.
- `threshold`, on a review only: `important` (clean when no Important finding) or `any`.
- `keepsCold` and `compactsFirst`, optional: Auto's two traits for this step, which otherwise come from its kind.

**`"type": "vcela"`**: what Včela does itself. Its `action` fixes its outcomes:

| Action | Outcomes |
|---|---|
| `checkout` | `ready` |
| `buildAfterCheckout` | `built` |
| `openDraft` | `opened` |
| `pushBuilt` | `pushed` |
| `linkWorkItem` | `linked` |
| `buildTest` | `passed` |
| `prPipeline` | `passed` |
| `readyForReview` | `marked` |
| `complete` | `merged` |
| `afterMerge` | `passed` |
| `verify` | `verified`, `failed` |
| `resolve` | `resolved` |

`complete`, `verify` and `resolve` are never `auto`. `checkout` and `prPipeline` are always `auto`, and
`buildAfterCheckout` is `auto` or `nothing`. `checkout` can only be the main lane's first block: `+`, `vcela delegate`
and `vcela split` run it, and the lane starts at the block after it.

A Včela block may run beside another with `"beside": "<id>"`: it runs at the same time as that block of its lane, and
must follow it in the lane, or follow another block beside it. Its outcome leads to the block where the track waits
for it, or to `"end"` when nothing waits for it. A Claude block never runs beside another. IdeaStatiCa's main lane has
the build after checkout beside Investigate, and the PR pipeline and Mark ready for review beside the test build, all
three leading to Complete PR.

**`"type": "if"`**: a branch on what Včela knows. Its `outcomes` are `yes` and `no`, and its `test` is one of:

- `workItemType`: the work item's type is `value`, case-insensitive.
- `prTarget`: the PR targets the branch in `value`.
- `nothingToTest`: nothing is marked to test.
- `changedFiles`: the changed files match the globs in `value`, separated by commas.
