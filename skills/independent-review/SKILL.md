---
name: independent-review
description: Applies when committed work needs a one-off independent review by Claude, Codex or both.
---

# Independent Review

Follow [Agoflow](../child-sessions/references/agoflow.md#entry) before preflight for `--init [project]`, inspection (`--help [ROLE]`, `--profiles`, `--show-profile NAME`, `--dry-run`) and settings (`--profile NAME`, `--no-profile` or inherited).

`independent-review [commit|range] [--reviewer codex|claude|codex,claude] [--reviewer.run background|window]`

Review one committed target with the native tool, validate the attempt and preserve the checkout. A caller supplies the checkout, target and form, review kind, requirements, checks, assignment and ledger, and owns retries. Otherwise start with [Direct use](#direct-use). To continue a pending dual review, supply its absolute `state.md` path and follow [State and resume](references/dual.md#state-and-resume).

Under `--auto`, apply [auto.md](../child-sessions/references/auto.md) to questions, driver briefs, cross-check prompts and direct reporting.

## Assignment

Use review/reviewer or the caller’s phase. Default to the opposite of the checked worker (directly, the invoking session). Use `--reviewer` for system selection and one shared `--reviewer.run background|window` (default background). Reject roleless agent and system-specific reviewer placement.

Apply [eligibility](../child-sessions/references/agoflow.md#profiles-and-resolution) before validating [settings](references/launch-settings.md) for each reviewer. For example, Claude cannot review at low. Skip broad low with a reason and the next compatible effort. Refuse targeted low and suggest medium. Missing capabilities block launch.

Announce and save each `Assignment:` before launch, including the [executable](../child-sessions/references/run-contract.md#launch-command). At the first Codex window assignment, resolve the daemon from explicit choices and saved rules. Retain it across place changes, passing it only to windows. Reuse the assignment through cross-check and recovery.

On resume, announce and record any explicit shared place change. Replace a legacy subagent place with background or window, asking if unspecified. Otherwise keep saved settings unless the calling workflow allows a change.

### Session system

Identify this session's own system, Codex or Claude Code, from session identity, never from executable availability, environment variables, directory names or model guesses. Use this identity for direct opposite selection. An unknown identity is a question before anything starts.

## Review coverage

This rule selects what the context file's `Requirements` names ([The context file](references/review-wrapper.md#the-context-file)): the task's requirements, changed code and relevant dependencies, with the files or sections that define that scope and its shared invariants, named completely with their exact sections. A reference does not make unrelated content required reading. A user's request for whole-document reading stays a requirement.

## Review wrapper

Every native attempt carries the wrapper and a context file `<attempt dir>/context.md`, both filled by [review-wrapper.md](references/review-wrapper.md). The native tool finds the defects; nothing else is sent to it. A caller may supply a complete prompt instead, as the dual review does for its cross-check: it goes on stdin unchanged, without `/code-review`, and its required report governs **Validate**.

Before launch apply the [suite contract](references/checkout-state.md#resolve-checks-and-bind-suite-evidence) for the reviewed commit. A scoped round can carry broader coverage pending with passing affected checks. The final review needs complete applicable coverage or the missing runs, with [merge-candidate checks](references/checkout-state.md#merge-candidate-checks) still pending. Give the reviewer commands and results in the context file. For reviewer-assigned checks, send the [reviewer-run line](references/review-wrapper.md#added-lines) only for commands whose actual inputs the session has verified under [Launch](#launch) step 3. Count a run only with runtime execution evidence and applicable inputs through the check, using its Git boundaries and the [suite’s recorded inputs and setup](references/checkout-state.md#run-records-and-applicability). Record any unmet check in `Coverage gaps` with `Verification: incomplete`; it remains pending and is separate from defect findings.

## Launch

When the resolved assignment includes both systems, follow [the dual review](references/dual.md) instead: it runs every attempt through these sections.

1. **Identity.** Verify the supplied checkout’s top level, branch and actual HEAD by [checkout state](references/checkout-state.md#record-and-compare-git-evidence). Resolve the reviewed commit in that repository. For a files-form task the shared-docs rules apply in every round, including scoped fix ranges.
2. **Attempt directory.** A fresh directory outside every checked tree holds the prompt, `context.md`, answer, logs, Git evidence, preserved diff, `findings.md` and `result.md`.
3. **Reviewed state.** Run in the supplied checkout with its branch, local edits, permissions and live project rules preserved. If working files differ, read the [requested version](references/review-wrapper.md#target) from Git. Run checks on matching inputs or report the gap. If the launch cannot preserve the checkout or its restrictions, stop before starting.
4. **Target.** An [empty target](references/review-wrapper.md#empty-target) launches nothing and spends no attempt.
5. **Before.** Record the four Git commands in every monitored tree; a failed boundary launches nothing and spends no attempt.
6. **Run.** One attempt through the guide of the place: `background` → [CLI reviewers](references/cli-reviewers.md), `window` → [window reviewers](references/window-reviewers.md).
7. **After.** Record and compare the four commands again, after the window guide's stopped-process barrier for a window. A parallel caller uses one shared before and one shared after set. Carry the reference's evidence limits in every record.

## Validate

Use the evidence from the selected launch guide. For a valid native attempt require all of the following:

- Completion per the selected guide (background: producer exit 0 and a non-error final result), with runtime proof that the assigned native tool ran.
- **Context and target read:** even for a clean report, verify from the attempt’s bound runtime record what text reached the reviewer. Combine deliveries to confirm full coverage of `context.md`, the committed range diff or every committed target file, and each required input at the [specified version and scope](references/review-wrapper.md#the-context-file). For a named section, only that section must be complete. Command success, a listed path or a saved-output pointer alone cannot prove delivery. Record any gap in `result.md` as `invalid: incomplete read of <path> at <version>: <missing lines or sections>` and apply normal invalid-attempt handling.
- **A review report for this target:** findings that each name a path, or an explicit statement of no findings. A question, a refusal, a report on another commit or range, or one a style skill damaged until its findings carry no path is invalid. No verdict line or section is required.
- **Claude level:** the command carried the resolved level (none under `cli-default`) and `--max-findings all`; an observed `low` is `invalid: /code-review ran at low`.
- **Settings:** one targeted lookup by the launch's session ID ([child settings check](references/launch-settings.md#child-settings-check)). A known mismatch of the effective pair pauses acceptance: the user (through the caller; under `--auto` routed as a launch-settings mismatch) accepts the review with the observed settings or has the attempt retried, the retry spending it as an invalid attempt. An `unverified` field leaves the attempt valid and is named in `Settings evidence:`.
- **State:** unchanged recorded Git evidence or an accounted-for parallel docs change under the [ownership check](../review-fix-loop/references/document-review.md#ownership-check); a failed command is unavailable evidence, never clean.

Failed, empty, stale or substituted results are invalid. With a caller-supplied prompt, its required report and checks govern; a failed one is `invalid: <the caller's reason>`.

**Unavailable tool.** When the native tool cannot run (installed `codex review --help` lacks the prompt argument; Claude answers that `/code-review` is unknown or disabled; a window shows the same after its confirmed shutdown), the attempt is `invalid: native review tool unavailable: <system>, <evidence>`; a generic refusal is not this. It is not retried, no other engine or prompt is tried, and the caller reports it blocked.

**Changed checkout.** After the shutdown barrier, apply the caller’s [ownership rule](../review-fix-loop/references/document-review.md#ownership-check) for files-form tasks. Return any remaining demonstrated difference as `checkout changed` in `result.md`, preserving its content, diff and available source evidence outside the checkout for the caller. This skill never resets or commits a write. A failed comparison of the ordinary phase captures without a proven difference is `invalid: state verification unavailable: <error>`. Record other completion, settings and coverage conditions for every affected attempt.

For a window, unconfirmed shutdown takes precedence even over a proven difference. Return the shutdown block and record the outcome per the [window barrier](references/window-reviewers.md#stop-confirm-capture-validate).

Every continuation applies [Phase recovery and resume](references/checkout-state.md#phase-recovery-and-resume) before a retry or new baseline, charging an invalid attempt once.

## Result

After a valid native attempt write `findings.md` and the derived verdict ([Findings and derived verdict](references/review-wrapper.md#findings-and-derived-verdict)); an invalid attempt gets none. Keep the session's suite records apart from the reviewer's checks, apply the [suite contract](references/checkout-state.md#resolve-checks-and-bind-suite-evidence) for the current target and set the [Verification marker](references/checkout-state.md#verification-marker) separately from validity and verdict. Write `<attempt dir>/result.md` for every attempt and return its path. Record a pending ownership comparison in State. For either interrupted Result (`checkout changed` or `blocked`), append `; otherwise valid` or `; otherwise invalid: <reason>` for checks apart from State.

```text
Result: valid | invalid: <reason> | checkout changed | blocked: ownership comparison unavailable
Assignment: <background|window>/<codex|claude>[ via <command>][, Codex window daemon <off|auto>], model <exact>, effort <exact>; engine native: codex review | native: /code-review <level | none (cli-default)> | caller-supplied prompt
Settings evidence: <requested and observed model/effort, the record read; unverified fields named>
Checkout: <absolute launch checkout, branch and launch HEAD>
Target: <review kind; range <base>..<head> | files <paths> at <head>>; reviewed commit <full sha>
Derived verdict: <CLEAN | CHANGES> (derived by this session from the native report) | none: <invalid attempt | ownership comparison pending | caller-supplied prompt>
Findings: <absolute findings.md | None>
Completion: <producer exit | window status, owned close/alive exits and ownership records>
State: <per tree: before/after Git output paths, exits, comparison; unchanged recorded Git evidence | changed | unavailable | ownership comparison pending; evidence limits>
Resolved checks: <ordered commands with cwd/source; phase/producer obligations; no complete suite defined>
Suite evidence: <the session's run and acceptance records | missing: commands/reasons | no complete suite defined>
Acceptance: <current target; retained/fresh/pending/failed coverage per check; remaining obligations>
Targeted checks: <commands/results | None>
Reviewer checks: <commands the report or runtime records show | none seen>
Verification: complete | incomplete: <specific checks/coverage gaps>
Dialogs: answered <N>; declined <N>; escalated <N> | not observable: <reason> | not applicable (background)
Answer: <absolute path>
Coverage gaps: <None | list>
```

### Dialogs

For a window, keep the [controller's dialog record](references/window-reviewers.md#dialogs). Background attempts report `not applicable (background)`.

## Direct use

Without a caller, follow [Direct use](references/direct-use.md) for preflight, target, retries and output.
