# Batch checkout modes

## Checkout mode

`--checkout` chooses the **batch checkout**, where the batch is made, committed and reviewed:

- `main`, the default: the project checkout itself, on its main branch, by [Main](#main). No branch, worktree or landing.
- `branch`: the project checkout, on a new batch branch that is merged into main, by [Branch](#branch).
- `worktree`: a new worktree on a new batch branch that is landed on main, by SKILL.md's [Branch](../SKILL.md#branch) and [Landing](../SKILL.md#landing).

The user's words choosing one ("do the fixes on a branch", "in a separate worktree") count as the key: map them at entry and announce the mapping. Any other value stops before anything starts, naming the key and its value. The mode holds for every generation of the run. Under `branch` or `worktree` a step that fails (an existing branch, a failed switch or Create) stops the run as that step says, naming it, and the run never continues under `main`: the user asked for isolation. The Report gives `Checkout mode: <mode> (<default|explicit>)`, `explicit` when the key or the user's words chose it.

In every mode the **batch's base** is main's full HEAD, recorded after Select and before the first edit.

## Main

In place of [Branch](../SKILL.md#branch), record the batch's base and create nothing: the batch checkout is the project checkout on its main branch. Fix, Verify, Briefs and files, Commit and Review work there, with the [Ownership recheck](#ownership-recheck).

- **Commit.** Commit 2 commits on the main branch. With no owned path (Commit 1) there is nothing to finish: go to the [chain](../SKILL.md#chain).
- **Review.** Review's scope with the main branch as the branch and the batch commit's parent as the fixed task base: the full HEAD right before the batch commit, which is the batch's base unless another writer committed to main meanwhile. Task paths stay none: the uncommitted paths Fix 1 recorded are unrelated work, excluded. Select's answer authorizes its task-state and fix commits on the main branch, so it asks no branch confirmation; its fix commits land on main. A blocked review is reported, and the chain still runs.
- **Candidate checks**, in place of [Landing](../SKILL.md#landing). After a review that ends `clean` or `clean except disputed`, run each pending merge-candidate check once on the loop's recorded final HEAD on main, binding its result to that HEAD by the [suite contract](../../independent-review/references/checkout-state.md#run-and-hand-off-a-suite), which keeps unrelated work as it is. A failure the batch caused authorizes one corrective commit by Landing's corrective paragraph: the affected-check gate, the latest loop record resumed on the corrective commit and, after a successful review of it, every pending candidate check rerun on the resulting HEAD whose previous pass cannot be retained. After a blocked review, with no fixed finding (no review ran), or when a run cannot be bound to that HEAD (main moved past it), report the commands still pending with the reason; they stop nothing.
- **Follow-ups section.** Then write the follow-ups by Review's last paragraph, `--checkout` the project checkout, or the docs repository when `<dir>` lies there. A follow-ups commit on main keeps candidate results for unchanged inputs by the suite contract; one it invalidates is reported as `pending: merge candidate` with its command on the new HEAD.
- **Main suspect.** A candidate check that ran on that HEAD and still fails, after the corrective commit or with none possible (the loop has no round left for its review, or the failure lies outside the batch and the project rules do not settle it), leaves main suspect: the commits stay on main, nothing is reverted, and neither the chain nor another generation runs.
- **Ignored and separate-docs follow-ups files** have their lines deleted at once in Briefs and files 2: no landing comes.
- **Report:** `batch commits on <main branch>: <base7>..<head7>` in place of the landing line and merge SHA.

The chain starts from main after the review, the candidate checks and the follow-ups section, after a blocked review too.

### Ownership recheck

Under `main` and `branch` the batch checkout is the project checkout, where other writers work during the run; under `worktree` every path the batch writes lies in the fresh worktree. Fix 1's rule covers every path the batch writes: the files to fix, check records, briefs, the follow-ups files of Briefs and files 2 and the output `<stem>-follow-ups.md` of Review's Write follow-ups. Run each Git command here with `GIT_OPTIONAL_LOCKS=0`.

1. **Record.** Each such path has an **ownership record**: the hash of its bytes (`git hash-object --no-filters -- <path>`) when it is a regular file, or `absent`. The batch writes regular files only, so a path that exists as anything else (a symlink by `test -L`, whose hash would be its target's, or a directory) never matches a record. Take it when the batch first reads the path (an input follow-ups file at Input, before Select; a file to fix at Recheck), and again after each own write, deletion or commit of it. A path the batch creates (a brief, a recreated follow-ups output) must be absent right before its creation; its record is `absent` until then.
2. **Before each write.** The path's bytes equal its record, and its status entry (`git --literal-pathspecs status --porcelain=v1 -z -- <path>`) shows nothing staged and no intent-to-add: its first column a space or `?`, and no ` A` entry. The batch stages only in the step that commits, so an index entry there is another writer's. A path's first write also needs Fix 1's rule to pass on a fresh status. A difference: the path is not written. A finding whose fix, brief or line deletion needs it is kept with the reason `uncommitted changes in <path>` (a brief not written keeps every finding of its group, whose lines then stay), except a finding whose fix or brief is already written: it keeps its outcome (fixed, in the commit and the review's scope; or briefed, in its written brief and delivered with it), its line left in the file and reported with that reason. Review findings meant for that output go into the Report with the same reason.
3. **Before staging.** The same two checks for every owned path, right before `git add`, and under `branch` `git symbolic-ref --quiet HEAD` printing `refs/heads/<branch>`, so that the commit never lands on another branch. A difference: nothing is staged, and the batch stops before the commit as unresolved edit ownership, naming the path or the branch found.

A change that leaves a path's bytes and status as its record expects is not seen. Git's [evidence limits](../../independent-review/references/checkout-state.md#evidence-limits) apply.

## Branch

**Clean checkout.** Under `--checkout branch`, Preflight 1 also gates the project checkout's four-command boundary: every status path other than an input follow-ups file ([Input](../SKILL.md#input) 1) stops the run before Select, naming the paths, because the batch switches branches in this checkout. Ignored files do not count. Nothing is stashed, committed or discarded.

**Branch.** In place of Branch's Worktree bullet (its Name bullet applies):

1. `git -C <project> show-ref --verify --quiet refs/heads/<branch>`: exit 1 continues; exit 0 stops before any edit, naming the existing branch.
2. Right before the switch take a fresh four-command boundary, which must pass the clean-checkout gate above (Select may have waited long), with the checkout on its main branch. Record its HEAD as the batch's base.
3. `git -C <project> switch -c <branch> <base>`, then require `git -C <project> symbolic-ref --quiet HEAD` to print `refs/heads/<branch>` and `git -C <project> rev-parse HEAD` to print `<base>`.

From then until the switch back, the batch checkout is the project checkout on that branch: Fix through the follow-ups writing work there as `worktree` does in its worktree, with the [Ownership recheck](#ownership-recheck) for changes other writers make during the run. Ignored material is written in place. With no owned path (Commit 1), run `git -C <project> switch --no-overwrite-ignore <main branch>`, then `git -C <project> branch -d <branch>`, then go to the chain; a failed switch stops as [Stops](#stops) says, and a failed `branch -d` is reported, keeping the branch, and what follows continues.

**Merge**, in place of [Landing](../SKILL.md#landing). Landing's first sentence holds: only a batch whose review ended `clean` or `clean except disputed` with every required check passed merges, and a batch commit holding no fixed finding merges with no review. Pending merge-candidate checks do not run before step 3. No landing lock, landing state file or reservation is taken.

1. **Compare.** Compare `git -C <project> rev-parse refs/heads/<main branch>` with the batch's base, again after each return. Changed: step 2. Equal: step 3.
2. **Rerun** onto main's HEAD `<sha>`: Landing's Rerun bullet in the project checkout, with this rebase in place of its own; a batch commit holding no fixed finding takes no review round. `T` is the run's own last commit on the branch (the loop's final HEAD, its follow-ups commit, or the batch commit when no review ran).
   1. A fresh four-command boundary passes checkout state's [clean gate](../../independent-review/references/checkout-state.md#direct-use-preflight): four successful commands, empty status, empty worktree and cached diffs, with no exception for input follow-ups files (an untracked file the rebase could hide or remove stops it). `git -C <project> symbolic-ref --quiet HEAD` prints `refs/heads/<branch>` and `rev-parse HEAD` prints `T`.
   2. `git -C <project> switch --detach T`, then `symbolic-ref --quiet HEAD` exits 1 and `rev-parse HEAD` prints `T`.
   3. `git -C <project> -c rebase.autoStash=false -c rebase.updateRefs=false rebase <sha>` on the detached HEAD, so that nothing is stashed and no branch ref moves. Git refuses: stop. A conflict (`git -C <project> rev-parse -q --verify REBASE_HEAD` exits 0): `git -C <project> rebase --abort`, back at `T`, and stop. After either, `git -C <project> switch <branch>`.
   4. The rebased HEAD `R` equals `<sha>`: the rebase dropped every batch commit as already applied or empty on main. The branch still stands at `T`, the checkout stays detached at `<sha>`; stop, the report naming the branch and `T` for the user to judge whether main holds the fixes.
   5. Otherwise `git -C <project> switch <branch>`. Git refuses while another worktree uses the branch (checked out, or in a rebase or bisect there): stop with Git's message, the checkout detached at `R`, the branch at `T`. Then a fresh boundary passing the same clean gate, with the checkout on `refs/heads/<branch>` at `T` (another SHA is a moved branch: stop, naming both), and `git -C <project> reset --keep R` (refused: stop with Git's message, the branch at `T`, `R` reported). `R` is now the run's own last commit.

   Any check of this step that fails stops the batch, naming what was found. After the rebase, Verify again, the fix-review round and its follow-ups by the Rerun bullet; `<sha>` becomes the batch's base; then step 1.
3. **Candidate.** Require the branch HEAD to equal `T`, the run's own last commit on it; another SHA stops, naming both. With a merge-candidate check pending, perform Landing's Merge candidate bullet and corrective paragraph in the project checkout, then step 1. With none pending, record the branch HEAD as `H`.
4. **Switch back.** `git -C <project> switch --no-overwrite-ignore <main branch>`; a failure stops, keeping everything, with Git's message. Require `git -C <project> rev-parse refs/heads/<branch>` and `git -C <project> rev-parse --verify --quiet '<branch>^{commit}'` (the commit `git merge` would resolve, which a tag of the same name wins) both to print `H`; another SHA stops, naming both: that content was never verified.
5. **Merge.** `delivering-task`'s [Merge](../../delivering-task/references/accept.md#merge) 2 in the project checkout, `<base>` the batch's base and the expected main HEAD equal to it, with no landing, reservation or independent-rebase return, and these differences: its gate also requires `git -C <project> symbolic-ref --quiet HEAD` to print `refs/heads/<main branch>`, anything else stopping, naming it; its dirty-path gate lists the paths of `<base> H`; a main HEAD other than `<base>` at the gate runs `git -C <project> switch <branch>` and step 1 again; the merge is `git merge --no-ff H`, the verified commit as operand and Git's default message (`Merge commit '<H>'`; nothing reads the batch merge's subject), so that a branch moved after the checks brings nothing unverified. After the merge, its tree check compares `HEAD^{tree}` with `H^{tree}` and `HEAD^2` must equal `H`; an inequality leaves main suspect.
6. **Cleanup.** With `git -C <project> rev-parse refs/heads/<branch>` still printing `H`, run `git -C <project> branch -d <branch>`; another SHA keeps the branch, reported as moved, naming both, and a failed `branch -d` is reported, keeping it. Then delete from an ignored or separate-docs follow-ups file the lines of the findings fixed on the branch (Briefs and files 2).

### Stops

A blocked review, a failed or unbound required check, a failed gate or check of Merge, a refused rebase, a conflict, a rebase that dropped every batch commit, a moved branch, a failed switch or a dirty-main stop keeps the branch and the deferred line deletions, and the report names the branch holding the fixes. When the switch back to main did not happen, the report adds `project checkout left on <observed state>`, the branch the checkout stands on or `detached HEAD <sha>`. Neither the chain nor another generation runs, nor after a merge that left main suspect.

**Report:** the batch branch, the merge SHA and the `git branch -d` result, or the stop with what it kept.
