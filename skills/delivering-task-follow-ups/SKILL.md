---
name: delivering-task-follow-ups
description: Use when findings left in a delivered task's follow-ups files need investigation, correction and verification, including difficult defects, or when follow-ups that require new behavior or architectural decisions need to become tasks and be delivered.
---

# Delivering Task Follow-ups

`delivering-task-follow-ups <follow-ups file|directory>... [--run inline|background|window] [--model M|cli-default] [--effort E|cli-default] [--agent <claude|codex>[:<command>]] [--parallel N] [--impl solo|subagents|direct] [--reviewer-run background|window] [--reviewer-model M|cli-default] [--reviewer-effort E|cli-default] [--reviewer-agent <claude|codex>[:<command>]] [--reviewer-dual] [--language "<free-form language>"] [--auto]`

The **fixer**, the session performing this skill, gives every finding one outcome: **fix** (fixed in the batch), **drop** (removed with no change), **brief** (moved into a task brief for the [chain](#chain)) or **keep** (left in its file because the user chose so or a blocker held). The fixes form one **batch**, made by the fixer itself on the batch's own [branch](#branch) in a worktree of the project checkout, with no spec, plan or implementing subagent per finding: the checks run once after all fixes, one commit holds the batch, one `review-fix-loop` reviews it on the branch, and the branch reaches main by the [landing](#landing) a delivered task uses. Use a [researcher](#difficult-findings) when the cause or safe fix remains unclear. A brief of the class Brief goes to `delivering-task` as written; a brief of the class Plan goes through `planning-task-docs` and `refining-task-docs` first. The aim: the run ends with no finding left in the input files other than those kept by the user's choice or a blocker. Further [generations](#next-generation) of the same run settle the findings the run's own review and deliveries leave.

Keys:

- `--run` places the fixer: `inline`, the default, is this session; `background` or `window` moves the whole skill to one child ([Run elsewhere](#run-elsewhere)). Any other value, `subagent` included, stops before anything starts, naming it: the fixer starts subagents and a reviewer, which a subagent cannot hold on every host.
- `--model` and `--effort` set the fixer. Under `inline` they are refused before anything starts: "the fixer is this session". Elsewhere the launcher consumes them.
- `--review` (an older key) is refused before anything starts: the batch is always reviewed by `review-fix-loop`.
- `--reviewer-run`, `--reviewer-model`, `--reviewer-effort`, `--reviewer-agent <claude|codex>[:<command>]` and `--reviewer-dual`: to the batch's `review-fix-loop` (the last two as its `--claude`, `--codex` or `--dual`, a launch command as `=<command>`) and, as given, to every `refining-task-docs` and `delivering-task` call of the chain. `--reviewer-run subagent` is refused before anything starts, naming `background` and `window`: a native subagent has no native review command. Refused before anything starts too, naming the key and its value: `--reviewer-agent` with a value whose system part is other than `claude` or `codex`; `--reviewer-agent` together with `--reviewer-dual`; `--reviewer-dual` together with any `--reviewer-model`, `cli-default` included (under the dual review `review-fix-loop` asks which reviewer a `--reviewer-model` is for, and no key says which). These refusals belong to this key list, before anything starts: under [Run elsewhere](#run-elsewhere) the launcher applies them before launching. The user's words choosing a reviewer ("a dual review by Claude and Codex", "let Claude review it") count as these keys: map them at entry and announce the mapping, then carry the keys themselves, since neither a chain call nor a child sees the words: in the chain calls' arguments and, under Run elsewhere, in `Arguments:`.
- `--language`: the language of the briefs this skill writes ([task brief](references/task-brief.md#content)), and to the chain's `planning-task-docs` call.
- `--agent`: to every chain call. `--impl` and `--parallel`: to the chain's `delivering-task` call, `--impl` as [Deliver](#deliver) says for mixed documents. A key not given is not passed: each nested skill resolves its own defaults, validates what it receives and decides its implementation mode. The implementer runs in `delivering-task`'s default place unless the user's words set it ("implement without a window"): announce the mapping and pass that place as `--run` to the `delivering-task` call.

Under `--auto` read child-sessions' [auto.md](../child-sessions/references/auto.md): every question below that would go to the user is routed by its Deciding, every brief this skill writes says `Auto: yes`, and the Report lists `## Decisions`.

## Run elsewhere

For `--run window` or `background`, follow [Launch the fixer](references/launch-fixer.md).

## Preflight

1. **Checkout.** Find the project checkout as [Input](#input) 3 says. Require it, and its separate docs repository when there is one, each on its main branch, by a four-command boundary of [checkout state](../independent-review/references/checkout-state.md#direct-use-preflight) each, with process-local `GIT_OPTIONAL_LOCKS=0`; failed Git evidence stops. Uncommitted changes are allowed and stay untouched. Staged changes in the main checkout hold the batch's landing and every merge of the chain (a merge runs only while the index equals HEAD): when there are any, name them to the user now, as information.
2. **Skills.** Locate the installed `review-fix-loop`, `planning-task-docs`, `refining-task-docs`, `delivering-task` and `child-sessions` SKILL.md files by absolute path, and read none of them yet. A missing one stops before anything runs, named for the user to install, so that no run stops for a missing skill after its batch commit.

## Input

1. Each argument is a follow-ups file (a name ending `-follow-ups.md`, or `-tails.md`, the older format of the same file) or a directory, which contributes every such file directly inside it (not recursive), in file-name order. Any other file is refused, naming it, before any work.
2. A file holds sections headed `## <branch> @ <sha7> (<YYYY-MM-DD>)` (an older file may have none); each line starting with `- ` is one finding, in the form `- <what> — <where> — <why>`. Keep older finding formats as written. With no finding in any file, report "nothing to settle" and stop.
3. The project checkout is the top level of the current repository. When that top level is itself a separate docs repository (a `docs/superpowers` directory with its own repository), the project checkout is `git -C <docs-top>/../.. rev-parse --show-toplevel`; when that fails, ask the user (under `--auto`, routed by [auto.md](../child-sessions/references/auto.md#deciding)). Every follow-ups file must lie in the project checkout or in its separate docs repository (`<project>/docs/superpowers`), and a tracked one must have no uncommitted changes (`git status --porcelain=v1 -z -- <file>` empty, with `GIT_OPTIONAL_LOCKS=0`); refuse any other file, naming it and the reason, before any work. Each finding's `<where>` resolves against the project checkout.
4. Read the project rules (`AGENTS.md`, `CLAUDE.md` and the like): they decide what a fix must satisfy and which checks [Verify](#verify) runs.

## Recheck

Investigate every finding against the code as it is now before choosing its route. Locate the current code even when the recorded location has moved. Use [Difficult findings](#difficult-findings) if initial investigation cannot establish the cause or a safe correction. Consult the adjacent plan and its spec only when needed to understand the finding. Answer three questions for every finding, in this order, each from evidence in the current code: is it current (does what it describes still exist), is it confirmed (a defect or a needed change, or the code stands as it should), and, for a current and confirmed finding, what is the best solution. Put each finding in one class (capitalised they are classes; in lower case a brief and a plan are documents):

- **Resolved**: the defect no longer exists (fixed later, the code removed, the point made moot). Evidence: the `path:line` or commit that shows it.
- **Declined**: current, but not to be changed. Three cases, each with its evidence: the recheck contradicts the finding and the described behavior is correct (the `path:line`, test or document that shows it); the spec, the plan or the project rules mandate the behavior and the finding names no harm beyond disagreeing with them (the quoted mandate); the finding's `<why>` records a decision already made to leave it, an owner's decision or an accepted risk, and a revisit condition recorded with it (`revisit only if …`) has not come (the quoted record, and for a revisit condition the `path:line` showing it has not come).
- **Fix**: investigation establishes a correction to the intended behavior or existing contract. This is the default for confirmed defects, including changes across several files or modules. The fixer chooses ordinary implementation details. Required checks never decide the class, since [Verify](#verify) runs them once for the whole batch.
- **Brief**: resolving the finding requires choosing new behavior, changing a public contract or substantially restructuring the architecture; the fixer has chosen the solution, and one brief can state it so that an implementer needs no further decision. It is delivered from its brief.
- **Plan**: a task that meets the same threshold (new behavior, a changed public contract or substantial restructuring) and that a brief cannot carry, for one of three reasons the fixer names. `rules`: the project rules require a spec or a plan for a change of this kind. `open decision`: a decision about what the result should do stays open after the investigation, since the code, the project's documents and the finding's record do not settle it, and it is the owner's to make. `structure`: the solution needs a design a brief cannot hold, such as new interfaces, data formats or a migration across modules, or work in stages whose later steps depend on the design of the earlier ones. Difficulty, file count and the amount of code alone do not qualify. Without one of the three reasons the class is Brief.

A reason to wait recorded in `<why>` is evidence to weigh, never a class. A decision already made gives Declined. A decision *left* to someone (`the owner's call`, `needs a decision on …`) is not a decision made: the fixer makes it when the code and documents settle it (Fix or Brief), otherwise the finding is Plan with `open decision`. A deferral for scope or time (`deferred minor`, `out of scope`, `deferred at the round limit`) is no reason to leave a defect: the finding takes Fix, Brief or Plan by its own content. A revisit condition that has come gives no Declined.

When `<why>` carries two positions, check both against the code and choose. The finding's position confirmed gives Fix, Brief or Plan; the other position confirmed gives Declined, its evidence naming the rejected position; a question code cannot settle, about what the result should do, gives Plan with `open decision`.

For Fix record the exact correction. For Brief and Plan record the chosen solution, rationale and rejected alternatives. For Plan with `open decision`, include the recommendation and the open question.

Put the Brief and Plan findings into groups, one group per future task. Findings that share a mechanism, a module boundary or a design decision go together, and findings whose fixes depend on each other always go together, so that every group is a task independent of the others. A Fix finding whose correction depends on a Brief or Plan finding's solution joins that group and takes its class. A group may hold a single finding. A group holding at least one Plan finding is a Plan group, carrying every reason of its Plan findings; every other group is a Brief group. Give each group a short title naming the change (`OAuth state hardening`).

Finish with current evidence and a supported class for every finding. If evidence or access is unavailable, request what is missing and continue independent findings. Keep a finding only by owner choice or a concrete blocker such as a needed dirty path, a check failure repaired by undoing the fix, or unavailable evidence.

### Difficult findings

If initial investigation leaves the cause or safe correction unclear, follow the [researcher procedure](references/research.md).

## Select

Show one table: `# | file | finding (short) | class | group | evidence or change`, followed by one line per group: its class, its title and its findings' numbers. For a Brief or Plan finding the last column holds the chosen solution in one line and, for Plan, the reason. Propose an outcome for each finding: Fix → **fix**; Resolved → **drop**; Declined → **drop**; Brief → **brief**, delivered as written; Plan → **brief**, planned first. Every finding has a proposal. Ask the user one question: confirm or change the outcomes and the groups (keep any finding; fix or brief a Declined one; move a finding, merge or split groups, retitle one; change a group between Brief and Plan, which plans a Brief group first or delivers a Plan group from its brief). A Plan group with the reason `rules` among its reasons is delivered from its brief only on the user's explicit choice, shown with the rule it sets aside; one with the reason `open decision` only when the answer settles that decision, after which the brief is rewritten with it in Solution and `None` under Open questions. Say in the question that, on confirmation, a worktree and branch are created from main ([Branch](#branch)), the fixes are made, checked and committed there and reviewed by `review-fix-loop`, whose fix commits land on that branch too, and the branch is landed on main, after which the worktree and branch are removed. Say that the answer also covers the fixes and drops of later [generations](#next-generation), their branches, commits, landings and cleanup. Say that merge-candidate checks run during the landing and that the answer also authorizes a rerun of the batch there and the corrective commit in [Landing](#landing) if a batch change causes one to fail. The briefs go through delivery, a Plan group's after planning: the answer is the consent to those commits, and no other question about them follows. No edit starts before the answer.

A finding the user moves changes the groups as the user says; a Fix or Declined finding the user chooses to brief joins the group the user names, or a group of its own. Apply the Plan reasons again to every changed group before accepting its route. A grouping that splits a dependency is not accepted: name the dependency and ask again. The exact-change requirement selects the direct batch route after investigation; findings meeting the Brief or Plan criterion take **brief** and the [chain](#chain). When the user disputes a Brief, Plan or Declined finding's class, recheck it. Under `--auto` the proposed outcomes and groups are the skill's recommended options and settle this question by [auto.md](../child-sessions/references/auto.md#deciding).

## Branch

After Select, before any edit, create the batch's branch from main's HEAD, the batch's **base**:

- **Name:** `fixes-<stem>` in generation 1 and `fixes-<stem>-g<n>` in generation `n`, `<stem>` the stem of the first follow-ups file the run's first generation took, without `-follow-ups` (or `-tails`); validate it with `git check-ref-format --branch`.
- **Worktree:** at `delivering-task`'s [worktree path](../delivering-task/references/task-names.md#worktree-path): `git -C <project> worktree add -b <name> <path> <base>`. An existing branch of that name (`git -C <project> rev-parse -q --verify refs/heads/<name>` exits 0) or an existing path stops before any edit, naming it.

Fix, Verify, Briefs and files, Commit and Review then work in this worktree. Write ignored material (check records, test notes, RED and GREEN results, an ignored follow-ups file or brief) by absolute path in the main checkout, as `delivering-task`'s implementer brief has workers do, so that removing the worktree keeps it.

## Fix

1. Record the main checkout's status (`git status --porcelain=v1 -z`, with `GIT_OPTIONAL_LOCKS=0`) before the first edit. A path with uncommitted changes there holds another writer's work: never edit, revert, stage or commit it there. A chosen finding whose fix needs such a path is not fixed, since the landing's dirty-path gate would hold it: its outcome becomes keep, with the reason `uncommitted changes in <path>`.
2. Apply the smallest correction for each chosen fix within the project rules, in the batch worktree. Verify the batch together, with any required baseline run on the version at HEAD.
3. When an approved fix proves difficult, use [Difficult findings](#difficult-findings) if its cause or safe correction remains unclear, then continue the correction in this batch. Only evidence meeting the Brief or Plan criterion returns that finding to Recheck and Select: undo only your own edits for it, identify the solution or the open decision, and propose **brief** with its group and class. Reuse existing authorization when it covers this route; otherwise obtain the changed selection through Select (including its `--auto` routing). Continue independent findings, then carry the selected brief through the chain in this run.
4. Anything you notice outside the chosen findings goes into the Report, unfixed.

## Verify

After the last fix and before the commit, run once the checks the project rules require for the batch's changes except [merge-candidate checks](../independent-review/references/checkout-state.md#merge-candidate-checks). Include any documented narrower form required by that reference and record which fixed findings each check covers:

- A check the rules require on the code before the change (a baseline) runs on the version at HEAD: nothing of the batch is committed yet.
- Checks independent of each other may run in parallel.
- A failing check is repaired within the batch when the repair stays inside the chosen findings. Otherwise undo the edits of the findings it implicates, change their outcome to keep with the reason, and run the checks that failed again.
- A required check that cannot run here is reported as unavailable, never replaced by another check; the commit still follows.
- Keep each check's command, cwd and exit, and for a check that is an agent run (a fresh subagent following a skill or a scenario) its record paths. A record a check writes into a tracked path the project does not ignore is an owned path of the [Commit](#commit).

Record the deferred commands as `pending: merge candidate` for [Review](#review).

Verify is done when every required check has an exit, an unavailable reason or a pending merge-candidate entry, and every fixed finding is covered by a passing check, listed for coverage after review by a merge-candidate check, or named as uncovered. A check covers a finding only when it exercises the changed code: a suite that passes without reaching that code leaves the finding uncovered.

## Briefs and files

1. Write one brief per group that holds at least one finding with the outcome brief, from [task-brief.md](references/task-brief.md): its path, name and content rules are there. Every finding with the outcome brief stands, verbatim, in exactly one written brief.
2. In each follow-ups file, delete the lines of the fixed, dropped and briefed findings; every other line stays byte-identical, headings included (they record the original review). A file the project tracks is edited in the batch worktree; one the project ignores, or one in the separate docs repository, in place, its fixed findings' lines deleted only after the landing merges ([Landing](#landing)). A brief the project tracks is written in the batch worktree. A section left with no `- ` line is removed, from its `## ` line to the next line starting with `## ` or the end of the file. A file left with no `- ` line is deleted. A written file has one blank line between sections and ends with exactly one newline.

## Commit

1. The owned paths are the files changed for fixes, the check records Verify named, each written brief that lies in this repository (new, so not yet tracked), and each changed or deleted follow-ups file tracked in this repository. A follow-ups file or brief the project ignores (`git check-ignore -q` exits 0) or one in the separate docs repository stays uncommitted; report where it is. With no owned path, commit nothing, report `not committed: nothing to commit`, remove the worktree and branch (non-forced `git worktree remove <path>`, then `git branch -d <branch>`; a failure is reported, never forced) and go to the [chain](#chain); run no commit command, since `commit --` with no path commits the whole index.
2. Commit the owned paths on the batch branch in its worktree, with no further question: Select's answer is the consent. Stage and commit with `git --literal-pathspecs add -- <paths>` and `git --literal-pathspecs commit -m <message> -- <paths>`, each path and the message one literal shell argument, so that other staged changes stay out of the commit; `add` of a deleted follow-ups file stages its removal. The message follows the project rules; by default `follow-ups: settle <n> findings`, `<n>` the fixed, dropped, declined and briefed findings, with one body line per finding, `fixed: <what>`, `dropped: <what>` for a Resolved finding, `declined: <what> — <reason>` for a Declined one or `brief <brief file name>: <what>`; the body is the record of a finding closed without a change.
3. After the commit, require its changed paths (`git show --name-only --format= --no-renames <sha>`) to equal the owned paths; report a mismatch with the commit SHA.

## Review

When the batch commit holds at least one fixed finding, perform the installed `review-fix-loop` `inline` in this session, in the batch worktree, which is its loop owner, with `--reviewer-run`, `--reviewer-model`, `--reviewer-effort` and `--auto` as given and the system key the keys name (`--claude`, `--codex` or `--dual`, as `--<system>=<command>` when `--reviewer-agent` carries a [launch command](../child-sessions/references/run-contract.md#launch-command); none without `--reviewer-agent` and `--reviewer-dual`, so the reviewer is the system opposite to the fixer's). Select's answer is the request's authorization of its task-state and fix commits on the batch branch. Its step 1 scope:

- **Task:** the batch worktree and its branch; the fixed task base is the batch's base.
- **Requirements:** each fixed finding's line with the change made for it. The same defect as a fixed finding, found elsewhere in the project and not in a kept finding, belongs to that finding: it is fixed in the round, not outside scope.
- **Task paths:** none.
- **Checks:** the Verify checks that are commands form its suite, which it runs by its own rules. The agent-run checks are evidence, passed as completed results with their record paths and never part of the suite; its fixes start no new agent run. A required check Verify reported unavailable is passed as unavailable coverage, so the review cannot end clean; report that with its result. Pass each merge-candidate check as `pending: merge candidate` with its command.

Its fix commits land on the batch branch. Its `clean except disputed` and `blocked` ends follow its own rules; a blocked review stops before the [landing](#landing).

After a review that ends `clean` or `clean except disputed`, write the loop's deferred, outside-scope and disputed findings by `delivering-task`'s [Write follow-ups](../delivering-task/references/follow-ups.md) with `--doc <dir>/<stem>.md`, where `<dir>` and `<stem>` are the directory and the stem without `-follow-ups` of the first follow-ups file the run's first generation took (no document needs to exist at that path; `<dir>` lies in the batch worktree when the project tracks it), so that they go into `<stem>-follow-ups.md` as a new section, the file recreated if this run deleted it, with `--no-commit` when a [Commit](#commit) of this run left that file uncommitted, `--branch fixes-<batch commit sha7>`, `--head` the last reviewed HEAD and `--checkout` the repository holding `<dir>` (the batch worktree when tracked). Its Commit section decides whether the file is committed or written locally; a tracked file's commit is on the batch branch and reaches main with the landing. With no such finding, write nothing after the batch's first review. After a later review of the batch (the Rerun's loop, or the loop resumed on a corrective commit), write the section again even with none: it names the findings the latest loop left together with those of an earlier loop that still apply to the branch being landed, each rechecked against it as [Recheck](#recheck) does (a resolved one is dropped), and is cleared when none remains.

## Landing

Only a verified batch lands: its review ended `clean` or `clean except disputed` and every required check passed; a batch commit holding no fixed finding runs no review and lands without that condition. A blocked review, or a failed or unbound required check, stops before the landing: the branch and worktree stay, neither the [chain](#chain) nor another generation runs, and the Report names the branch. Pending merge-candidate checks do not run before the landing.

Land the branch by `delivering-task`'s [landing](../delivering-task/references/landing.md), this session being both its root and its implementer: its base is the batch's base, its merge is `delivering-task`'s [Merge](../delivering-task/references/accept.md#merge) 2 in the project checkout (or the landing's direct merge), and its report facts stay in this session for the Report. The landing's returns are this session's own work, each followed by the landing again from its Procedure 1:

- **Rerun** (the main-moved return): in the worktree, rebase the branch onto main's HEAD `<sha>`, run the Verify checks again, then one fix-review round as a new `review-fix-loop` invocation on the rebased branch, scoped as Review says with `<sha>` as its fixed base, and write its follow-ups as above; the first loop's record stays as it was. `<sha>` becomes the batch's base. A rebase that stops on a conflict is aborted (`git rebase --abort`) and stops the batch as a blocked review does.
- **Merge candidate** (main not moved): run each pending merge-candidate check once on the branch HEAD, the candidate, binding its result to that HEAD by the [suite contract](../independent-review/references/checkout-state.md#run-and-hand-off-a-suite).
- **Independent rebase**: rebase the branch onto main's HEAD `<sha>` with no review round, then require the rebased branch to carry the reviewed change byte for byte: the delta of `<batch base> <branch HEAD before the rebase>` equals that of `<sha> <rebased HEAD>` (the landing's [delta](../delivering-task/references/landing.md#landing)). Equal: when the branch holds the batch's follow-ups section, write it again as above with `--head` the rebased commit of the last reviewed HEAD (the rebased branch's commit at the same position from its base, which must carry the subject of the reviewed one and give a delta from `<sha>` equal byte for byte to that of `<batch base> <last reviewed HEAD>`; when none does, continue as the Rerun bullet does after its rebase), keeping its `--branch` value, so that the section names a commit the landing brings to main; require the heading in the committed file at the new branch HEAD (`git show <HEAD>:<file>`) to name that commit, stopping the batch as a blocked review does when it does not; and run the landing's [integration checks](../delivering-task/references/landing.md#integration-checks) on the new branch HEAD, a failing or unavailable one continuing as the Rerun bullet does after its rebase; then run the pending merge-candidate checks on the result as above. Unequal or unavailable (the rebase dropped or changed a commit): continue as the Rerun bullet does after its rebase. Either way `<sha>` becomes the batch's base.

A failure the batch caused on a candidate authorizes one corrective commit: confirm that a scoped round fits the loop limit, apply [the affected-check gate](../review-fix-loop/SKILL.md#2-commit-the-reviewed-state) with the full candidate commands still pending, resume the latest loop record on the corrective commit and, after a successful review of the correction, write its follow-ups as above, replacing the batch's section, then run every pending candidate check on the resulting HEAD whose previous pass cannot be retained. Every merge-candidate check passes before the merge; one still failing, or a failure outside the batch the project rules do not settle, stops the batch as a blocked review does, its landing released.

After the merge's checks, remove the worktree and branch (non-forced `git worktree remove <path>`, then `git branch -d <branch>`; a failure is reported, never forced), then delete from an ignored or separate-docs follow-ups file the lines of the findings fixed on the branch ([Briefs and files](#briefs-and-files) 2). A stop of the landing (a gate, a conflict, main suspect) keeps the branch and worktree and those lines, names the branch holding their fixes, and runs neither the chain nor another generation.

## Chain

After the [landing](#landing), from main, follow the [delivery chain](references/chain.md) when selected briefs exist. Otherwise go to [Next generation](#next-generation).

### Plan and refine

[Plan and refine](references/chain.md#plan-and-refine) requires a plan review mark before delivery.

### Deliver

[Deliver](references/chain.md#deliver) passes eligible documents to delivery.

### Nested calls

[Chain calls](references/chain.md#nested-calls) use the shared phase contract.

## Next generation

The user's input is generation 1. The next generation's input is the sections this generation wrote: Review's and those of the follow-ups files reported for the documents the chain delivered on main; every other line, a kept finding's included, stays as it is. With a finding in them, go back to [Recheck](#recheck) with those sections; with none, when the batch stopped before or during its landing, or when a delivery left main suspect, go to [Report](#report). Each generation makes its batch on its own [branch](#branch), from main as the previous generation's landing and chain left it. In a later generation:

- **Recheck:** a finding this run wrote is current by its record; establish only whether it is confirmed, and its solution.
- **Select:** the first generation's answer covers fix and drop, which apply with no question; a finding the user kept stays kept wherever it is reported again. Ask only about the proposed briefs, in one question for the generation (under `--auto`, routed as Select says).
- **Limit:** with findings left after generation 5, ask before each further generation whether to run it or go to Report; under `--auto`, go to Report.

## Report

One Report follows the last generation. Account for every finding of every generation. A written brief is an intermediate result: report its chain's delivery result or the concrete stop and remaining work. Completing the direct batch alone does not complete the selected brief tasks.

- A table of every finding: `# | gen | file | class | outcome` (fixed, `dropped: resolved`, `dropped: declined — <reason>`, brief `<brief file name>`, kept with reason, abandoned with reason). Below it, each declined finding's line verbatim with the reason in one clause: a follow-ups file the project ignores has no commit holding it.
- The files changed, each Verify check, run once under Verify, with its command and exit (or its unavailable reason), each merge-candidate check with the HEAD and exit of every run or the reason it did not run, and every finding still uncovered with its reason. Give the batch branch, the batch commit SHA or `not committed: <reason>`, the landing's line with its waits, takeovers and integration checks and the merge SHA, or where the batch stopped with its branch and worktree kept, and list the follow-ups files updated, deleted or left local.
- Each research assignment: finding numbers, agent identity, requested and effective model/effort with evidence or unavailable reason, result location, and how its findings were checked and used.
- The review: the batch review's reviewer system (the key passed, or the system opposite to the fixer's), `review-fix-loop`'s final verdict, rounds and commits, its deferred and disputed findings, and the follow-ups file they were written to with its count and commit (or where it was written locally); or `review skipped: no fixed finding`.
- The briefs, in the order Select listed the groups, and a table of their tasks: `task | class | brief | spec | plan | refine | delivery | merge SHA | follow-ups count`, each phase's outcome as its nested call's Report gave it, `-` for a phase the chain did not reach (`spec`, `plan` and `refine` always for a Brief task), and the reason where a chain ended.
- The settings lines of the delivery's Report, and for each call: phase agents: `subagent`, model and effort set as launch-settings' Nested agents says (Opus / Sol `high`); `<p>` Prepare and `<a>` Accept agents. Add this session's own `Wait:` line and window dialog counts as child-sessions' [Dialogs](../child-sessions/SKILL.md#dialogs) records them (answered, declined, escalated), each worker whose inline place ran as `subagent`, and each call that ran `inline` with the shared contract's reason.
- Under `--auto`, the `## Decisions` of [auto.md](../child-sessions/references/auto.md#decisions): this session's own and those of every nested call's status.
- What remains, as commands to run by hand:
  - each task whose chain ended, with the next skill for it (`planning-task-docs <brief>`, `refining-task-docs <plan>`, `delivering-task <plan>`, or `delivering-task <plan> --resume` when its delivery left a branch or worktree; for a Brief task `delivering-task <brief>`, or `delivering-task <brief> --resume` likewise), and where to look (the nested call's brief and status file, its last phase's handoff record including the queue record/state file for a queue, and the worker status file and window its Report names). After a stop inside a cycle, a rerun derives states from Git and the documents: a planner/refiner's live window is its skill's own refusal when that call runs again; a delivery branch/worktree takes resume or discard. Settle Earlier runs before another watcher on a possibly live child;
  - each follow-ups file still holding kept findings, with its count of `- ` lines, and anything noticed outside the chosen findings;
  - each follow-ups file left after the last generation, for another `delivering-task-follow-ups` run.
