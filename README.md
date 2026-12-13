# agent-skills

Plan a change, get a second opinion, review code or deliver a task from your agent's chat. These 12 skills follow the [Agent Skills](https://agentskills.io) spec.

[Quick start](#quick-start) · [All 12 skills](#skills) · **[All arguments](ARGUMENTS.md)** · [Profiles](ARGUMENTS.md#profiles)

## Quick start

**1. Install** the full set from a terminal. Select the agents you use.

```sh
npx skills add agolanov/agent-skills
```

**2. Open your project** in Codex or Claude Code. Type one of these in chat to see how the latest commit would be reviewed. A preview starts no agents and changes no files.

| Codex | Claude Code |
|---|---|
| `$independent-review HEAD --dry-run` | `/independent-review HEAD --dry-run` |

**3. Run the review** by removing `--dry-run`. You get findings on the committed changes. By default, Codex asks Claude to review and Claude asks Codex. To use just one system, choose it explicitly, for example `$independent-review HEAD --reviewer codex`.

Examples below use Codex syntax. In Claude Code, replace the leading `$` with `/`. Keep the arguments the same.

## Skills

Pick a row and replace the example text or paths with your own. Here `export.md` is a [plan](skills/planning-task-docs/references/document-paths.md) and `export-design.md` is its spec. The last column links to the arguments for that skill.

| I want to… | Type in chat | Result and arguments |
|---|---|---|
| Get a second opinion | `$ask-agent "Should we stream the CSV?"` | [Decision, then pause](ARGUMENTS.md#ask-agent) |
| Hear both sides | `$dual-consult "Stream or batch the export?"` | [Joint recommendation and transcript](ARGUMENTS.md#dual-consult) |
| Plan a feature | `$planning-task-docs "Export orders to CSV"` | [Spec and plan](ARGUMENTS.md#planning-task-docs) |
| Group small plan steps | `$consolidating-plans export.md` | [Preview, then rewrite on approval](ARGUMENTS.md#consolidating-plans) |
| Review the documents | `$refining-task-docs export-design.md export.md` | [Corrections and review marks](ARGUMENTS.md#refining-task-docs) |
| Implement a task | `$delivering-task export.md` | [Reviewed changes merged locally](ARGUMENTS.md#delivering-task) |
| Divide a large spec | `$splitting-spec-into-stages export-design.md` | [Numbered stages in the spec](ARGUMENTS.md#splitting-spec-into-stages) |
| Deliver those stages | `$delivering-spec-stages export-design.md` | [One plan, review and merge per stage](ARGUMENTS.md#delivering-spec-stages) |
| Resolve leftover findings | `$delivering-task-follow-ups export-follow-ups.md` | [Fixes and decisions for each finding](ARGUMENTS.md#delivering-task-follow-ups) |
| Review a commit | `$independent-review HEAD` | [Findings without fixes](ARGUMENTS.md#independent-review) |
| Review and fix my work | `$review-fix-loop` | [Check, fix, commit and repeat](ARGUMENTS.md#review-fix-loop) |
| Run a prepared brief | `$child-sessions --run background Use /tmp/brief.md in /work/shop` | [Child status report](ARGUMENTS.md#child-sessions) |

## From idea to reviewed branch

Run one line at a time from the main checkout. After planning, use the actual paths it reports. The review step finds the matching spec from the plan.

```text
$planning-task-docs "Export orders to CSV"
$refining-task-docs docs/superpowers/plans/2026-12-13-export.md
$delivering-task docs/superpowers/plans/2026-12-13-export.md --no-merge
```

**Before you run**

Document skills can commit the selected files locally. A new refinement commits pending changes to its review inputs before review. Delivery normally merges into the local main branch. The example uses `--no-merge` to leave a reviewed task branch. Staged delivery and follow-ups require local integration. Push needs separate authorization.

## Common options

| To… | Add to the command |
|---|---|
| See available options | `--help` or `--help reviewer` where applicable |
| Preview settings and their sources | `--dry-run --verbose` |
| Have both systems review | `--reviewer codex,claude` |
| Run only the implementer in the background | `--implementer.run background` |
| Run all compatible participants in the background | `--run background` |
| Let the agent handle routine questions | `--auto` |
| Ignore saved settings for a new run | `--no-profile` |

See **[all arguments and defaults](ARGUMENTS.md)** for inputs, supported combinations and examples.

## Setup and dependencies

Use Git and the agent CLIs your workflow launches. For the default cross-review, set up both Codex and Claude Code. Planning uses Superpowers `brainstorming` and `writing-plans`. Executing a plan uses `executing-plans` or `subagent-driven-development`. Make the required skills available to the agent doing the work.

<details>
<summary>Install selected skills only</summary>

Include `child-sessions` and `independent-review` for shared settings, even for inline work. Add any skills your workflow calls. For example, to review and fix code, run

```sh
npx skills add agolanov/agent-skills --skill review-fix-loop independent-review child-sessions
```

For `ask-agent`, `dual-consult` or `consolidating-plans`, replace `review-fix-loop` in that command with the desired name. After upgrading, remove installed directories from this collection that the [skills table](#skills) no longer lists.

</details>

<details>
<summary>Runtime support and verification limits</summary>

The skills use existing runtimes and leave profiles alone. The child-sessions helper uses a self-contained Bash entrypoint on POSIX. Native Windows uses `child-session.ps1` through installed PowerShell (see [platform runtime](skills/child-sessions/references/platform-runtime.md)). `runtime-dir` supplies artifact paths and `capabilities NAME` supplies supported controls. In a plain terminal, answer questions in the visible window. The parent can wait for status but cannot count dialogs.

Current focused checks use Linux Git 2.43.0, Bash 5.2.21 and tmux 3.4, and actual native PowerShell 7.6.9 Core/.NET 10.0.14 processes on Windows. Windows PowerShell 5.1 import/status compatibility is checked separately. Synthetic terminal transports exercise process/argv/status behavior, not visible terminal or paid-agent acceptance. Native macOS and native Windows herdr remain unverified here. Stock macOS shell, ps and Terminal interfaces have been audited.

Review and delivery gates compare [Git evidence](skills/independent-review/references/checkout-state.md) before and after each run. They check HEAD, status, both binary diffs and command exits. Ignored files, untracked contents, Git flags, normalization, nested repositories and transient writes limit what these checks can detect. The retained Python helper is optional compatibility. Native Windows reviewer I/O uses ordinary PowerShell process/file APIs and JSON parsing, with producer exit separate from extraction errors. It requires neither jq nor Python.

</details>

## License

[MIT](LICENSE)
