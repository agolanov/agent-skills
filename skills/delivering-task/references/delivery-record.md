# Delivery record

Use child-sessions' [handoff record](../../child-sessions/references/handoff-record.md) for its format, life and authority.

## Facts

```text
Invocation: <UTC ISO 8601 to the second when this record was created> <new|resume>
Main checkout: <absolute path>
Main branch: <name>
Layout: <tracked|separate docs|ignored>
Merge: <merge|no-merge>
Queue: <None|absolute state file>
Project rules: <absolute paths, comma-separated|None>
Pending return: <none|verify mismatch|follow-ups correction|main moved to <full SHA>|merge candidate <full SHA>|independent rebase onto <full SHA> carrying <old base>..<old endpoint>>
Independent rebase from: <archived status path|None>
Landing state: <absolute landing state file|None>
```

The record's `Run:` is the brief's `Branch:` exactly (under `--checkout main`, the derived name: [Checkout mode](checkout-modes.md#checkout-mode) 2), `Checkout:` the task worktree. Keep root Git boundary outputs in a fresh directory outside Git: `Root evidence:` names that directory, where Accept adds its own outputs. `Reopen:` holds the one reopen shared by silent exit and dead-before-send, or the run contract's one non-window restart. Returns are not limited to one: `Return to worker:` holds the latest archived status path and `Pending return:` its reason. `Independent rebase from:` names the status archived when Merge 1 sent the independent-rebase return, kept until Verify 1 accepts the rebased branch. `Landing state:` is the [landing](landing.md#landing-state-file) state file of Merge 1, written as soon as that file exists and before any return; its name carries the landing's token, so a resumed Accept finds and releases its reservation by it. Like every fact here it is checked before use, and before anything is written by it: the path must be `<runtime>/<slug>-landing-<token>.md` in this run's runtime directory, `<slug>` the brief's `Branch:` made safe as the landing makes it and `<token>` 32 hexadecimal characters, and the file must name the brief's `Branch:` and the record's `Main checkout:`; a disagreement stops the phase, naming both values. A record without these two lines reads them as `None`. Keep Report carries (announced non-window place, Worktree 2's nonzero count lines, open fallback, missing send, dialog counts or `dialogs not observable`, reopen and reason, the landing's report facts), Decisions and Told the user current as facts change.

Keep the [snapshot](../../child-sessions/references/run-contract.md#brief) with the run across handoffs.

Write Merge from effective intent and retain the selecting key and origin in Report carries. Check authority independently at Merge.
