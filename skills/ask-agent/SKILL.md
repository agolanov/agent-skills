---
name: ask-agent
description: Delegates a pending technical question to joint consideration by the current agent and one independent adviser. Use when the user wants a second opinion, a joint technical recommendation or recurring task questions handled without restating the context.
---

# Ask Agent

`$ask-agent` resolves the pending batch and pauses. `$ask-agent --auto --continue` also handles later questions in this task and resumes authorized work after agreement.

## Routing

1. Standalone `--off` clears task routing and returns, even if inactive. Follow [Agoflow](../child-sessions/references/agoflow.md#entry) for initialization, inspection, trust, profiles and settings. Reject `--no-save` with `--name` or `--transcript`.
2. Take an explicit question if given. Otherwise recover all related pending questions from the conversation and project, including constraints, dependencies and prior decisions. Keep settled choices unless evidence changed. Ask only for unrecoverable context or a missing one-shot question.
3. Effective `--auto` keeps routing and options in session for this goal, even before any question. Use the name once. Start a new batch for later questions, including follow-ups. Clear on completion, cancellation or task switch. One-shot calls and deadlocks preserve routing. `--no-auto` clears it and runs once. Only explicit `--continue` authorizes resuming for this call and its armed batches. `--no-continue` disables it.
4. Apply the governing workflow first. Refer user-only questions directly to the user, including unresolved goals, personal preferences, trust, permissions and reserved approvals. Consult on technical choices. A proposal changing behavior, scope, requirements or a locked specification requires explicit approval even with continuation. Advice grants no authority for external actions.

## Exchange

The caller participates. Before first contact retain its preferred design and short rationale (or uncertainty) in caller-only session context. Never include this note in the initial brief.

- Resolve one ask worker with `--agent opposite|same|claude|codex` (default opposite the [caller](../independent-review/SKILL.md#session-system)), `--run background|window` (default background), and [defaults for the selected worker](../independent-review/references/launch-settings.md#roles) (Claude `advanced/xhigh`, Codex `premium/high`) unless overridden. Announce effective routing, worker and sources. Keep parent settings unchanged.
- Launch through installed [child-sessions](../child-sessions/SKILL.md) with a unique batch name in runtime-dir. Use the [run contract](../child-sessions/references/run-contract.md) brief identity, settings snapshot and writing-worker permissions throughout. Give full project access without extra restrictions. Replace Skill and Arguments with Work (neutral question). Set Nested agents to none and Auto to the caller’s general autonomy only (no for ask routing alone).
- **Authority:** inspect and advise only. No project edits, commits, external actions, user questions or delegation. Allow window status writes. Share only relevant sanitized facts, options, constraints, binding decisions and evidence locations. Request an independent choice with evidence, consequences and objections.
- **Background.** Request a final message without status or reply paths. Use a fresh [recording](../child-sessions/references/background.md#background-recording) per turn. Require successful completion, zero producer exit, consistent session ID and nonempty final answer (Claude’s last result event must succeed, Codex uses stdout.log). Resume with `--resume` and that ID.
- **Window.** Warn about permission dialogs. Follow open, capabilities, startup, wait and dialogs. Use blocked status for intermediate positions requesting the caller’s response. Treat these as exchange turns, never new questions. Relay directly if send is unavailable. Request done after the caller confirms agreement or declares deadlock, then close the owned window. Silent exit (wait exit 3) means session loss.
- Record producer exits, IDs and settings evidence in runtime storage. On launch failure, invalid reply, denied status write or session loss, report and stop without restarting, substituting, deciding alone or resuming work.

After the independent answer **always send a second message**, even on agreement. Give the original choice and rationale, assessment of the reply, new options if any, and current position. Require the adviser's response. Resolve objections using project evidence. Favor sound architecture, simplicity, reliability and maintainability. Replace prior work when warranted. Never choose a workaround solely to preserve sunk cost.

Continue without a round limit until both explicitly endorse the same design, scope and consequences for every question. On repeated objections without new evidence or viable options, report settled points, remaining alternatives and the missing decision. Stop without saving a joint decision or continuing.

## Decision and report

By default save `docs/superpowers/decisions/YYYY-MM-DD-<slug>-decision.md` in the project language (English fallback). Derive a slug or take `--name` as one safe filename component. Include Question, Context, Decision with rationale, Rejected alternatives with brief reasons, Consequences and Status.

Use **Accepted** on explicit user approval or when continuation authorizes the full decision within existing scope. Otherwise use **Proposed**. On later explicit approval in this conversation change only Status if the file still matches the saved bytes retained by the caller. Preserve edited or unverifiable files and report the discrepancy.

`--transcript` adds the sibling `YYYY-MM-DD-<slug>-transcript.md` with exchanged messages in order. Exclude secrets and private notes everywhere. `--no-save` skips both artifacts. Reject linked directories and unsafe paths. Check all destinations first and create exclusively. Never overwrite a collision or commit artifacts. On failure report the decision and actual saved paths and pause.

In the user's language briefly state the joint choice and why, alternatives rejected and why, material consequences and saved links. Warn when untracked output could affect clean checkout checks. Include the child settings check (requested and observed model and effort with sources, naming unverified fields). Report before resuming. Unless continuation is enabled and authorized, pause for the user.
