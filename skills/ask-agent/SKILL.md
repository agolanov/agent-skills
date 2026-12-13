---
name: ask-agent
description: Delegates a pending technical question to joint consideration by the current agent and one independent adviser. Use when the user wants a second opinion, a joint technical recommendation or recurring task questions handled without restating the context.
---

# Ask Agent

`$ask-agent` resolves the pending batch and pauses. `$ask-agent --auto --continue` also handles later questions in this task and resumes authorized work after agreement.

## Routing

1. Handle standalone `--off` by clearing task routing and returning, even if inactive. Reject mixed uses. Follow [Agoflow](../child-sessions/references/agoflow.md#entry) for initialization, inspection, trust, profiles and settings. Reject `--no-save` with `--name` or `--transcript`.
2. Take an explicit question if given. Otherwise recover all related pending questions from the conversation and project, including constraints, dependencies and prior decisions. Keep settled choices unless evidence changed. Ask only for unrecoverable context or a missing one-shot question.
3. With effective `--auto`, remember routing and options for this user goal in session context, even with no question yet. Apply the name only once. Start a fresh batch for later questions including follow-ups. Clear on completion, cancellation or unrelated work. `--no-auto` clears and runs once. Never enable continuation through a profile or auto. Only explicit `--continue` enables it for this call and its armed batches. `--no-continue` disables it. A new one-shot invocation leaves an armed mode unchanged for later questions. Deadlock pauses the task without clearing routing.
4. Apply the governing workflow first. Refer user-only questions directly to the user, including unresolved goals, personal preferences, trust, permissions and reserved approvals. Consult on technical choices. A proposal changing behavior, scope, requirements or a locked specification requires explicit approval even with continuation. Advice grants no authority for external actions.

## Exchange

The caller participates. Before first contact retain its preferred design and short rationale (or uncertainty) in caller-only session context. Never include this note in the initial brief.

- Resolve one ask worker with `--agent opposite|same|claude|codex` (default opposite the [caller](../independent-review/SKILL.md#session-system)), `--run background|window` (default background), [premium/high](../independent-review/references/launch-settings.md#roles) unless overridden, e.g. `--model advanced --effort high`. Announce effective routing, worker and sources. Keep parent settings unchanged.
- Use installed [child-sessions](../child-sessions/SKILL.md) and its [run contract](../child-sessions/references/run-contract.md), including runtime-dir, a unique batch name, launch settings snapshot, Auto and standard writing-worker permissions throughout. Give the adviser full project access like the caller. Add no technical restrictions. Use the run-contract brief identity and snapshot. Replace Skill and Arguments with Work (the neutral question and independent assessment below). Set Nested agents to none. Auto reflects only the caller’s general autonomy (no for ask-only routing). In the brief state **Authority** — inspect the project and return advice only. No project edits, commits, external actions, user questions or further delegation. In a window allow writing the assigned runtime status. Send only relevant sanitized facts, options, constraints, binding decisions and evidence locations. Request an independent choice with evidence, consequences and objections.
- **Background.** Omit status and reply paths. Request the answer as the final message. Follow [background recording](../child-sessions/references/background.md#background-recording) for each turn with a fresh run directory. Require successful completion, zero producer exit, confirmed same session ID and nonempty final answer (Claude last successful result event, rejecting an error final event, or Codex final answer in stdout.log). Continue with `--resume` and that ID.
- **Window.** Warn about permission dialogs. Follow open, capabilities, startup, wait and dialogs. Ask for intermediate replies in blocked status, with the position and a request for the caller's response. Archive before continuing the same live conversation. Use direct attention to relay instructions if send is unavailable. Treat blocked replies as exchange messages, never as new questions. Request done after the caller confirms agreement or declares deadlock. Close the owned window on either completed outcome. A silent exit (wait exit 3) is session loss, never reopen.
- Check each reply and available tool records for unexpected adviser edits. Preserve and report any such changes and stop. On failed launch, invalid reply, denied status write or lost session, report the cause and stop. Never retry with a substitute, decide alone or resume work. Keep producer exits, IDs and settings evidence in runtime records.

After the independent answer **always send a second message**, even on agreement. Give the original choice and rationale, assessment of the reply, new options if any, and current position. Require the adviser's response. Resolve objections using project evidence. Favor sound architecture, simplicity, reliability and maintainability. Replace prior work when warranted. Never choose a workaround solely to preserve sunk cost.

Continue without a round limit until both explicitly endorse the same design, scope and consequences for every question. On repeated objections without new evidence or viable options, report settled points, remaining alternatives and the missing decision. Stop without saving a joint decision or continuing.

## Decision and report

By default save `docs/superpowers/decisions/YYYY-MM-DD-<slug>-decision.md` in the project language (English fallback). Derive a slug or take `--name` as one safe filename component. Include Question, Context, Decision with rationale, Rejected alternatives with brief reasons, Consequences and Status.

Use **Accepted** on explicit user approval or when continuation authorizes the full decision within existing scope. Otherwise use **Proposed**. On later explicit approval in this conversation change only Status if the file still matches the saved bytes retained by the caller. Preserve edited or unverifiable files and report the discrepancy.

`--transcript` adds the sibling `YYYY-MM-DD-<slug>-transcript.md` with exchanged messages in order. Exclude secrets and private notes everywhere. `--no-save` skips both artifacts. Reject linked directories and unsafe paths. Check all destinations first and create exclusively. Never overwrite a collision or commit artifacts. On failure report the decision and actual saved paths and pause.

In the user's language briefly state the joint choice and why, alternatives rejected and why, material consequences and saved links. Warn when untracked output could affect clean checkout checks. Include the child settings check (requested and observed model and effort with sources, naming unverified fields). Report before resuming. Unless continuation is enabled and authorized, pause for the user.
