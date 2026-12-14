# Loop Record

The one format of the loop record, kept outside the checkout (an existing task log is reused). A Markdown example, not a parser format: fill it with inspected facts.

```markdown
# Review Fix Loop record
Status: running
Owner: <fixer system, place, source and session or launch identity>
Agoflow: <profile and source, phase, role>
Origins: <sources and skips>
Pending: <remaining scoped rules and mappings or None>
Checkout: /absolute/task
Branch: feature/task
Squash identity: <absolute Git directory and full symbolic HEAD ref recorded at entry | detached | unavailable>
Base: <fixed base>
Pre-loop HEAD (squash anchor): <last task commit before the loop>
Own commits (in order): <append each full SHA when made, including the optional task-state commit>
Target form: range | files: <repository-relative paths>
Related code: <absolute project checkout for a document review | None>
Requirements/rules/checks: <links or concise text>
Resolved complete suite: <ordered exact commands; cwd/source | no complete suite defined>
Targeted checks: <commands; cwd/source and intended coverage>
Required phase/producer: <per check, source and obligation; None when absent>
Original runs: <immutable absolute records, original tested checkout/HEAD/dirty state>
Current acceptance: <absolute record; current committed target and inspected differences>
Coverage: <per required item: retained | fresh | pending | failed/unavailable>
Unavailable coverage: <None | checks/reasons>
Exclusions: <unrelated files and preserved index/worktree state>
Assignment: <background|window>/<codex|claude>[ via <command>][, Codex window daemon <off|auto>], model <exact>, effort <exact>; engine native: codex review | native: /code-review <level | none (cli-default)>
<or> Assignment: dual (<background|window>): codex[ via <command>][, window daemon <off|auto>] <model>/<effort>; claude[ via <command>] <model>/<effort>
Settings evidence: <requested and observed model/effort, the record read, unverified fields; dual: per reviewer>
Round limit: 20 <or explicit user limit; raised to <n> at a checkpoint>
Reviewer settings by target: initial settings on every round; <explicit user final-pass settings, if any>
Completed rounds: <n valid results; 0 at the start>
Checkpoints (round limit): <not reached | per checkpoint: limit reached; cause; recommendation; answer (stop | <n> more rounds[, reviewer settings]) and who gave it>
Final pass: not run | round <n> on <commit>
Pending round: 1; invalid attempts: 0 of 2 <dual: spent attempts per reviewer per call in the round's state.md>
Next D: <dual: next free D<n>, starting at 1>

## Round 1
Effective reviewer settings: <per system: exact model/effort; dual loop's scoped round: the one reviewer, <system> <model>/<effort>; settings evidence; retained on retry subject to Reviewer, record any permitted reassignment>
Target: <review kind: round 1 | final pass | scoped round | disposition round; range <base>..<head> | files <paths> at <head>; added wrapper line: security | none | decisions only>
Reviewed commit: <full target SHA>
Context file: <absolute path of the attempt's context.md>
Findings file: <absolute path of the attempt's findings.md>
Last derived verdict: <none or the previous round's derived verdict>
Result validity/completion: <exit or native completion; metadata; monitored-state evidence; omissions; dual: the dual review's return>
Dual record: <dual dir>; derived codex <CLEAN|CHANGES>, claude <CLEAN|CHANGES>; cross-check: <D-ids confirmed / rejected / repeat> <or: not applicable (scoped round)>
Derived verdict: <CLEAN|CHANGES, derived by the session from the native report; dual: the report's derived verdict>
Findings/decisions:
- R1-F1 (source F1) native <P1 | important | ...>, <critical | important | minor | unrated>; <path:line>; <scenario/requirement/evidence>; <accepted | minor | optional: reason | unresolved material risk: evidence | rejected: requirement, test or code | deferred: round limit | disputed | outside-scope | not re-raised>; <fix/verification or both disputed positions and human question>
- R1-O1 (found by loop owner) <path:line>; <scenario/requirement/evidence>; <step 4 decision and fix/verification>
- D2 <normalized severity>; <path:line>; raised by codex F2; <scenario/requirement/evidence as raised>; rejected by cross-check: claude, <verifier evidence>; closed <or: repeat, unchanged | re-raised with <evidence>; rejected again: <verifier evidence>>
- C1 outside-round candidate: <evidence; adjudicated at once by evidence; from a resumed record with the final pass pending: carried to it; dual, from a dual review's report: raised by <reviewer> <source ID>; round 1's carried in the final pass's ledger input, the final pass's carried to the first scoped round, or recorded for the user when none follows>
Diagnosis (when triggered): <requirement, cause, alternative from scratch, decision and reason>
Fix commit: <single hash, marked rewrite if applicable, or none>; <if fixed, list each finding ID and link brief evidence references and other places corrected to the IDs they cover>; next: <final pass | scoped round | no review: minor-only | disposition round>
Checks: <fresh commands/cwd/exits/tested states/checkout and affected coverage; immutable run paths; Git outputs/comparison; dependency/profile/environment facts and gaps>
Acceptance: <current committed target; original-run/acceptance links; intervening differences and disposition; unchanged coverage and fresh checks; pending broader coverage and phase/producer obligations>
State: <before/after Git output/exit/diagnostic paths; comparison result/exits/errors; retained recovery baseline; document review: launch checkout, reviewed commit, pinned input paths and each ownership check's command and exit>; ignored files and untracked-file contents not covered; Git flags/normalization may hide bytes; nested repositories/submodules not recursively covered; transient restored writes not detected
Verification: complete | incomplete: <checks/coverage gaps>
Pending-round retry count: <retained across reconciliation; dual: spent attempts per reviewer per call in the round's state.md>

## Finish
Status: <running | clean | clean except disputed | blocked: reason>
Final reviewed commit: <commit of the last valid review>; final HEAD: <HEAD, with "unreviewed minor-only fix commit" only when that commit took the `no review: minor-only` row>
Last derived verdict: <CLEAN|CHANGES, derived by the session from the native report; after a minor-only fix commit left without review: the last review's derived verdict as recorded, plus "minor fixes <IDs> in <commit> closed without review"; when closing with CHANGES, preserve it, identify the exception (including optional-only or disputed findings) and explain why all completion conditions hold; dual: derived <..>, derived codex <..>, claude <..>>
Final composed verification: <current committed target; original runs/tested states and acceptance links; retained/fresh passing coverage per required item; satisfied phase/producer obligations; actual full executions distinguished from composed coverage; pending/failed/unavailable checks>
Decisions/candidates: <optional suggestions and reasons; disputed both positions and fix-or-dismiss question; minors deferred at the round limit; outside-scope; unresolved findings; dual: rejected by cross-check with both positions>
Squash command for the user (not executed): <command per `review-fix-loop` step 5> | none: <reason from step 5; list own commits>
```

