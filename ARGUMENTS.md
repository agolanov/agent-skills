# Skill arguments

[← Quick start and skill list](README.md#skills) · [Help](#help-and-previews) · [Profiles](#profiles) · [Autonomy](#routine-decisions) · [Models](#agents-and-models) · [Places](#places) · [Roles](#roles) · [By skill](#by-skill)

Type `$skill input --option value` in Codex or `/skill input --option value` in Claude Code. Replace uppercase placeholders with your values. Brackets mean optional. Examples use sample paths. Defaults assume a new run with no custom settings.

```text
$delivering-task export.md --implementer codex --reviewer claude --no-merge
```

This asks Codex to implement the task and Claude to review it. The reviewed branch stays separate. Add `--dry-run` to preview the same request.

## Shared options

### Help and previews

Choose one action per call. Help works even if a settings file is broken.

| Argument | What you get |
|---|---|
| `--help [ROLE]` | Usage, defaults and examples for the skill or one role, e.g. `--help reviewer`. |
| `--profiles` | Available profiles, their sources and the selected default. |
| `--show-profile NAME` | Inherited settings and model mappings for one profile. |
| `--dry-run` | Preview the task, participants, launch settings and conflicts. No workers start and no files change. |

Add `--verbose` to show where settings came from or `--no-verbose` to hide that detail. Both also work during execution.

### Profiles

[Agoflow](skills/child-sessions/references/agoflow.md) shares settings across all 12 skills. Configuration is optional.

| Argument | Effect |
|---|---|
| `--profile NAME` | Use a built-in or custom profile. Explicit arguments override its settings. |
| `--no-profile` | Skip both settings files. Mutually exclusive with `--profile`. |
| `--init` | Create a commented example at `~/.agents/agoflow.yaml`. |
| `--init project` | Create it at `<project>/.agents/agoflow.yaml` in the current checkout. |

Run either initialization action alone. Existing files are preserved. A new project file can show up as untracked in Git.

| Built-in name | Model | Effort | Other changes |
|---|---|---|---|
| `default` | By task | By task | Automatic implementation mode, opposite reviewer |
| `fast` | Standard | Medium | Solo implementation |
| `balanced` | Automatic | High | As default |
| `quality` | At least advanced | Extra high (`xhigh`) | Both reviewers |
| `max` | Premium | Extra high (`xhigh`) | Both reviewers |

```text
$delivering-task --profiles
$delivering-task --show-profile quality
$delivering-task export.md --profile quality --dry-run --verbose
```

The project default takes precedence over the user default, then `default` applies. Even `default` can be customized. See [settings file examples and precedence](skills/child-sessions/references/agoflow.md#profiles-and-resolution).

Resuming keeps saved choices. Omit `--profile NAME` when resuming a single delivery, review loop or pending dual review. In a new queue or staged run, a new profile applies only to fresh work.

### Routine decisions

| Argument | Effect |
|---|---|
| `--auto` | Let the agent resolve routine questions within the agreed task, including in child sessions. [Ask Agent](#ask-agent) uses this for advice only. |
| `--no-auto` | Disable automatic routing, including a profile's preference. |

Use these at the top level only. You still decide changes to requirements, unresolved product choices, new trust and hard-to-undo actions. Settings grant no extra permissions. See [autonomous mode](skills/child-sessions/references/auto.md).

### Agents and models

| Argument | Values and effect |
|---|---|
| `--agent SYSTEM` | Choose eligible workers. Most use the calling system by default. Reviewers and consultants have separate selectors. |
| `--reviewer SYSTEM` | Choose one reviewer or both with `codex,claude`. Defaults to `opposite`. |
| `--consultant codex,claude` | Use both systems for dual consultation. Both are required. |
| `--run PLACE` | Set where all compatible participants run. See [places](#places). |
| `--model MODEL` | A family, concrete model ID, `light`, `standard`, `advanced`, `premium`, `auto`, `original` or `cli-default`. |
| `--effort LEVEL` | A level the selected model and launch method support, e.g. `low`, `medium`, `high`, `xhigh`, or `auto`, `original`, `cli-default`. |
| `--codex.command COMMAND` / `--claude.command COMMAND` | One executable name or path, e.g. `codex-avc`, or `original`. No extra arguments. Set it directly or in user settings only. |
| `--codex.daemon off` / `--codex.daemon auto` | Disable the daemon (default) or let Codex decide. Applies to Codex CLI launches through child-sessions `open` or `run`. |

For a single system, use `codex`, `claude`, `same`, `opposite` or `original`. For review, `same` and `opposite` refer to the worker being reviewed. For direct review and other work they refer to the caller. A pair uses literal names separated by a comma without spaces.

Claude review needs at least `medium` effort. For model and effort, `auto` lets the skill choose and `cli-default` leaves the choice to the CLI. `original` restores the skill's original rule for that field. See [model categories and defaults](skills/independent-review/references/launch-settings.md#roles).

### Places

| `--run` value | Where the work happens |
|---|---|
| `inline` | Current session, with its existing system, model and effort. |
| `subagent` | Native subagent of the same system. |
| `background` | Separate CLI process, either system. |
| `window` | Visible session in herdr, tmux or a terminal, either system. |
| `original` | Restore the role's usual place. |

### Roles

To change just one participant, put its role before the setting. Use the phase to distinguish repeated roles.

| Example | Who it affects |
|---|---|
| `--effort high` | All compatible participants, including reviewers and consultants |
| `--codex.effort high` | Only participants already using Codex |
| `--reviewer.effort high` | Reviewers across all phases |
| `--deliver.reviewer.effort high` | Only code reviewers in delivery |
| `--deliver.reviewer.claude.effort high` | Only Claude reviewing delivery |
| `--deliver.reviewer claude` | Select Claude for that review |

The pattern is `--[PHASE.][ROLE.][SYSTEM.]FIELD VALUE`. Omit any unneeded prefixes. A role alone means its `agent` field, so `--planner codex` means `--planner.agent codex`. A system prefix filters participants already selected. It cannot select the agent. Use each setting once. For workflow switches, put the phase before the full switch name, e.g. `--deliver.no-merge` on direct delivery.

| Phase | Role selectors | Default place | Other places |
|---|---|---|---|
| `plan` | `--planner` | `window` for planning, `inline` for consolidation | Any of the four places |
| `split` | `--splitter` | `window` | `inline`, `subagent`, `background` |
| `refine` | `--refiner` | `window` | `inline`, `subagent`, `background` |
| `deliver` | `--implementer` | `window` | `inline`, `subagent`, `background` |
| Staged delivery root | `--orchestrator` | `inline` | `background`, `window` |
| `followup` | `--fixer` | `inline` | `background`, `window` |
| `followup` | `--researcher` | `subagent` | Fixed |
| `review` | `--fixer` | `inline` | `subagent`, `background`, `window` |
| `review`, `refine`, `deliver`, `followup` | `--reviewer` | `background` | `window` |
| `ask` | `--agent` or `--ask.agent` | `background` | `window` |
| `consult` | `--consultant` | `background` | `window` |

Both reviewers share one `--reviewer.run`. Consultants may run in different places, e.g. `--consultant.claude.run window`. Broad settings skip incompatible participants. An incompatible request aimed at one role stops before launch.

[Upgrading from older flags?](skills/child-sessions/references/agoflow.md#migration)

## By skill

The options below supplement the [shared options](#shared-options). Each example is a separate chat message.

- **Decisions** · [Ask one adviser](#ask-agent) · [Consult both](#dual-consult)
- **Tasks** · [Plan](#planning-task-docs) · [Consolidate](#consolidating-plans) · [Refine](#refining-task-docs) · [Deliver](#delivering-task)
- **Large tasks** · [Split](#splitting-spec-into-stages) · [Deliver stages](#delivering-spec-stages) · [Resolve follow-ups](#delivering-task-follow-ups)
- **Review and utilities** · [Review once](#independent-review) · [Review and fix](#review-fix-loop) · [Child sessions](#child-sessions)

### ask-agent

[Ask one adviser](skills/ask-agent/SKILL.md) about a question or omit the text to use pending questions. The adviser defaults to the opposite system. The session saves the decision and pauses.

```text
$ask-agent "Should we stream the CSV?" --name csv-export
$ask-agent --auto --continue
$ask-agent --off
```

| Argument | Effect |
|---|---|
| `--auto` / `--no-auto` | Route later technical questions in this task to the adviser, or clear routing and ask once. |
| `--continue` / `--no-continue` | Resume authorized work after agreement, or pause (default). |
| `--save` / `--no-save` | Save the decision (default) or skip writing files. |
| `--transcript` / `--no-transcript` | Also save the exchange, or omit it (default). |
| `--name SLUG` | Set the filename stem, e.g. `csv-export`. Otherwise derived from the question. |
| `--off` | Turn off routing without asking a question. Use alone. |

Leave out `--name` and `--transcript` with `--no-save`. Routing ends when the task ends, changes or is cancelled.

### dual-consult

[Ask both systems](skills/dual-consult/SKILL.md) about one or more questions, files or a mix. Use `--name SLUG` to name the output. Both consultants participate. Use `--consultant codex,claude` for the pair.

```text
$dual-consult "Which export format should we support?" requirements.md --name export-format
```

Both advice skills save decisions under `docs/superpowers/decisions/`. Dual consultation also saves a transcript. Neither commits those files.

### planning-task-docs

[Plan one task](skills/planning-task-docs/SKILL.md) from text, a brief, a spec without a plan, a staged spec with an unplanned stage or a follow-ups file. Use `--language TEXT` for new documents. The default comes from project rules, then English.

```text
$planning-task-docs "Export orders to CSV" --language "Russian, code identifiers in English"
$planning-task-docs export-design.md --planner.run background
```

### consolidating-plans

[Group related steps](skills/consolidating-plans/SKILL.md) in one plan. The planner commits pending changes to the plan first when applicable, then previews the grouping before rewriting it.

```text
$consolidating-plans export.md --planner.run inline
```

### refining-task-docs

[Review one task's documents](skills/refining-task-docs/SKILL.md). A plan includes its matching spec. A spec includes its matching plan if one exists. If several plans match or a naming pair or a plan’s spec header points to another spec, the skill asks you to resolve the pairing. You can also give both paths in either order. A new review commits pending changes to the selected documents locally first.

```text
$refining-task-docs export.md export-design.md --refiner codex --reviewer claude
```

### delivering-task

[Implement and review](skills/delivering-task/SKILL.md) a plan, a spec with a matching plan or a brief. Start from the main checkout on its main branch. Several documents or a directory form a queue.

```text
$delivering-task export.md --no-merge
$delivering-task export-brief.md --implementer.mode direct
$delivering-task export.md import.md --parallel 2
```

| Argument | Effect |
|---|---|
| `--merge` / `--no-merge` | Merge locally after success (default) or leave reviewed branches ready to merge. |
| `--checkout worktree` | Create a separate worktree for each task (default). |
| `--checkout branch` | Create a task branch in the main checkout. Single document only. |
| `--checkout main` | Commit directly on the main branch. Single document only. Requires merge enabled and excludes `--branch`. |
| `--implementer.mode auto` | Choose how to execute each document (default). |
| `--implementer.mode solo` | One implementer handles a plan or brief. |
| `--implementer.mode subagents` | Delegate plan tasks to subagents. Requires a plan. |
| `--implementer.mode direct` | Implement a brief or other non-plan document directly. |
| `--spec PATH` | Supply the spec for a single plan. |
| `--branch NAME` | Name a single task branch. Defaults to the document stem. |
| `--resume` / `--no-resume` | Continue a recorded single delivery in its original checkout or request a fresh run. |
| `--parallel N` | Limit concurrent queue workers to a positive integer (default 3). Window queues only. |
| `--independent` / `--no-independent` | Skip or enable dependency inference for a queue. Inference is on by default. Explicit dependencies always count. |

[Queues](skills/delivering-task/references/queue.md) require worktrees and exclude `--spec`, `--branch` and `--resume`. Outside windows they run sequentially. A directory contributes its immediate Markdown files except follow-ups and tails.

`--implementer.run background` puts the implementer in a separate process. `--implementer.mode subagents` tells that implementer how to divide a plan.

### splitting-spec-into-stages

[Split one existing spec](skills/splitting-spec-into-stages/SKILL.md) before it has stages or plans. This adds a `## Stages` section. You decide when to deliver.

```text
$splitting-spec-into-stages export-design.md --splitter.run inline
```

### delivering-spec-stages

[Deliver one staged spec](skills/delivering-spec-stages/SKILL.md). If `## Stages` is missing, run [the splitter](#splitting-spec-into-stages) first. Pass the same spec again to continue.

```text
$delivering-spec-stages export-design.md --refine.reviewer claude --deliver.reviewer codex,claude
```

Use `--orchestrator.run` for the coordinator, `--plan.language` for stage plans and [role options](#roles) for each phase. Each stage requires a worktree and local merge. Modes are `auto`, `solo` or `subagents`. The skill manages spec, branch and resume. Queue options do not apply.

### delivering-task-follow-ups

[Resolve leftover findings](skills/delivering-task-follow-ups/SKILL.md) from one or more `*-follow-ups.md` or legacy `*-tails.md` files, or directories containing them. Directories are read one level deep.

```text
$delivering-task-follow-ups export-follow-ups.md --followup.checkout worktree
```

| Argument | Scope |
|---|---|
| `--checkout` or `--followup.checkout` | Initial batch only. Choose `main` (default), `branch` or `worktree`. |
| `--language TEXT` | New briefs and plans. Use `--followup.language` for briefs alone or `--plan.language` for plans alone. |
| `--followup.reviewer` | Review the batch. Use `--deliver.reviewer` for later implementation reviews. |
| `--deliver.checkout worktree`, `--deliver.merge` | Required settings for later tasks. The batch lands on main first. |
| `--deliver.independent`, `--deliver.parallel N` | Grouped tasks require independence. The concurrency limit applies only to window queues. |
| `--implementer.mode` | Later tasks only. In mixed groups, `direct` and `subagents` apply where eligible, with automatic selection for the rest. |

### independent-review

[Review once](skills/independent-review/SKILL.md) without fixes. Give a commit or `BASE..HEAD` range. Omit it on a task branch to review changes since the common ancestor with the default branch. Uncommitted changes are excluded.

```text
$independent-review HEAD
$independent-review HEAD~3..HEAD --reviewer codex,claude --reviewer.claude.effort medium
```

Select reviewers with `--reviewer`. Both this skill and `dual-consult` reject `--agent`.

For a pending dual review, provide the returned absolute `state.md` path and any [requested continuation decisions](skills/independent-review/references/dual.md#state-and-resume).

### review-fix-loop

[Review and fix](skills/review-fix-loop/SKILL.md) in the session that did the work. It uses the current task scope, commits pending task changes and commits fixes per round. The default limit is 20 completed rounds. Specify a different limit in words if needed.

```text
$review-fix-loop --reviewer codex,claude --reviewer.run background
```

Use `--fixer.run` for the session making fixes. To continue, supply the existing [loop record](skills/review-fix-loop/references/loop-record.md#resume).

### child-sessions

[Launch a child](skills/child-sessions/SKILL.md) with a prepared brief and checkout. Usually another skill supplies both. In chat, describe the paths and requested work alongside the launch settings.

```text
$child-sessions --agent codex --run background Use /tmp/export-brief.md in /work/shop and wait for its status.
```

The brief defines the [status file](skills/child-sessions/references/status-file.md). See the [run contract](skills/child-sessions/references/run-contract.md) for brief fields and the [platform helper](skills/child-sessions/references/platform-runtime.md) for internal shell commands. Helper switches are separate from chat arguments.
