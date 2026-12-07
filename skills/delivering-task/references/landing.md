# Landing

A **landing** is everything from deciding how a reviewed branch reaches main to its merge commit and the checks after it. Two landers follow this reference: `delivering-task`'s [Merge](accept.md#merge) and the batch of `delivering-task-follow-ups`. Every landing of one project coordinates through a short lock and path reservations, so that a branch whose files main did not touch merges as it is, and a branch that overlaps reruns once while only the landings touching its files wait. Coordination saves reruns; whether a merge is safe stays with the gates right before it (main HEAD, dirty paths, tree check). `--checkout branch` and `--checkout main` take no part: they keep [Merge](accept.md#merge) without this reference. A commit that lands no branch (a task document committed at Prepare, the user's own commit) takes no lock: it is one more main move, judged by the independence test.

Names used below: `<main>` the main checkout, `<main branch>` the branch the lander recorded for it; `<common>` the output of `git -C <main> rev-parse --path-format=absolute --git-common-dir`; `B` the landing's recorded base, `M` main's HEAD read under the lock, `H` the branch HEAD the lander verified before landing, kept across its waits and returns until a fresh report is verified. The **paths** of a range are `git -C <main> diff --no-renames --name-only -z <from> <to>`, NUL-separated, never word-split; the branch paths are those of `B H`. Two path lists **share** a path when a path of one equals a path of the other exactly, case and spaces included, or is a leading directory of it (`a/b` shares with `a/b/c`). The **delta** of a range is `git -C <main> diff --binary --no-renames --no-textconv --no-ext-diff <from> <to>` written to a file; two deltas are equal when a byte comparison of their files (`cmp`; `fc.exe /b` on native Windows) exits 0 (1 unequal, any other exit unavailable). Run every Git command here with `GIT_OPTIONAL_LOCKS=0` and keep each exit.

## Procedure

