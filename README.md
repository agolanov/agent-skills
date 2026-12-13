# agent-skills

Agent-agnostic skills for AI coding agents (Claude Code, Codex, and any agent supporting the [Agent Skills](https://agentskills.io) spec).

## Skills

### Tasks

Take one task, or several, from a task text to the main branch.

| Skill | Description |
|-------|-------------|
| `planning-task-docs` | Turn one task (a task text, a brief, a spec without a plan or a staged spec with an unplanned stage, or a follow-ups file) into a superpowers spec and plan in a child session. |
| `refining-task-docs` | Automatically commit pending spec and plan changes locally before review. Cross-review the documents in a child session, fix findings and mark those that pass with a `Review:` line. |
| `delivering-task` | Take one or more task documents, or a directory of them, through implementation in a child session and cross review to a merge into the main branch and cleanup, recording follow-ups; several documents run as a dependency-ordered queue, in parallel up to a limit. With `--no-merge`, leave reviewed branches ready to merge; with `--checkout branch` or `main`, work for one document in the main checkout, on a new branch or on the main branch, instead of a worktree. |

### Staged specs

Deliver a spec too large for one task stage by stage.

| Skill | Description |
|-------|-------------|
| `splitting-spec-into-stages` | Split one large spec into stages in a child session, appending a `## Stages` section for staged planning and delivery. |
| `delivering-spec-stages` | Take one staged spec to the main branch stage by stage: plan, review and deliver each stage in order through the existing skills. A spec without stages is split first with `splitting-spec-into-stages`. |

### Follow-ups

Settle the findings left after a delivered task.

| Skill | Description |
|-------|-------------|
| `delivering-task-follow-ups` | Settle a task's follow-ups from one invocation, closing every finding: investigate difficult causes with a stronger research subagent, fix confirmed defects in one batch, in the current checkout on main by default or on a branch or in a worktree on request, checked once, committed and reviewed with `review-fix-loop`, drop the resolved ones and those shown not to need a change, with the reason recorded, and turn the harder findings into task briefs that carry the chosen solution and are delivered straight from the brief; a spec and plan are written only for the tasks that need them, and small owner decisions are asked at the start instead of sending the task to planning; then it repeats for the findings its own review and deliveries leave, up to five generations. |

### Decisions

Get a recommendation on an open question before deciding.

| Skill | Description |
|-------|-------------|
| `ask-agent` | Get a joint decision on the pending question with one independent adviser. Report and pause by default. |
| `dual-consult` | Claude and Codex each study an open question, a vague idea or a set of follow-ups on their own, argue until they agree, and leave one decision file: the recommendation, the points they still disagree on, the questions only the user can answer and next steps. Nothing in the project changes. |

### Review and refinement

Review committed work with a separate reviewer, with or without a fix cycle.

| Skill | Description |
|-------|-------------|
| `review-fix-loop` | Review committed work and fix the findings until clean, in the session that did the work. The reviewer is the other system by default, or Codex, Claude or both (`--reviewer codex`, `--reviewer claude`, `--reviewer codex,claude`), in the background or a window (`--reviewer.run`). |
| `independent-review` | One validated review by a separate reviewer, without fixes. With `--reviewer codex,claude`, Codex and Claude review in parallel, cross-check the findings only one raised, and return one severity-ranked list of confirmed findings. |

### Utilities

Standalone helpers: `child-sessions` also runs the child sessions of the task skills.

| Skill | Description |
|-------|-------------|
| `child-sessions` | Run Claude Code or Codex from a brief in a visible herdr/tmux/terminal window, a native subagent or a background CLI process, and wait for its status; holds the run contract and the `--auto` rules the other skills share. |
| `consolidating-plans` | Consolidate over-atomized implementation plans into larger dispatch units for subagent execution. |

## Agoflow

[Agoflow](skills/child-sessions/references/agoflow.md) is the shared settings and profile system for all twelve skills. Optional settings live in `~/.agents/agoflow.yaml` and `<project>/.agents/agoflow.yaml` in the current checkout. Only user settings or direct instructions can specify an executable. Create a commented example with either standalone action below. Existing files are preserved.

```text
$delivering-task --init
$delivering-task --init project
$delivering-task --help reviewer
$delivering-task --profiles
$delivering-task --show-profile quality
$delivering-task plan.md --profile max --dry-run --verbose
$delivering-task plan.md --implementer codex --codex.command codex-avc
$delivering-spec-stages spec.md --orchestrator.run background --refine.reviewer claude --deliver.reviewer codex,claude
```

**Scope changed.** `--agent` selects eligible workers only. **Run, model and effort are now global** across compatible roles, reviewers and consultants included. Use `--implementer.run background` for one role or `--run background` for all compatible participants. See [migration examples](skills/child-sessions/references/agoflow.md#migration). Use `--no-profile` to bypass both files on a fresh invocation.

`--auto` routes eligible questions through [autonomous mode](skills/child-sessions/references/auto.md). Use `--no-auto` to disable it. Settings grant no additional permissions. Project-enabled autonomy is announced before work and in previews.

For `$ask-agent`, effective `--auto` (including profiles) routes subsequent technical questions to the adviser until `--off`, `--no-auto`, completion, cancellation or task switch. Add `--continue` to resume work after each agreement.

## Installation

Install all skills:

```sh
npx skills add agolanov/agent-skills
```

Direct and inline calls also require child-sessions and independent-review for shared settings. Install them alongside the chosen skill. For example, for consolidation use

```sh
npx skills add agolanov/agent-skills --skill consolidating-plans child-sessions independent-review
```

After upgrading, remove installed skill directories that the Skills tables above no longer list.

The review skills share dependencies, and a window reviewer runs through `child-sessions`. Install them together:

```sh
npx skills add agolanov/agent-skills --skill \
  review-fix-loop independent-review child-sessions
```

Install `ask-agent` with its launch and settings dependencies:

```sh
npx skills add agolanov/agent-skills --skill ask-agent child-sessions independent-review
```

`dual-consult` starts its two consultants through `child-sessions`, whose launch settings check lives in `independent-review`; install them together:

```sh
npx skills add agolanov/agent-skills --skill dual-consult child-sessions independent-review
```

## Runtime support

Use existing Git, agent CLIs and shells; the skills do not install runtimes or change profiles. Resolve the installed child-sessions helper by absolute path: its Bash entrypoint is self-contained, while native Windows uses `child-session.ps1` through installed PowerShell (see [platform runtime](skills/child-sessions/references/platform-runtime.md)). `runtime-dir` supplies artifact paths and `capabilities NAME` supplies supported controls. Plain terminals keep brief/status waiting; questions need direct attention in the visible window, and dialog counts are not observable.

Current focused checks use Linux Git 2.43.0, Bash 5.2.21 and tmux 3.4, and actual native PowerShell 7.6.9 Core/.NET 10.0.14 processes on Windows. Windows PowerShell 5.1 import/status compatibility is checked separately; it is not a universal floor. Synthetic terminal transports exercise process/argv/status behavior, not visible terminal or paid-agent acceptance. Native macOS and native Windows herdr remain unverified here; stock macOS shell/ps/Terminal interfaces are audited. See the ignored local test notes when available for exact commands and acceptance coverage.

Review and delivery gates use [ordinary Git evidence](skills/independent-review/references/checkout-state.md): HEAD, raw NUL status and both binary diffs, real exits and byte comparisons before/after. Failed evidence never means clean. These checks have ignored-file, untracked-content, Git flags/normalization, nested-repository and transient-write limits; they do not prove every filesystem byte stayed unchanged. The retained Python helper is optional compatibility. Native Windows reviewer I/O uses ordinary PowerShell process/file APIs and JSON parsing, with producer exit separate from extraction errors; no jq or Python is required there.

## Refinement

In Codex, invoke a skill with `$`; in Claude Code, use `/`. For example:

```text
$review-fix-loop
$review-fix-loop --reviewer claude --reviewer.effort xhigh
$review-fix-loop --reviewer codex,claude
$review-fix-loop --reviewer.run window
$independent-review
$independent-review --reviewer codex,claude
```

The independent reviewer reviews; the implementing session decides findings and fixes them. The cycle commits task state and fixes per round on the task branch; the user squashes afterwards. See [review-fix-loop](skills/review-fix-loop/SKILL.md) for the cycle, skill composition, scope and completion rules, and the [review wrapper](skills/independent-review/references/review-wrapper.md) of `independent-review` for what the reviewer receives: the reviewer runs its system's native review tool (Codex `codex review`, Claude `/code-review`), and the session derives the verdict from its report.

[Launch settings](skills/independent-review/references/launch-settings.md) defines work categories, discovery and evidence. Review defaults to the system opposite the checked worker or direct caller in the background. Use `--reviewer.run window` for a shared review window placement and `--reviewer.claude.effort medium` to change only Claude review. Missing dependencies stop the workflow.

## License

[MIT](LICENSE)
