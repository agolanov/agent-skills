# Dual Record

`state.md` and `report.md` live in `<dual dir>`, outside the checkout; a caller's ledger input comes with the call. These are short Markdown examples, not parser formats. Fill them with inspected facts; do not copy illustrative results.

## state.md

For a pending boundary, keep each affected attempt’s answer and `result.md` paths under Attempts, with the reason State is pending.

```markdown
# Dual review state
Checkout: /absolute/launch/checkout
Launch HEAD: <full sha>
Branch: feature/task
Fixed base: <full sha>
Reviewed commit: <full sha>
Review kind and target: <final pass, direct use | caller's kind>; <range <base>..<reviewed commit> | files <paths> at <reviewed commit>>
Requirements/rules/checks: <links or concise text>
Resolved complete suite: <ordered exact commands; cwd/source | no complete suite defined>
Targeted checks: <commands; cwd/source and coverage>
Required phase/producer: <per check, source and obligation; None when absent>
Unavailable coverage: <None | checks/reasons>
Agoflow: <selected profile and source, phase, role>
Origins: <field sources, skips, command and autonomy provenance>
Pending: <remaining scoped rules with origins and mappings, or None>
Assignment: dual (<background|window>): codex[ via <command>][, window daemon <off|auto>] <model>/<effort>; claude[ via <command>] <model>/<effort>
Settings evidence: <per reviewer: requested and observed model/effort, the record read, unverified fields>
Window identity: <not applicable (background) | persisted token path/allocation; owner entrypoint; per-attempt names/launch IDs/capabilities; checkout>
Original suite runs: <immutable absolute records; ordered commands/cwd/source, actual exits, original tested checkout/HEAD/dirty inputs, dependency/profile/environment facts; caller or controller producer | no complete suite defined>
Current target/acceptance: <full committed SHA/checkout/branch; successful boundary; acceptance path with inspected intervening diff/dispositions and input applicability>
Fresh checks: <run paths; actual commands/cwd/exits/tested state and coverage | None>
Coverage: <per required item: retained | fresh | pending | failed/unavailable; satisfied/pending phase/producer obligations and known limits>
Ledger: none <or the caller's ledger input, below>; next D: 1
Phase: suite | review | cross-check | done | blocked
Block reason: None | checkout changed (changes inseparable, recovery pending) | ownership comparison unavailable (interrupted phase, command, exit) | <codex|claude|codex and claude> invalid result (budget exhausted) | <codex|claude|codex and claude> reviewer shutdown unconfirmed (completion recovery pending)
Interrupted: none <or: checkout changed after <phase> (<reviewers in it> | the suite); answer pending | scratch | invalidating; resume refused: monitored content not restored, comparison <path>; retained recovery baseline <path>>
Completion recovery: <None | affected phase/attempts; every participant's owner/name/launch and actual close/alive exits/diagnostics; pending before baseline in every tree; retained spend; saved attempt results; caller or direct user supplies this absolute state.md path for continuation, fresh alive 1 for all before final Git comparison/adjudication/retry; explicit scratch or invalidating decision only after that comparison, for the change it finds>

## Attempts
- codex review: spent 0 of 2
  - attempt-1: valid; <dual dir>/review/codex/attempt-1/result.md; findings <dual dir>/review/codex/attempt-1/findings.md; derived CHANGES; commit <sha>
    Dialogs: answered 3; declined 1; escalated 1
- claude review: spent 1 of 2
  - attempt-1: invalid: unsuccessful completion; <dual dir>/review/claude/attempt-1/result.md
    Dialogs: answered 0; declined 0; escalated 0
  - attempt-2: valid; <dual dir>/review/claude/attempt-2/result.md; findings <dual dir>/review/claude/attempt-2/findings.md; derived CHANGES; commit <sha>
    Dialogs: answered 0; declined 0; escalated 0
- codex cross-check: spent 0 of 2
  - attempt-1: valid; <dual dir>/cross-check/codex/attempt-1/result.md; commit <sha>
    Dialogs: not observable: <unsupported observation capability>
- claude cross-check: spent 0 of 2
- voided by restart on <new sha> (spend nothing): <result.md paths with their commit>
- completion-pending example: <system/phase/attempt>; invalid: reviewer shutdown unconfirmed <or checkout changed; otherwise invalid: reviewer shutdown unconfirmed>; <result.md>; spend <already charged once | pending existing caller rule>; Dialogs: <saved record>

## Phases
- <suite | review | cross-check | retry>; attempts <identifiers>; owned shutdown <not applicable | per-participant owner/name/launch, close/alive exits and retained-window diagnostics>; checkout <absolute path>: before/after <Git output/exit/diagnostic paths; final after only once every participant is stopped>; comparison <result path and exit>; errors <None|details>; preserved diff <path>; pending recovery baseline <path|None>; ignored files and untracked-file contents not covered; Git flags/normalization may hide bytes; nested repositories/submodules not recursively covered; transient restored writes not detected
- Reconciled new-commit baseline: <explicit caller target/authorization, Git outputs, unexplained residual changes check | None>
```

