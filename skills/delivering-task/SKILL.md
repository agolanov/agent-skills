---
name: delivering-task
description: Takes one or more task documents (a plan, a spec with one plan, a task brief, or a directory of them) through implementation and cross review to a merge into the main branch and cleanup, recording follow-ups, several documents as a dependency-ordered queue. Use when tasks are ready to implement and should be executed, reviewed and merged, or, with `--no-merge`, left as reviewed branches.
---

# Delivering Task

Follow [Agoflow](../child-sessions/references/agoflow.md#entry) before preflight for `--init [project]`, inspection (`--help [ROLE]`, `--profiles`, `--show-profile NAME`, `--dry-run`) and settings (`--profile NAME`, `--no-profile` or inherited).

`delivering-task <document|directory>... [--implementer codex] [--implementer.run window|inline|subagent|background] [--implementer.mode auto|solo|subagents|direct] [--reviewer claude]` uses deliver/implementer and deliver/reviewer.

The worker implements, reviews and commits tracked follow-ups. The root verifies the result, records other follow-ups and integrates only on success. Preserve artifacts on failure.

- **One document.** Default to window and worktree. Allow branch or main checkout, spec for a plan, branch override only for a task branch and resume with the recorded checkout.
- **Several documents or a directory.** Use [Queue](references/queue.md) with one wait holder. Require worktree and reject per-document spec, branch and resume.

Report merge intent separately from authority. A direct delivery request authorizes ordinary integration unless withheld. Delegates need the caller’s authority. Check before integration or starting on main. Disabled merge from any source leaves a ready branch and rules out main.

For Git checks and continuations, including in child briefs, follow the [checkout evidence and path rules](../independent-review/references/checkout-state.md#direct-use-preflight). Stage and commit only owned paths.

With `--auto`, apply [Deciding](../child-sessions/references/auto.md#deciding) to questions, set `Auto: yes` in the brief and include `## Decisions` in the report.

## Phases

- **`Phase: prepare`.** Open [Prepare](references/prepare.md) only. Launch a window or write the deferred non-window start. Publish the phase result with its handoff path, then end for the caller.
- **`Phase: accept`.** Open [Accept](references/accept.md) only. Start from the record and current worker evidence. Publish a wait after a reopen or return, a blocked question or the terminal result, then end for the caller. The caller owns the wait and starts or continues non-window workers.
- **Direct.** In this session perform [Prepare](references/prepare.md), [Wait](references/wait.md) and [Accept](references/accept.md). When the worker place resolves to `inline`, follow [Inline](references/inline.md) instead.
- **Queue.** Follow [Queue](references/queue.md), including its [phase-agent path](references/queue.md#phase-agents) when the prompt names a phase.

A continuing phase keeps its run and answers from the caller. For phase calls follow the [phase endings](../child-sessions/references/nested-calls.md#phase-endings). Arguments, answers and integration authority come from the current session's context and the caller's phase prompt. The [delivery record](references/delivery-record.md) carries facts. Accept compares authority before taking action.

## Preflight

[Prepare Preflight](references/prepare.md#preflight) resolves the document and validates dependencies before checkout or launch.

## Implementation mode

[Prepare Implementation mode](references/prepare.md#implementation-mode) chooses the execution skill and role.

## Checkout mode

[Checkout modes](references/checkout-modes.md#checkout-mode) defines branch and main modes and their refusals.

## Worktree

[Prepare Worktree](references/prepare.md#worktree) creates the checkout or hands off to resume.

## Brief

[Prepare Brief](references/prepare.md#brief) writes the worker's instructions and identity.

## Launch

[Prepare Launch](references/prepare.md#launch) starts the worker or gives the caller its launch recipe.

### Window

[Launch a window](references/prepare.md#window).

### Subagent and background

[Start or defer a non-window worker](references/prepare.md#subagent-and-background).

### Record

[Complete the launch record](references/prepare.md#record).

## Wait

[Wait](references/wait.md#wait) routes questions and passes an event to Accept.

## Events

[Accept Events](references/accept.md#events) reads evidence and routes the event.

## Verify

[Accept Verify](references/accept.md#verify) verifies the worker's completed report.

## End

[Accept End](references/accept.md#end) handles follow-ups and reports a ready branch or proceeds to Merge.

## Merge

[Accept Merge](references/accept.md#merge) checks the live base, integration authority and affected paths.

## Cleanup

[Accept Cleanup](references/accept.md#cleanup) closes and removes owned resources after integration.

## Inline

[Inline delivery](references/inline.md#inline) applies the worker brief in this session.
