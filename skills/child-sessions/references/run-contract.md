# Run contract

One contract for every child outside `inline`: the parent writes a brief, starts the child in its place, waits for the status file, answers or relays the child's questions and reads its report. A `window` runs through [SKILL.md](../SKILL.md) unchanged; this file adds `subagent` and `background` and the rules all three places share.

**Ask Agent exception.** The [adviser](../../ask-agent/SKILL.md#exchange) is one worker (opposite by default). Its assignment is advice, never a recursive skill invocation. Use writing-worker permissions for all launches and resumes. Background advice uses the recorded final message instead of a status file. For Earlier runs, use successful background recording verification for the latest turn in place of terminal status for these statusless briefs. Only window advice uses blocked and done status. For both places stop on failure or session loss, without a restart or fresh child.

## Places

| Value | Place |
|---|---|
| `inline` | the current session does the work itself |
| `subagent` | a native subagent of the current session's host (Claude Code's agent tool, Codex subagents); always the same system as the session that starts it |
| `background` | a separate non-interactive CLI process (`claude --print`, `codex exec`, `codex review -`) started by the current session; not visible; either system |
| `window` | a visible interactive session through `child-sessions` (herdr, else tmux, else the native terminal); either system |

Apply [Agoflow](agoflow.md) to each participant. Global run, model and effort reach every compatible role. A role prefix limits the choice to that participant.

- A skill whose root only prepares, waits and verifies (the planner's, the implementer's) keeps its root in the calling session and moves only the worker.
- A skill whose root is its worker (`review-fix-loop`, `delivering-task-follow-ups`, the orchestrators) moves as a whole: the calling session becomes a **thin launcher**, which writes the brief, waits, relays questions and reports the child's result.
- Any skill can be run as a whole outside `inline` by its caller, a parent skill or the user's words, through this contract.
- The user's words set places as keys do ("run the plan without a window", "let Codex review it in a window"): the session maps them to keys and announces the mapping.

