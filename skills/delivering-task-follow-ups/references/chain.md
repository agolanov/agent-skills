# Chain

Once the batch reached main as SKILL.md's [Chain](../SKILL.md#chain) says for the run's checkout mode, from main, run the selected Brief and Plan tasks. Brief tasks go directly to delivery; Plan tasks go through Plan and refine first. A failed task stops at its first incomplete phase, and the other tasks continue.

### Nested calls

Follow child-sessions' [nested-call setup](../../child-sessions/references/nested-calls.md#setup) and [cycle](../../child-sessions/references/nested-calls.md#cycle). Supply the absolute skill/arguments, the project checkout, today's authority for that skill's windows, documents and commits (including merge to main and cleanup for delivery), and `Auto` from this invocation.

Use call paths `<runtime>/follow-ups-<slug>-<phase>-brief.md` and `<runtime>/follow-ups-<slug>-<phase>-status.md`. Derive the slug from the first argument's file stem or directory name, replacing each character outside `[A-Za-z0-9_-]` with `-`, and after [generation](../SKILL.md#next-generation) 1 append `-g<generation>`. The phase is `plan-<k>` or `refine-<k>` in brief order, `deliver` or `deliver-2`. Expected worker identities are `plan-<brief stem>`, `refine-<plan stem>`, and the document's stem for one delivery. For a delivery queue use [the queue check](../../child-sessions/references/nested-calls.md#check-before-acting).

Take the requested fields together from each call's Report and retain its status path for diagnostics. Keep Decisions, Prepare/Accept counts, inline worker/fallback details and wait/dialog evidence for the final report.

### Plan and refine

For each Plan task, in brief order, one task at a time, since the user answers each planner's questions in its window; with no Plan task this section is skipped:

1. **Plan.** Nested call `planning-task-docs <brief>`, with plan/planner settings and plan language from the snapshot. Read from its Report the task's spec and plan paths.
2. **Refine.** Nested call `refining-task-docs <plan>`, with refine/refiner and refine/reviewer rules from the snapshot. It adds the plan's spec by its own matching rules. Read from its Report each document's mark state (its new `Review:` line, `fresh, context only` or `not marked: <why>`) and the open findings.

A nested call that ends `failed`, or `blocked` without the user's answer, ends that task's chain, recorded with the skill and its reason. Nothing a phase left (window, status, documents) is undone. A refine whose Report leaves the plan `not marked` ends the chain too, with the open findings it names: an unreviewed plan is not delivered. Go on with the next task.

### Deliver

In Select order take each Brief and each Plan with a new or fresh review mark. Carry deliver/implementer and deliver/reviewer rules to `delivering-task <document>...`. Require worktree and merge. For a multi-document group require independence true (default it to true here). Stop before dispatch on effective false including profile false or `--no-independent`. Always honor declared dependencies.

Keep solo and auto together. For mixed direct or subagents, send eligible documents first with that mode and the others with auto as `deliver-2`. For one kind use one call, applying auto where ineligible. Check both calls before starting either. Send queue fields only to actual queues, independence true for groups and positive parallel limits only to window queues. On serial queues report and skip a profile limit and reject an explicit one. Reject explicit queue-only options when no queue is possible.

A `**Depends on:**` line naming a document of the other call puts that call first, and a document of the second call is held, not started, when a prerequisite in the first call is not verified as delivered on main after that call or when it depends on a held document; dependencies between documents of the second call stay the queue's; dependencies both ways go to the user (under `--auto`, routed by [auto.md](../../child-sessions/references/auto.md#deciding)). A first call that ends with main suspect (a failed post-merge check, the queue's integrity stop) leaves the second call unstarted. For several documents use the shared [queue cycle](../../child-sessions/references/nested-calls.md#cycle) and [queue phase rules](../../delivering-task/references/queue.md#phase-agents). Read from its Report, for each document, the merge SHA or ready branch, or its state with the worktree and branch it kept; the follow-ups path and count; and the settings lines. With no task to deliver, go to [Next generation](../SKILL.md#next-generation).
