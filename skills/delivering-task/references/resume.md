# Resume delivery

Use these checks in Preflight 2, before changing any runtime files. Queue preflight checks all resumed units before starting any.

## Identity and settings

Require the prior brief with `Written by: delivering-task`. Otherwise stop and suggest finishing with the original catalog. Verify the absolute task and spec, branch, checkout and recorded base against the request, registered worktree and branch history. Require the original place, window name if applicable, implementation mode, launch settings, reviewer settings and reviewer run. Outside inline verify [Launch words](../../child-sessions/references/handoff-record.md#authority) against the handoff.

Keep the [saved snapshot](../../child-sessions/references/agoflow.md#entry) and [launch settings](../../child-sessions/references/run-contract.md#launch-command) for each participant. Match explicit choices against their recorded values, including reviewer overrides in Pending. Compare systems separately from executables. Omitted choices and new defaults never replace recorded ones. Stop on missing, ambiguous or conflicting evidence and show the discrepancy.

For older briefs read `Execution mode:` as implementation mode (inline means solo). Infer an absent Reviewer agent as the opposite system. Record the [replacement place](../../independent-review/SKILL.md#assignment) for a legacy reviewer subagent in the brief when continuing.

## Merge intent

Use an explicit merge choice (including one forwarded by the caller), then the brief’s `Agoflow:` merge intent, then the prior handoff’s `Merge:`. If none exists, inherit delegated intent. For standalone work use the original merge default only for pre-Agoflow briefs, otherwise request an explicit choice.

Report the source. Stop on conflict with the caller’s required intent and suggest a matching choice at the caller. Check integration authority separately.

## Continue

At Worktree 3 preserve current work and apply [Resume repair](continuation.md#resume-repair). Record merge intent and source in Agoflow and Origins, and mirror intent in the new handoff. Archive any old status to an unused suffix. Append to the brief:

> Continue from the current state of the checkout: read git log and record the ordinary Git evidence and verify checkout/branch/HEAD first.

Outside inline, archive the prior handoff as `<file>-old-<n>` with the first free suffix. Start a new record with `Invocation: <time> resume`, the brief’s launch words and fresh reopen, return and wait fields. Carry forward only an active [landing](delivery-record.md#facts) after verifying its identity. Earlier archives belong to the previous invocation.