**System.** Workers default to the caller’s [session system](../../independent-review/SKILL.md#session-system). Roleless agent selects only workers. Review defaults to the opposite of the checked worker. Keep both consultants. Resolve system and place together before filtering other settings.

### Launch command

A command selects the executable for a system already chosen. Use one literal executable on PATH or an executable path (`[A-Za-z0-9._/+-]`, also `\` and `:` on native Windows), without options, credentials or shell evaluation. Apply [wrapper rules](agoflow.md#selecting-a-codex-account-through-a-wrapper) from discovery through runtime evidence.

At the helper only, translate `--agent codex --codex.command codex-avc --codex.daemon off` to `--agent codex:codex-avc --codex-daemon off`. Only Codex through `open` or `run` takes this flag. Default `off` adds `--no-daemon`, `auto` omits it. Elsewhere skip broad daemon preferences with a reason and refuse targeted ones.

Record each launch choice in the worker brief or reviewer `Assignment:`. Reuse it for retries, reopen and resume, including `run --resume`. Keep the saved daemon even if the command changes. Refuse an explicit change to that value. For pre-Agoflow runs retain the existing recovery rules and default an omitted daemon to off.

Check required settings before dispatch. If missing or inconsistent, report the gap and stop. Reject invalid input at preflight. During an active attempt use the caller’s launch failure rules. Suggest the saved value for a conflicting explicit option. Preflight spends no attempt.

## Brief

Write the brief by [brief-writing.md](brief-writing.md), outside the checkout under child-sessions' `runtime-dir` ([platform-runtime.md](platform-runtime.md)), with an absent status path beside it; its `Terminal controls:` item belongs to `window` only. A run-contract brief opens with these identity lines, paths absolute:

```text
Skill: <absolute SKILL.md>
Agent: <system[:command]>
Codex daemon: <off|auto, only for Codex open/run>
Arguments: <inputs and workflow arguments for this call>
Checkout: <absolute>
Authority: <what the child may write, commit and decide>
Place: <window|subagent|background>
Auto: <yes|no>
Status file: <absolute>
Nested agents: <the line of launch-settings' Nested agents, with the rows the child's work uses>
```

Consume this placement once. After the launch lines include the snapshot:

```text
Agoflow: profile "max" (invocation), phase deliver, role implementer
Origins: auto (invocation), agent (invocation), model (max), effort (invocation)
Pending: deliver.reviewer.agent [codex,claude] (quality), model premium (max), effort medium (invocation)
```

Keep the profile chain, field origins, skips, command and autonomy sources. For project-enabled autonomy name the project file and selected and defining profiles. Pass remaining rules, mappings and fallback choices for future roles with their original priority. Quote configuration values and identifiers as single-line data. Concrete launch lines govern this worker. Keep provenance separate from runtime evidence.

- The child reads `Skill:` completely and performs that skill `inline` in its own session with `Arguments:`, adding `--auto` when `Auto: yes` (the parent writes `yes` when its own run has `--auto`), and then follows [auto.md](auto.md) as a child; with `Auto: no` it asks as the skill says. `Authority:` bounds what it writes, commits and decides. It writes the status file by [status-file.md](status-file.md).
- A skill's own brief template is a run-contract brief too. Its identity block carries `Place:` and `Auto:`; its Work replaces `Skill:` and `Arguments:`. Its explicit `Authority:` line, or its explicit Work, Ownership and boundary instructions together, supplies the authority bound. These instructions must agree. An omitted label grants no additional authority.
- A subagent's last message lands in the parent's context: the brief tells it to end with the status file's first line only.

## Thin launchers

When a whole skill moves outside `inline`, the child does the work. The parent follows the caller's `Run elsewhere` parameters.

1. **Prepare.** Resolve the installed [entrypoint](platform-runtime.md), private `runtime-dir`, checkout, inputs and scope. Apply [place selection](#places), [refusals](#refused-combinations) and the caller's local limits before launch.
2. **Settings.** Resolve the role, model and effort by [precedence](../../independent-review/references/launch-settings.md#precedence). An explicit `cli-default` omits that field. Resolve the owner separately from pending participants. Stop if the chosen place cannot supply the resolved pair.
3. **Brief.** For local name `<name>` use `<runtime>/<name>-brief.md`, `<runtime>/<name>-status.md` and a fresh `<runtime>/<name>-run-<n>` per background start. Refuse a live window of that name. Check [earlier runs](#earlier-runs) before archiving files as `<file>-old-<n>` with the smallest unused number. Write the [brief fields](#brief), [launch settings](../../independent-review/references/launch-settings.md#record), inputs and caller's reporting/completion rules. Include the local question payload. The child writes status before ending each turn and returns its exact first line.
4. **Launch and relay.** Use [Launch and wait](#launch-and-wait) and [Questions and continuation](#questions-and-continuation). In an interactive window the child may ask the caller's local questions directly unless under `--auto`. Otherwise it writes blocked Questions with options and recommendation. Show them verbatim or use [auto routing](auto.md#deciding), then continue the child.
5. **Report.** On done or failed, give the local result and [settings line](../../independent-review/references/launch-settings.md#child-settings-check) with the role and sources. Include each background producer exit and session ID, and all decisions under `--auto`. Apply the caller's final checks and decisions before closing a successful owned window. Preserve failed or unaccepted work and evidence.

## Earlier runs

Before archiving old files, check whether another run still uses them. Treat these as possibly live:

- A `subagent` or `background` brief with a missing status or a first line other than `STATUS: done` or `STATUS: failed`.
- A run directory with `launch.time` or `wrapper.identity` and no valid [completed recording](background.md#background-recording).
- A legacy directory with neither field and no `producer.exit`.

Show the paths and ask the user whether the earlier run ended, including under `--auto`. Rename only on confirmation. Otherwise stop and name the files.

## Launch and wait

Every place starts the child with the window's prompt:

```text
Read the brief at <absolute brief> completely and carry it out.
```

**Lean launch.** A new Claude CLI worker uses Claude Code's normal MCP discovery in its checkout. Pass `--no-chrome` as `open --cli-arg --no-chrome` in a window or in the background recipe's `cli_args`. Omit it when the task needs the browser. The flag controls Claude in Chrome. Other configured MCP servers, including browser servers, follow Claude's settings. Use that child's original launch words on reopen, retry and resume. Use the brief's `Launch words:` line when present and check it against the [handoff record](handoff-record.md#authority) when one exists. Existing records that filtered MCP still do so. Codex loads its own configuration, and native subagents use the host's available tools. Independent-review supplies its own reviewer arguments.

Claude applies the MCP settings available in the launch checkout. A fresh worktree or clone may lack another checkout's local approval or disable settings. In print mode Claude can start project servers without an interactive approval prompt.

- **`window`:** [SKILL.md](../SKILL.md) as today: `open`, Startup, [Wait](../SKILL.md#wait), Dialogs and the single reopen after a silent exit.
- **`subagent`:** start a fresh agent with the host's agent tool ([Host mechanisms](#host-mechanisms)): the prompt above, no parent history, the host's normal tool set, and the pair of [Settings](#settings). For an orchestrator's phase agent, use its whole phase brief from [Nested calls](nested-calls.md#briefs) instead of that prompt, with the pair launch-settings' [Nested agents](../../independent-review/references/launch-settings.md#nested-agents) gives phase agents. It starts in the parent's working directory; the brief's `Checkout:` is where it works. Wait with the host's wait tools until it ends; it writes the status file before it ends.
- **`background`:** follow [Background recording](background.md#background-recording) for launch, wait selection and completion.

Keep the [quiet wait](../SKILL.md#wait).

After completion, dispatch the exact [status](../SKILL.md#exits-and-statuses). For a block, follow [Questions and continuation](#questions-and-continuation). A child ending without valid status gets one restart via that same section, with this message:

> Your turn ended without a status file. Continue from the current state of the checkout: read git log and git status first.

On a second silent exit, report the producer exit, stderr and run directory and preserve the checkout. A launch exception or CLI usage error before a session ID is issued gets no restart. Report the actual error.

### Background recording

Follow [Background recording](background.md#background-recording) for a background start or resume.

### Completion-marker fallback

For a marker-based wait, use [Completion-marker fallback](background.md#completion-marker-fallback).

## Child environment

Window and background helpers remove only their fourteen named parent-session metadata variables from the child launch environment. Matching is case-sensitive on POSIX and case-insensitive on Windows. Preserve the caller's environment, other variables including `CLAUDE_CONFIG_DIR` and `CODEX_HOME`, and the literal launch arguments. Do not print credentials.

In Herdr, use the destination pane's `NO_COLOR` setting. Leave it unset when the pane has no setting.

## Questions and continuation

- A `subagent` or `background` child asks nobody directly: a question ends its turn with `STATUS: blocked`, its Questions holding the question, the options and its recommendation. In a `window` an interactive skill (brainstorming) may still ask the user in the window, except under `--auto`; any other question takes the same status.
- Without `--auto`, the parent answers within its authority or asks the user, showing the question, options and recommendation as written.
- Under `--auto`, [auto.md](auto.md) governs both sides: the child asks nobody, in a window either, and the parent routes the question by its [Deciding](auto.md#deciding) and records an answer given without the user under `## Decisions`.
- Before continuing, archive the status: rename it to `<file>-blocked-<n>` with an unused number, as for a window ([status-file.md](status-file.md)); the child writes a fresh status at the original path.
- Continue **the same child conversation** by the host mechanism of [Host mechanisms](#host-mechanisms), the answer as one message (multiline content in a file, the message naming its absolute path), then wait as at launch:
  - `subagent`: the host's message tool to the same agent;
  - `background`: use [Background recording](background.md#background-recording) with a fresh directory, the answer as the prompt, `--resume <recorded session ID>`, and the same permissions, launch words and settings;
  - `window`: child-sessions' `blocked` row.
- Otherwise start a **fresh child**: the original brief, followed by every question and answer so far and the line "Continue from the current state of the checkout: read git log and git status first.". Otherwise means no mechanism for the host, no recorded session ID, or a continuation the host refuses (its message tool returns an error, or the resume exits nonzero without a status); that fallback belongs to the same answer or restart.

## Host mechanisms

For window and background waits, host notification was observed in interactive Claude Code 2.1.322 on Linux/WSL2. It was unusable for its native subagent and unverified for print sessions. Codex host notification was unverified on 0.167.0 and 0.167.2. An unlisted host or session kind does not qualify for rung 1.

For window workers, a successful `wake` proves rung 2 for this run. A short Codex 0.167.2/tmux own-pane wake was observed on WSL2. Other platforms/backends, long Codex waits and simultaneous user typing remain unverified. Use installed host tools for subagent start, join and continuation. See [the host evidence table](host-evidence.md) for exact versions, controls, record locations and coverage limits of each mechanism.

## Permissions

First apply [project-induced permission checks](agoflow.md#trust-and-inspection) to every participant. Without the required explicit authority stop before launch without asking or falling back. A non-interactive child has nowhere to ask for a permission. A writing worker in `background` gets a window's permission arguments on every start and resume, built as `open` builds them: Claude `--permission-mode bypassPermissions`, Codex `--dangerously-bypass-approvals-and-sandbox`, or, when `CHILD_SESSION_CLAUDE_ARGS`/`CHILD_SESSION_CODEX_ARGS` is set, its whitespace-separated words without shell evaluation (a whitespace-only value means no arguments). Words the CLI refuses (for example `-a`, which `codex exec` does not take) make every start a launch failure ([Launch and wait](#launch-and-wait)). A `subagent` runs with its host session's permissions. In every place the brief's `Authority:` bounds what the child does with them. A reviewer keeps [CLI reviewers](../../independent-review/references/cli-reviewers.md)' permission rules in every place, a window included ([window reviewers](../../independent-review/references/window-reviewers.md) step 5).

## Settings

Every role keeps its launch-settings row in every place: resolve and pass the pair as [launch settings Places](../../independent-review/references/launch-settings.md#places) says, and report it by its [child settings check](../../independent-review/references/launch-settings.md#child-settings-check).

## Refused combinations

After Agoflow broad fallback refuse these combinations before work. Name the conflict and supported remedies.

- a `subagent` reviewer (`--reviewer.run subagent`), naming `background` and `window`: a native subagent has no native review command;
- a worker `subagent` of a system other than the current session's, for example `--agent codex --run subagent` from Claude Code;
- a `subagent` started by a session that is itself a subagent, where the host's subagents cannot start subagents ([Host mechanisms](#host-mechanisms)): the session checks its own agent tool and, on Codex, `[agents] max_depth` in the user's `config.toml` against its own depth (the segments of its canonical task name after `/root`). A spawn the host refuses at launch is reported as this combination, with no fallback to another place. Prepare alone starts no non-window worker and does not apply the refusal for this session being itself a subagent: judge that combination for its caller, which is never a subagent (neither outer owner supports subagent); a refused worker start is Nested calls' `launch failure`. Every other refusal stays Prepare's, including an implementer subagent that would itself start subagents;
- a place that cannot select the role's model and effort ([Settings](#settings));
- a targeted model or effort for inline, a different system inline, or a targeted command inline or on native subagents. These methods keep the host account. Report broad skips per Agoflow.

## Nested calls

When an orchestrator dispatches Prepare and Accept, follow [Nested calls](nested-calls.md).