For a new defect found by the loop owner, use the next unused `R<round>-O<n>` in that round. In a dual loop, use it as the source ID and allocate the ledger ID from `Next D`. Keep the reviewer's derived verdict unchanged.

## Resume

Continue the original record with its scope, [snapshot](../../child-sessions/references/run-contract.md#brief), decisions, pending work and budgets intact. Before replacing the fixer confirm the previous owner has finished. The launcher applies any explicit fixer changes and records the new owner once. The child continues inline.

Check the recorded checkout, branch, related checkout and required task paths against the request and Git. For ranges the recorded base must exist and be an ancestor of the target HEAD. Refuse mismatches or missing inputs before accepting a resume. If discovered during work, report `blocked: unmet completion requirements` with the gap. Apply [recovery](../../independent-review/references/checkout-state.md#phase-recovery-and-resume) for interrupted work, and the normal suite rules for check evidence.

## Header updates

The header summarizes the round sections and changes with them:

- A rewrite commit sets `Final pass:` to `not run` pending the required pass. Retain the earlier pass in its round section. The rewrite marker spends the loop's only rewrite even across resume or an approved document restart.
- `Final pass:` becomes `round <n> on <commit>` before the final pass's reviewer is started: write that round section's `Target:` line, then this line, then launch. A section without a round result is pending only if it is the latest and has not been superseded. At an approved document restart, mark any unfinished section superseded, set `Final pass:` to `not run` and open a new pending section of kind `round 1` for the complete files pass. An invalid final-pass attempt retried within the round's budget is the same round and leaves the line as it is.
- `Completed rounds:` grows by one when a valid result is recorded in its round section; invalid attempts never change it.
- `Pending round:` becomes `<n+1>; invalid attempts: 0 of 2` when round `<n>`'s valid result is recorded; each invalid attempt changes only its invalid-attempts count.

Each round section's `Target:` names its review kind by the names of the skill's [review table](../SKILL.md#3-request-independent-review): `round 1`, `final pass`, `scoped round` or `disposition round`. The sections are the evidence: `review-fix-loop` step 5 checks the header against them before it chooses the next review or counts rounds.

## Dual rounds

Keep the fixer and reviewer assignments with the snapshot for all attempts. Apply [dual settings](../../independent-review/references/dual.md#1-settings-and-target) to both, including common fields and overrides such as `--reviewer.claude.effort medium`.

- **Round 1, final pass and disposition.** Request [dual review](../../independent-review/references/dual.md) with the review kind, target, recorded place and settings, round directory, suite runs/acceptances and pending coverage. Pass the full [ledger input](../../independent-review/references/dual.md#4-matching), carried candidates and `Next D`. The dual review runs the suites and owns its attempt budgets.
- **Result.** A `report.md` completes the round. Keep its derived verdict and both reviewers' verdicts. Adjudicate confirmed findings, including unrated ones. Carry round 1 report candidates to the final pass; carry final or disposition candidates as prior findings to the first scoped round, or report them to the user. Do not fix a dual report candidate on the loop owner’s evidence alone.
- **Cross-check decisions.** Keep each rejected finding closed with its raiser, source ID, original claim and verifier evidence. Record a repeat without new evidence as `repeat, unchanged`; append new evidence to a renewed rejection. A confirmation returns to ordinary adjudication.
- **Scoped round.** Use one reviewer opposite the loop owner, with that reviewer's recorded command, place and settings. Apply ordinary single-attempt, candidate and retry rules. Assign new in-scope findings from `Next D`, recording `raised by <system> <source ID>; no cross-check`. If an older record already has a started scoped dual review (`state.md` exists), finish it as dual.
- **Interrupted round.** Keep the recorded reason. On `checkout changed`, apply step 4. For files-form tasks the [ownership decision](document-review.md#ownership-check) replaces the moved-HEAD rule. An approved restart begins a full files pass. Stop and terminal review outcomes end the run. Continue a pending dual phase from its [saved state](../../independent-review/references/dual.md#state-and-resume). For range-form tasks an unattributable parallel write is invalidating unless demonstrably unrelated scratch.