1. Take the lock ([Coordination state](#coordination-state)). At the landing's first take, choose its token and write its [landing state file](#landing-state-file), `State: landing`.
2. Require `<main>` still on its branch (`git -C <main> symbolic-ref --quiet HEAD` prints `refs/heads/<main branch>`; another branch, a detached HEAD or another exit stops the landing, as [Merge](accept.md#merge) 1's branch gate does), require the branch still at `H` (`git -C <main> rev-parse refs/heads/<branch>`; another SHA stops the landing, naming both, since that content was never verified), read `M` (`git -C <main> rev-parse HEAD`) and apply [Waiting](#waiting): held back, release the lock and wait.
3. Decide by [Landing outcomes](#landing-outcomes), running the [independence test](#independence-test) when main moved, and act on the outcome: a merge ([Direct merge](#direct-merge), or the lander's own merge when main did not move), or a reservation and a return to the implementer.
4. [Release and report](#release-and-report).

A fresh report after a return enters at step 1 again, with the base the lander recorded for it.

## Coordination state

All state lives in `<common>/agent-landing/`, shared by every worktree of the repository and outside every working tree; create it with `mkdir -p <common>/agent-landing/reservations`.

- **Lock**: the directory `<common>/agent-landing/lock/`, taken by `mkdir <common>/agent-landing/lock` (no `-p`). Exit 0 takes it. A failure because it exists is the normal sign of another holder: apply [Staleness](#staleness) to it, then take it over or wait ([Waiting](#waiting)); it is never an error. Take it with one native-shell command that runs `mkdir`, enters the new directory and, by relative paths, creates the empty **marker** file `token-<token>` and writes the `owner` file, so these writes reach the directory this `mkdir` created even when a takeover renamed it meanwhile (a POSIX shell's `cd` holds the directory itself; on native Windows, `[System.IO.Directory]::SetCurrentDirectory` into it keeps it from being renamed until the command ends). The lock covers only the critical section: reading `M`, the waiting rule, the independence test with its integration checks, creating or checking reservations, the merge, the tree check and the post-merge checks the project requires. Release it before any return to an implementer, review, rerun or wait.
- **Reservation**: the directory `<common>/agent-landing/reservations/<slug>/`, `<slug>` the branch's name as [task-names](task-names.md#branch-and-window) makes it safe for a window, without the `impl-` prefix. It holds the marker `token-<token>`, an `owner` file and, for a path reservation, a `paths` file: the branch paths, NUL-delimited, as they are when the rerun is decided. An exclusive reservation has `Exclusive: yes` and no `paths` file, and reserves every path. Create, rewrite and remove reservations only while holding the lock. A reservation lives from the decision to rerun until that landing merges or stops. A live reservation is a directory whose name is the slug of its owner's `Branch:`; renamed ones (`-released-`, `-stale-`) are evidence and hold nothing.

The `owner` file of the lock and of a reservation:

```text
Branch: <branch>
Landing state: <absolute path of the landing state file>
Purpose: <landing|rerun|merge candidate>
Token: <random value of this landing>
Head: <full branch HEAD when taken or last renewed>
Since: <UTC ISO 8601, when taken>
Renewed: <UTC ISO 8601, when taken or last renewed>
Exclusive: <yes|no>          (reservations only)
```

The token is one random value per landing (32 hexadecimal characters, for example `od -An -tx1 -N16 /dev/urandom | tr -d ' \n'`), the same in its lock and its reservation. Write an owner or `paths` file atomically: a temporary file in the same directory, named with the token, then rename. The lock's purpose is `landing`; a reservation's is `rerun` or `merge candidate`. **Renewal** rewrites `Head:` and `Renewed:` after an [ownership check](#ownership-checks); the holder renews its lock at each step of the critical section and its reservation at each wake and step while the landing lasts.

## Ownership checks

Every renewal, every release and the merge itself first read the owner file and require its `Token:` to be the holder's own and the directory to hold the holder's own marker and no other. The marker binds the token to the directory's generation: a holder paused between its check and its write, or between its `mkdir` and its marker, whose directory was taken over meanwhile, overwrites the new owner file or adds a second marker, so its next check fails, and so does the new holder's; both restart, and the directory, whose landing state files both read `stopped`, is stale to the next waiter. A holder that finds another token, no owner file or no own marker has lost its state to a takeover: it neither renews, releases nor merges, records the loss for its report, sets its landing state file to `stopped` and restarts its landing at Procedure 1 with a new token and landing state file. Immediately before `git merge` the holder renews the lock, checks its token and requires the branch still at `H`, so a holder taken over during a pause, or a branch moved meanwhile, does not merge. After every merge made under the lock, whatever the outcome, require `git -C <main> rev-parse HEAD^1` to equal the `M` the lander tested and `HEAD^2` to equal `H`; inequality stops as main suspect, as tree inequality does.

**Release** renames the directory to `<name>-released-<own token>` (`mv`, an atomic step), then reads the renamed owner file and markers. Own token and only its own marker: remove the renamed directory. Anything else (a takeover came between the check and the rename): rename it back to `<name>` when `<name>` is still absent, otherwise keep it as evidence, and report the case either way.

A short window remains between the last token check and `git merge`: a holder taken over inside it merges on the main it tested only when main has not moved; otherwise the post-merge checks of a direct merge (`HEAD^1` equal to `M`, tree and delta) find the unexpected main and stop as main suspect, as today's gates do. A branch moved inside it is found the same way by `HEAD^2`: the merge names the branch, not `H`, since Git's default message `Merge branch '<branch>'` is what [queue](queue.md#input) Input 3 finds merged units by.

## Landing state file

Every lander writes one small file outside Git from its first take of the lock until the landing ends: `<runtime>/<slug>-landing-<token>.md`, `<runtime>` the child-sessions `runtime-dir`, the token that of its owner lines (one runtime directory serves several projects):

```text
Branch: <branch>
Main checkout: <absolute main checkout>
State: <landing | rerunning | landed | stopped>
```

`landing` while it decides, waits or merges; `rerunning` while it holds a reservation and its implementer reruns; `landed` after the merge's checks; `stopped` on every stop. Rewrite it atomically at each change. The owner lines of its lock and reservation name it. A waiter takes it as the holder's evidence only when it names the owner file's branch and the waiter's own main checkout. It is independent of the handoff record, which an inline place does not have, and of `review-fix-loop`'s loop record, whose clean status says nothing about the landing.

## Waiting

Under the lock, read every live reservation other than the landing's own, applying [Staleness](#staleness) to each. A live reservation **holds** the lander when:

- it is exclusive, and the lander holds no exclusive reservation;
- it shares a path with the branch paths (its `paths` against the lander's branch paths), and the lander holds no reservation, or holds a path reservation younger than it (a later `Since:`).

A lander holding an exclusive reservation is held by nothing: should its correction reach a path another holder reserved, that holder may rerun again, reported as such, but the two never wait on each other. A path-reservation holder is never held by a younger one, so two reruns whose fixes reach each other's paths cannot wait on each other forever; the younger one may rerun again, reported as such. An exclusive reservation is granted only to a lander this rule holds by nothing. A lander holding an older path reservation is thus granted one beside younger reservations that share its paths: they do not hold it now, the grant gives it nothing over them it lacked, and their holders may rerun again, reported as such; a stricter grant would leave it and a younger holder waiting on each other.

A held lander does not land: it releases the lock and waits, and so does a lander whose `mkdir` meets a live lock. It **polls in place**, since no worker event will wake it: every 60 seconds it checks whether the holder's directory (the reservation, or the lock) still exists, in one bounded native-shell call per turn of at most 150 seconds (240 on Codex), with the host's command timeout above it, as child-sessions' [present loop](../../child-sessions/SKILL.md#present-loop) does. After each call it applies Staleness to the holder and reads its owner and `paths` again; when the holder is gone or stale, or no longer holds it by the rule above (a reservation rewritten for a new decision whose paths no longer meet the branch paths, or no longer exclusive), it starts again at Procedure 1. The first wait shows `waiting for landing: <holder branch>` once. Meanwhile it neither rebases, returns nor merges.

A single root, a follow-ups fixer and a phase-alone Accept poll in place; a phase-alone Accept does not end `waiting` for a landing, and the handoff record's Waiting block keeps naming only launches. A queue polls between the watches of its [wait loop](queue.md#wait-loop), so its working units keep going. Waiting longer costs time, never a rerun.

## Staleness

A lock or reservation is **stale** when any of these holds:

- its landing state file no longer exists (a cleared runtime directory means the holder is gone), shows `landed` or `stopped`, or names another branch or main checkout;
- its branch no longer exists (`git -C <main> show-ref --verify --quiet refs/heads/<branch>` exits 1);
- for a reservation only: main's HEAD already holds the owner's `Head:` (`git -C <main> merge-base --is-ancestor <Head> <main HEAD>` exits 0: that landing already merged). A branch name reused by a later run carries a new head, so a merge subject alone is no evidence. The lock does not use this rule: its holder still verifies and runs the post-merge checks after its merge;
- its `Renewed:` time is older than the limit: 20 minutes for the lock, 2 hours for a reservation. A lock directory without an owner file (its lander died between `mkdir` and the write) is stale once its own modification time is older than the lock's limit.

Renewal ([Coordination state](#coordination-state)) keeps an active holder fresh; the evidence rules catch holders that are gone while their limit runs. A waiter that finds stale state renames its directory to `<name>-stale-<UTC time as YYYYMMDDTHHMMSSZ>-<own token>`, keeps it as evidence and reports one line naming it; then it takes the lock, or reads the reservations again. When the renamed owner file's token is not the one it judged stale (another waiter took the state over in between), it reports that too; that holder finds the loss at its next ownership check. Taking over stale state is safe because correctness stays with the ownership check before the merge and the gates: a revived old holder does not merge on a lost token, still meets main's HEAD check before its merge and, at worst, reruns once more.

## Independence test

Under the lock, when `M` differs from `B`. Run the items in order; the first that fails decides, and an item that cannot run makes the test **undecided**. The landing is **independent** when all of these hold:

1. No path of `B M` is shared with a branch path.
2. `git -C <main> merge-tree --write-tree M H` exits 0; its first output line is the merged tree `T`. Exit 1 (conflicts) makes the landing not independent; record the reason. Any other exit, an unknown option on a Git older than 2.38 included, makes the test undecided.
3. The delta of `M T` equals the delta of `B H`: the merged tree adds to main exactly the reviewed change. This catches Git placing a change elsewhere, for example an addition moved by directory-rename detection, before main is touched.
4. Every required check of the task's verified status that has a result still covers `T`: by the suite contract's acceptance rules ([Resolve checks and bind suite evidence](../../independent-review/references/checkout-state.md#resolve-checks-and-bind-suite-evidence)) its result carries over, its inputs unchanged by `B..M`. A check whose inputs main changed, or whose inputs cannot be told, makes the landing not independent. A check listed `pending: merge candidate` has no result yet and is no part of this item: the merge-candidate outcome runs it on the candidate before any merge.
5. The project's [integration checks](#integration-checks) pass on `T`. An unavailable one makes the test undecided.

An undecided test records its reason and takes the rerun path with an exclusive reservation ([Landing outcomes](#landing-outcomes)), so no other landing lands during its rerun and the fresh report meets main as it stood.

## Integration checks

Project rules may name checks that run on a combined tree before a landing that skips review, in their own words. Export `T` into a fresh temporary directory outside every checkout from its objects alone: each entry of `git -C <main> ls-tree -r -z --full-tree T` becomes a file holding `git -C <main> cat-file blob <id>` (mode `100755` executable), a `120000` entry a symlink to its blob's text, a `160000` (submodule) entry is skipped. A symlink entry whose target is absolute or holds a `..` segment makes the integration checks unavailable: through it a check would read files outside `T`. No attribute, filter or conversion applies, so the export holds the committed bytes and runs nothing (`git archive` would drop `export-ignore` paths, and `checkout-index` would run configured filters). On native Windows write the blobs with PowerShell 7.4 or later and direct `>` redirection, which keeps the bytes; a symlink entry that cannot be created makes the check unavailable.

The commands, and every script they run, come from the main checkout's rules and files, never from the export: the export is the checks' input, not code to run. Run each check with its recorded command, cwd and exit, keep its output, and remove the directory afterwards. A check whose input root is absent from the export, or whose interpreter or script is missing, is unavailable. When the rules name none, record `integration checks: none defined`; the test rests on items 1 to 4. A failing integration check makes the landing not independent and is reported with its output: the rerun reviews the combination.

## Landing outcomes

Under the lock, after the waiting rule:

- **Main not moved, nothing pending** (`M` equals `B`, no check listed `pending: merge candidate`): the lander's own merge ([Merge](accept.md#merge) 2), with the ownership check right before `git merge` and the `HEAD^1` check after it.
- **Independent, no merge-candidate check pending: [direct merge](#direct-merge).** No return to the implementer, no review round, no check rerun beyond the post-merge checks the project requires.
- **Not independent, or undecided: one rerun.** Create the landing's reservation (exclusive when the test was undecided; a landing that already holds one rewrites it for this decision, its `Since:` kept), set the landing state file to `rerunning`, release the lock, and send the lander's main-moved return. The fresh report enters at Procedure 1 again; main may have moved meanwhile only by landings that share none of the reserved paths, or by writers outside these skills, so the test against the rebased base normally passes. A second not-independent result (from outside writers, a stale takeover, a rerun whose fixes changed paths outside its reservation that another landing touched meanwhile, a younger reservation that met an older one, or a landing meanwhile that changed an input of the task's checks or broke an integration check without touching the reserved paths) sends another rerun and is reported as such: the reservation protects only the paths it names.
- **A merge-candidate check pending.** Take an exclusive reservation, because a candidate check's inputs are rarely known file by file, and keep it until the landing merges or stops; set the landing state file to `rerunning` and release the lock before the return. Main not moved: the lander's merge-candidate return. Moved and independent: the **independent-rebase return** (for a delivered task, [Merge](accept.md#merge) 1). Not independent, or undecided: the main-moved return, the candidate checks following as after any main-moved return.

## Direct merge

Under the lock, for an independent landing:

1. The dirty-path gate of [Merge](accept.md#merge) 2, with `M` as the expected HEAD: a fresh four-command boundary of `<main>` and its branch check; a HEAD other than `M` means main moved meanwhile, so decide again from Procedure 2; the paths it compares stay the branch paths of `B H`, which by item 3 are exactly the paths the merge changes on `M`; its staged, intersecting and unavailable stops apply as written.
2. Renew the lock and check its token ([Ownership checks](#ownership-checks)).
3. In `<main>`, `git merge --no-ff <branch>` with Git's default message; a nonzero exit is handled as Merge 2 handles it.
4. The tree check: `git rev-parse HEAD^{tree}` equals `T`, `git rev-parse HEAD^1` equals `M`, and the delta of `M HEAD` equals the delta of `B H` (item 3 again, on what Git committed). Any inequality stops cleanup as main suspect, as tree inequality does today.
5. The post-merge checks the project rules require after a merge; a failure stops with evidence preserved.

## Release and report

Release the reservation, then the lock, token-checked ([Ownership checks](#ownership-checks)), after the merge's checks, setting the landing state file to `landed`; and on every stop (a stop of a gate, a main-suspect stop, a lost landing, a returned implementer's `failed`, a stopped queue unit), setting it to `stopped`. A landing whose implementer is rerunning keeps its reservation and releases only the lock. A release outside the critical section (a returned implementer's stop, a queue unit stopped or left over when its queue ends) tries the lock once: when its `mkdir` takes it, it releases the reservation and the lock, deciding nothing, and then sets the landing state file to `stopped`; when the `mkdir` fails, because another lander holds the lock or for any other reason (reported with its error), it sets the file to `stopped` at once, which makes its reservation stale to every waiter ([Staleness](#staleness)), and leaves the reservation to their takeover, so no queue watch or phase ending waits on a lock.

Keep the landing's report facts where the lander keeps its report facts until it reports (for `delivering-task`, the record's Report carries): each return sent and its kind, each wait with its holder, each stale takeover and lost landing, each integration check with its command, cwd and exit. The report carries one landing line:

```text
landing: <direct | after rerun | after independent rebase | unchanged main>
```

`after rerun` when the landing sent a main-moved return; otherwise `after independent rebase` when it sent the independent-rebase return; otherwise `unchanged main` when `M` equalled `B` at the merge; otherwise `direct`. After it, the waits with their holders, any stale takeover and the integration checks run, or `integration checks: none defined`.
