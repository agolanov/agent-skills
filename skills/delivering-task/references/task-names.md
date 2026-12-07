# Delivery names

## Branch and window

Use `--branch` when given. Otherwise default branch to the task document's stem (the plan's stem for a plan or a spec resolved to its plan); validate with `git check-ref-format --branch`, asking for a valid override if invalid (under `--auto`, routed by [auto.md](../../child-sessions/references/auto.md#deciding)). Use window `<name> = impl-<branch>` for `[A-Za-z0-9_-]+` branches; otherwise replace disallowed branch characters with `-` and use `impl-<slug>-<hash8>` (first eight SHA-256 hex characters of the full branch name). Record the unique name; never alias slash/dot branches by slug alone.

## Worktree

A task's linked worktree is made by **Create** and removed by **Finish** or **Discard**. `<main>` is the main checkout and `<branch>` the task branch.

**Project worktree tool.** A command the project rules (`AGENTS.md`, `CLAUDE.md` and the documents they route to for worktree work) name for creating, finishing or discarding a linked worktree. Before each operation, read the main checkout's current rules, follow their route for worktree work to its end, as the project's own agents do for that operation, and use the tool it names for that operation. A tool serves an operation when the rules name it for that operation; one they name for removing worktrees without limiting it to merged branches serves Finish and Discard, while a removal tool they describe as finishing merged work (a finish after the merge, removing the merged branch without force) serves Finish only. Each operation falls back on its own to the git commands below when no tool serves it, so a project may name a create and a finish tool and no discard tool.

**Who runs it.** The session holding the main checkout runs every operation, from `<main>` unless the rules name another working directory. A child holding only the task worktree (an implementer, a reviewer) never runs one.

**Running a tool.** Run it as the rules say (working directory, arguments) and to its exit: a tool may run for minutes, so raise the host's command timeout, or run it in the background and wait for it, as the host allows. Only an observed exit 0 is success. Keep its command, working directory, exit, stdout and stderr in files outside Git that only the user can read (the run's runtime directory, or a fresh `mktemp -d` directory), beside the operation's other evidence. A stop or report names the command, its exit, the paths of those files and a short summary of the failure in your own words, never copying the tool's output, which may carry credentials or connection strings. What a tool does besides the worktree belongs to the project: the consent to create or remove the task worktree covers it, with no further question, warning or permission line.

**Stops.** Run each Git command below with `GIT_OPTIONAL_LOCKS=0` and with `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE` and `GIT_COMMON_DIR` cleared in that process, as [checkout state](../../independent-review/references/checkout-state.md#record-and-compare-git-evidence) says, so that `-C` reads the repository at the named path. Each has a required exit; any other exit, or a launch error, is unavailable evidence and stops the operation as a mismatch does. Every stop, a failed tool's included, keeps whatever exists: nothing is removed or forced after it.

**Live checkout.** `<path>` is the live task checkout when, in it, `git -C <path> rev-parse --show-toplevel` prints `<path>` (both with symlinks resolved), `git -C <path> rev-parse --path-format=absolute --git-common-dir` prints the same as for `<main>`, and `git -C <path> symbolic-ref --quiet HEAD` prints `refs/heads/<branch>`, each exiting 0.

**Removal check.** After a finish or discard tool, `git -C <main> worktree list --porcelain -z` exits 0 and holds no entry at `<path>` or on `refs/heads/<branch>`, and `git -C <main> rev-parse -q --verify refs/heads/<branch>` exits 1. A worktree or branch still present is a failure to report, never a reason to run a git removal after the tool.

- **Create** `<branch>` at `<base>`. First `git -C <main> rev-parse -q --verify refs/heads/<branch>`: exit 1 continues; exit 0 stops, naming the existing branch.
  - With a create tool: run it, giving it the branch and `<base>` where its arguments take them. Then `git -C <main> worktree list --porcelain -z` exits 0 and holds exactly one entry other than the main checkout's on `refs/heads/<branch>`, its HEAD equal to `<base>`, not marked `prunable`; its path is `<path>`, which must hold no newline, since `Checkout:` lines hold one line. `<path>` is the live checkout and `git -C <path> rev-parse HEAD` prints `<base>`. Then take a four-command boundary of `<path>` ([checkout state](../../independent-review/references/checkout-state.md#record-and-compare-git-evidence)): all four succeed, with empty status and diffs (ignored files the tool wrote do not show). A failed tool, any other listing or path identity, or a non-empty status or diff stops, naming the tool's command and exit as Running a tool says and what the listing, checks or boundary show.
  - Without one: `<path>` is the project's worktree path convention, otherwise `<main>/.worktrees/<branch>`. An existing `<path>` stops, naming it; otherwise run `git -C <main> worktree add -b <branch> <path> <base>`.

  `<path>` is the task's worktree path from then on.
- **Finish** `<path>` and `<branch>` (after the merge, or when the task commits nothing).
  - With a finish tool: immediately before running it, a fresh `git -C <main> worktree list --porcelain -z` exits 0 and holds an entry other than the main checkout's at exactly `<path>` on `refs/heads/<branch>`, not `prunable`, and `<path>` is the live checkout; a mismatch stops before the tool runs. Run it for `<path>`, then the removal check.
  - Without one: non-forced `git -C <main> worktree remove <path>`, then `git -C <main> branch -d <branch>`.

  A failure, or a worktree or branch still present, keeps what remains and is reported, never forced.
- **Discard** `<path>` and `<branch>` (a leftover the user chose to discard: unmerged, or merged and delivered again).
  - With a discard tool: the check before the tool as Finish does it, the tool, then the removal check.
  - Without one but with a finish tool: decide whether `<branch>` is merged into main. Resolve both by exact ref, `git -C <main> show-ref --verify --hash refs/heads/<branch>` and the same for `refs/heads/<main branch>` (main's branch), each exiting 0, so that no tag or other ref of a like name is read; then `git -C <main> merge-base --is-ancestor <branch sha> <main sha>`. Exit 0: the leftover is finished work and takes Finish with the finish tool, a failure stopping as a failed discard does. Exit 1: the git commands below. An unresolved ref or another exit is unavailable evidence and stops.
  - With neither tool (no ancestry check), or for an unmerged leftover: `git -C <main> worktree remove --force <path>`, then `git -C <main> branch -D <branch>`.

  A failure, or a worktree or branch still present, keeps what remains and is reported.

**The recorded path.** The task's worktree path is the one Create yielded. A delivery records it in the brief's and the handoff record's `Checkout:` lines; a follow-ups batch keeps it in its session and names it in its Report. Later steps use that path, or find the worktree by its branch in the worktree listing; none derives it again. `--resume` performs no operation and derives no path: it follows the rules' route to its end only to learn whether it names a create tool, running nothing. Worktree 1's path checks run on the brief's `Checkout:` only when the rules name no create tool and that is the path the git fallback derives; otherwise none run. Resume's gates bind the recorded `Checkout:` to the registered worktree.

**Report.** Each operation a tool performed adds one line to the run's report, `worktree <create|finish|discard>: <command> (project tool)`; an operation by git adds none, and a Discard that took Finish adds Finish's line. A delivery carries the line in its record's Report carries, a create line entering them when Brief creates the record, as Worktree 2's count lines do, and End's report names it beside those count lines; Inline, which keeps no record, and a `--no-merge` run report it there too.