## report.md

```markdown
# Dual review report
Checkout: /absolute/checkout; target <base>..<reviewed commit>; state <dual dir>/state.md

## Verdict
Derived: CHANGES
Derived per reviewer (by this session from each native report): codex CHANGES; claude CHANGES
Verification: complete | incomplete: <specific required commands/cwd/exits/reasons and coverage gaps; no complete suite defined when applicable>

## Confirmed findings
### D1 critical (codex minor, claude critical)
- Location: module.py:5 (codex), module.py:4 (claude)
- Scenario: <triggering condition and wrong outcome>
- Violated requirement: "<quoted>"
- Evidence: <raiser's evidence; verifier's evidence when cross-checked>
- Proposed fix: <...>
- Raised by: codex, claude; confirmed by: both <or, for a unique finding: raised by codex; confirmed by: cross-check by claude>
- Sources: codex F1, claude F1

## Rejected by cross-check
### D2 (claude F2)
- Finding: <as raised>
- Raiser's position: <claude's scenario, requirement and evidence>
- Verifier's evidence: <codex's quoted requirement, code read or run>
- Repeat: no <or: repeat, raised again without new evidence; not cross-checked>

## Candidates
- outside-task: <finding and evidence>; raised by codex F2

## Matching decisions
- codex F1 + claude F1: one finding; same scenario (value equal to the limit rejected) and requirement, different lines.
- claude F2: no match; no codex finding shares its location or requirement.

## Complete suite
Original runs: <immutable absolute records, original tested checkout/HEAD/dirty states, exact ordered commands/cwd/source/exits, producer and phase; no complete suite defined when applicable>
Current target/acceptance: <committed checkout/branch/full SHA; successful current boundary; inspected intervening differences and acceptance links; dependency/profile/environment applicability and limits>
Final coverage: <per required item retained/fresh/pending/failed; fresh check paths/actual executions; phase/producer obligations satisfied or pending; actual full execution distinguished from composed coverage>
Per-attempt Suite evidence: <this session's run and acceptance records | missing: commands/reasons | no complete suite defined>
Targeted checks: <separate actual reproductions/checks with commands/results/evidence | None>

## Dialogs
- review/codex/attempt-1: answered 3; declined 1; escalated 1
- review/claude/attempt-1 (invalid): answered 0; declined 0; escalated 0
- review/claude/attempt-2 (retry): answered 0; declined 0; escalated 0
- cross-check/codex/attempt-1: not observable: <unsupported observation capability>
- Observable counters (partial): answered 3; declined 1; escalated 1; not observable: cross-check/codex/attempt-1

## Codex
- Settings and evidence: <requested and observed model/effort, engine, the record read; result.md and findings.md paths>
- Reviewer checks: <commands the report or the runtime records show | none seen>

## Claude
- Settings and evidence: <...>
- Reviewer checks: <...>
```

The dialog examples show window records; a background run instead uses `not applicable (background)` for every attempt. Retain one record per saved attempt across review, retries and cross-checks, including invalid attempts; resume deduplicates those identities. Aggregates name nonobservable attempts alongside observable totals; `declined` is a subset of `answered`, and escalations can later be answered. Keep each reviewer's derived verdict, named as derived, beside the dual verdict. Direct output carries these records; a shutdown block points to `state.md` and its retained attempt records.

## Ledger input

A caller such as `review-fix-loop` passes its full finding ledger and `Next D` ([dual review](dual.md#4-matching) step 4); direct use has none.

```markdown
Next D: 3
- D1 critical (codex minor, claude critical); module.py:5; raised by codex F1, claude F1; scenario <as stated>; requirement <as stated>; evidence <as stated>; accepted; fixed in <fix commit>
- D2; module.py:2; raised by claude F2; scenario <as stated>; requirement <as stated>; evidence <as stated>; rejected by cross-check: codex, <verifier evidence>; re-raised with <re-raised evidence>; rejected by cross-check again: codex, <verifier evidence>
- C1 (outside-round): <finding and evidence>; raised by claude F3; carried from round 2
```
