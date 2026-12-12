# Run Elsewhere

For a non-inline fixer act as a [thin launcher](../../child-sessions/references/run-contract.md#thin-launchers). The child performs steps 1–5 inline. Relay questions and report its result.

- **Inputs.** Resolve scope and prerequisites per step 1. For a [resume](loop-record.md#resume) pass the original record and scope.
- **Worker.** Resolve review/fixer by the most demanding step with scoped overrides. Name the window `loop-<slug>` from the branch or short HEAD, replacing characters outside `[A-Za-z0-9_-]` with `-`.
- **Brief.** Include the [snapshot](../../child-sessions/references/run-contract.md#brief), owner and reviewer assignments, absolute loop record path (new or resumed), checkout, branch, fixed base, target, related code, requirements, task paths, checks with working directories and sources, unavailable coverage and [suite evidence](../../independent-review/references/checkout-state.md#run-and-hand-off-a-suite). Authorize only the task-state commit and one fix commit per round.
- **Result.** `STATUS: done` for `clean` or `clean except disputed`, `STATUS: failed` for `blocked: <reason>`. Review holds the absolute loop record path and step 5's report; Checks its checks, merge-candidate ones pending; Commits its commits; Out of scope its candidates. Report them as this skill's report, with the launch evidence.
- **Disputed completion.** Under `--auto`, when the child ends `clean except disputed` and this session is the first session, apply auto.md's [`CLEAN EXCEPT DISPUTED`](../../child-sessions/references/auto.md#deciding) rule before reporting; a launcher that is itself a child leaves the question in its report.
