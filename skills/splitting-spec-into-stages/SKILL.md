---
name: splitting-spec-into-stages
description: Splits one large design spec without plans into ordered stages by appending a `## Stages` section, written by default in a visible child agent session where the user answers its questions. Use when a large unstaged spec should be split into stages before planning or before `delivering-spec-stages`.
---

# Splitting Spec Into Stages

For each clean/path gate and continuation below and in child briefs, use the four ordinary Git commands and identity checks in [checkout state](../independent-review/references/checkout-state.md#direct-use-preflight), with process-local `GIT_OPTIONAL_LOCKS=0`, actual exits and raw output files. These are own-paths gates over the spec in the repository holding it; unrelated staged or unstaged paths pass and stay untouched. A repository not holding the spec owns no path. A clean gate requires successful commands and empty status and diffs; path gates parse NUL-delimited status and compare exact repository-relative paths, including both rename paths. Failed or unavailable Git evidence stops the dependent action. Use ordinary Git for other read-only checks, retaining real exits. Evidence has the reference's ignored/untracked-content, Git flags/normalization, nested-repository and transient-write limits. Stage/commit only owned paths; write, merge and push authority stays explicit.


Follow [Agoflow](../child-sessions/references/agoflow.md#entry) before preflight for `--init [project]`, inspection (`--help [ROLE]`, `--profiles`, `--show-profile NAME`, `--dry-run`) and settings (`--profile NAME`, `--no-profile` or inherited).

`splitting-spec-into-stages <spec> [--splitter codex] [--splitter.run window|inline|subagent|background]` (split/splitter)

One spec per run. The splitter writes the spec's `## Stages` section, and `--splitter.run` places it ([Run](#run)). By default it is a child in a `window`, a visible session where it talks to the user, who answers its questions there, never through the root; a child in a `subagent` or `background` asks every question through the root; under `inline` this session is the splitter. The root classifies the spec, runs the splitter in the project checkout, waits, verifies Git/status facts and reports the stages. Outside `inline` it writes no document or mark, its one commit is Input 6's commit of the spec, and it never edits a child status. It invokes no other task skill: the user chooses what runs next. A stop placed "before any window" below comes, in every place, before the splitter starts.

Under `--auto` read child-sessions' [auto.md](../child-sessions/references/auto.md): the brief says `Auto: yes`, so the splitter asks nobody, in its window either, and each question it cannot settle by auto.md's [Deciding](../child-sessions/references/auto.md#deciding) step 1 reaches the root as `STATUS: blocked`; the root routes it and every question below that would go to the user by auto.md's Deciding, and the report lists `## Decisions`.

## Input

The project checkout is the top level of the current repository. When that top level is a separate docs repository (a `docs/superpowers` directory with its own repository), the project checkout is `git -C <docs-top>/../.. rev-parse --show-toplevel`; when that fails, ask the user for the project checkout (under `--auto`, routed by [auto.md](../child-sessions/references/auto.md#deciding)). Project-relative paths such as `**Spec:**` headers resolve against the project checkout, never the docs repository. Docs repository = `git -C <project>/docs/superpowers rev-parse --show-toplevel` when that directory exists, else the project checkout. Resolve the input; every stop happens before any window. An input naming no existing regular file (a missing path, a directory or other non-regular file, a task text) stops, naming it: "no such file; only an existing design spec is split into stages". Read the file completely and classify it by [task document paths](../planning-task-docs/references/document-paths.md), applying the first rule that matches:

1. **Plan**: a plan by task document paths. Refuse, naming it: "a plan, not a spec; only a design spec is split into stages".
2. **Spec**: a spec by task document paths. Run the spec checks below.
3. **Anything else** (a brief, a follow-ups file, any other file): refuse, naming it: "not a spec; only a design spec is split into stages".

Spec checks, in order:

1. `git -C <spec dir> rev-parse --show-toplevel` prints the docs repository; `<rel>` is the spec's path relative to it. Any other result stops, naming the spec's repository and the docs repository.
2. Locate the installed `planning-task-docs/references/stages-section.md` (the sibling [stages-section.md](../planning-task-docs/references/stages-section.md#recipes)) by absolute path. Missing: stop, naming `planning-task-docs` for the user to install. The brief's `Stage convention:` line names this path.
3. Run `stages_parse` from that file's Recipes on the spec, then follow its exit:
   - Exit 1 with stderr exactly `no "## Stages"`: the spec is unstaged; a `## Stages` line inside a fenced code block is no heading. Then check that a section appended at its end would be read: copy the spec to a temporary file outside Git, append the probe text `\n\n## Stages\n\n### Stage 01: Probe\n\n**Scope:** probe\n**Done when:** probe\n\n### Stage 02: Probe\n\n**Scope:** probe\n**Done when:** probe\n` (each `\n` one line feed), run `stages_parse` on the copy and remove it. Exit 0: continue. Exit 1: the spec ends inside a code fence that never closes (the Lines rule of the [display copy](references/stages-section.md#parsing-rules)), which would hide the appended section; stop: "the spec ends inside an unclosed code fence; close it and rerun". Exit 2: stop, reporting the stages evidence unavailable with the stderr reason.
   - Exit 2: stop, reporting the stages evidence unavailable with the stderr reason.
   - Any other exit (0, or exit 1 naming a broken section): the spec has a `## Stages` heading. Refuse: "already staged; edit the section by hand or run `delivering-spec-stages`".
4. Find its plans by task document paths, with no question, with or without a `**Stage:**` line. Any found: refuse, naming each plan: "already planned; splitting a spec whose work has started is a hand job".
5. No line of the spec matches `^Review: (clean|clean except disputed), `, except its last line when that line is a full review mark: the last line and mark pattern of [prefix-check.md](references/prefix-check.md#rule). The split keeps every other such line (a displaced stale mark, a malformed mark, a mark followed by an empty line, a quoted example) and Verify 8 rejects it, so stop, naming each such line by number and text: "a `Review:` line other than a final review mark; remove or reword it and rerun".
6. Commit the spec if it has uncommitted changes; checks 1-5 refuse first, so a refused run commits nothing. Preflight 2 runs before this commit, so its refusals commit nothing either. `<repo>` is the docs repository and `<rel>` the spec's path relative to it (check 1).
   - **Detect.** Take a fresh four-command boundary of `<repo>`; failed Git evidence stops, as at every gate. The spec has uncommitted changes (untracked, or tracked with staged or unstaged edits) when `<rel>` equals a path of the NUL-delimited status, either path of a rename or copy entry included.
   - **Commit.** With changes run `git -C '<repo>' --literal-pathspecs add -- '<rel>'`, then `git -C '<repo>' --literal-pathspecs commit -m 'docs: <basename>' -- '<rel>'`, and show `committed <rel> <sha7>`, with no question; without changes commit nothing. Each path and message is one literal shell argument, quoted for the shell that runs it (inside POSIX single quotes a single quote is written `'\''`; inside PowerShell single quotes it is doubled), and `--literal-pathspecs` keeps Git from reading a file name as pathspec magic. The pathspec commits the spec alone: other staged changes stay staged, unstaged and untracked paths stay as they are, and when the spec is one side of a staged rename only its own path is committed. A failing `add` or `commit` stops before any window, reporting Git's error.
   - **Confirm.** `git -C <repo> cat-file -e HEAD:<rel>` must exit 0: the spec is tracked at the docs repository's HEAD; any other exit is a Git problem and stops, reporting it.
   - **Order.** Preflight 1's own-paths gate runs after this commit, so it catches only a change made after it, and the docs HEAD it records is the one after the commit, so Verify 2's `<recorded HEAD>..HEAD` range does not contain the root's own commit.

`delivering-spec-stages/references/spec-checks.md` holds a display copy of this section from its first paragraph through spec check 3; keep them equal.

## Preflight

1. Resolve applicable project rules. Run the own-paths gate on the docs repository over the spec, `<rel>`. A hit stops, naming the path. Record the full HEAD of the docs repository and the spec's SHA-256.
2. Resolve split/splitter system and place together before edits or commits. Default to the [caller](../independent-review/SKILL.md#session-system) in a window. Announce other places and apply [refusals](../child-sessions/references/run-contract.md#refused-combinations).
3. Inline retains host settings. Otherwise resolve [launch settings](../independent-review/references/launch-settings.md#precedence) for the selected method and stop on unsupported or unverified pairs before launch.
4. Locate the installed `child-sessions/SKILL.md`. Outside `inline`, read its Run places section and [brief checklist](../child-sessions/references/brief-writing.md). Pass the absolute path of its `references/status-file.md` in the worker brief. The parent reads the schema when a report arrives. For a window, read [Locate and open](../child-sessions/SKILL.md#locate-and-open). For `subagent` or `background`, read [Launch and wait](../child-sessions/references/run-contract.md#launch-and-wait) for the selected place and its [Permissions](../child-sessions/references/run-contract.md#permissions). On a block or silent exit, follow [Questions and continuation](../child-sessions/references/run-contract.md#questions-and-continuation). Resolve its installed platform entrypoint by absolute path (Bash `scripts/child-session`; native Windows `scripts/child-session.ps1` through the installed PowerShell vector in its platform reference). Its command/status contract governs every call. Set `<runtime>` from its successful `runtime-dir` output, outside Git; under `inline` it holds only the recorded file. The child needs no superpowers skill: its brief names the stage convention by absolute path.
5. `<spec-stem>` is the spec's [Spec stem](references/stages-section.md#parsing-rules), its file stem without `-design` (`specs/2026-11-03-plain-design.md` → `2026-11-03-plain`), with every character outside `[A-Za-z0-9_-]` replaced by `-`. Window `split-<spec-stem>`, brief `<runtime>/split-<spec-stem>-brief.md`, status `<runtime>/split-<spec-stem>-status.md`, recorded file `<runtime>/split-<spec-stem>-recorded.md`, and for `background` run directories `<runtime>/split-<spec-stem>-run-<n>`; under `inline` only the recorded file is used. A live window of that name (`alive split-<spec-stem>` returns 0) is refused, naming it. Leftover runtime files of that name from an earlier run (brief, status, recorded file, their archived `-blocked-<n>` and `-rejected-<n>` copies, and run directories) are renamed to `<file>-old-<n>`, `n` the smallest unused number, after the check of run contract [Earlier runs](../child-sessions/references/run-contract.md#earlier-runs); no earlier file remains at the brief, status or recorded path.
6. Last, copy the spec's working file byte for byte to the recorded file (an ordinary file copy, never `git show`, whose blob can differ from the working file) and check that the copy's SHA-256 equals the one recorded in step 1. A difference stops: the spec changed during Preflight.

## Brief

Outside `inline`, fill [splitter-brief.md](references/splitter-brief.md) with absolute resolved paths, the place of Preflight 2 and `Auto:` (`yes` under `--auto`), following child-sessions' brief checklist, and write it to the brief path. Set `Stage convention:` and `Status contract:` to the absolute paths from Input and Preflight 4.

## Run

Tell the user the run owns the spec until it reports. Leave the spec to the splitter during the run. Other files remain theirs to change and commit. Work in the project checkout on its current branch.

Read the instructions for the place selected in Preflight 2: [window](references/run-window.md), [subagent](references/run-subagent.md), [background](references/run-background.md) or [inline](references/run-inline.md).

When the first child report arrives, read the [status schema](../child-sessions/references/status-file.md) before interpreting it, including an early block or failure. Apply it to each fresh report.

For each child, `done` proceeds to Verify. For `blocked`, show Questions verbatim with their options and recommendation. Obtain the user's answer, or route it by [auto.md](../child-sessions/references/auto.md#deciding) under `--auto`. Archive the status to an unused `<file>-blocked-<n>`, continue in the selected place and wait for a fresh report. For `failed`, report the failure, that the spec was not split and any commits it names. Preserve the checkout and runtime evidence.

## Verify

On `done`, all of these must hold:

1. Check the [full status format](../child-sessions/references/status-file.md), with `## Artifacts` listing exactly the spec by its absolute path.
2. Commits lists the child's own commits in the docs repository: each is in `<recorded HEAD>..HEAD` and changes only the spec (`git show --name-only --format= --no-renames <sha>`, relative to the docs repository). Every other commit of that range is the user's parallel work and leaves the spec unchanged; one that changes it stops Verify and goes to the user, naming the commit, never back to the child.
3. A fresh own-paths gate on the docs repository over the spec passes: the split is not left uncommitted.
4. The recorded file's SHA-256 still equals the recorded one. A difference is unavailable evidence: stop, keeping the window and status.
5. [prefix-check.md](references/prefix-check.md) returns 0, with `file` the spec and `recorded` the recorded file: the section was appended and at most a trailing `Review:` mark removed, nothing else changed.
6. `stages_parse` returns 0 on the spec.
7. The `## Stages` section holds a line starting `**Coverage:** ` after its last stage heading, as the Coverage rule of the [display copy](references/stages-section.md#parsing-rules) requires of a section this skill wrote.
8. No line of the spec matches `^Review: (clean|clean except disputed), `.
9. The report carries the settings line of launch-settings' [child settings check](../independent-review/references/launch-settings.md#child-settings-check); a known mismatch is disclosed in that line, with no question.

Exit 2 of `prefix_check` or `stages_parse` is unavailable evidence too: stop, keeping the window and status. A settings mismatch never goes back to the child: Verify 9 discloses it. A user commit changing the spec goes to the user per Verify 2. Any other mismatch goes back to the child once: archive the status to `<file>-rejected-<n>`, `n` the smallest unused number, continue the child in its selected place with one line naming the mismatch and requesting a fresh report at the same path, then wait and verify again. A repeated mismatch goes to the user, with window and status kept.

## Report

Report the spec path, its stages as `stages_parse` lists them (number and name, each with the first sentence of its `**Scope:**`), the repository and commits that hold the split, the Input 6 commit of the spec (`committed <rel> <sha7>`) when one was made, every stage the child reported larger than the guideline with its reason (its Checks lines), and every Out of scope line. When Verify 3's preflight listed paths other than the spec, add `unrelated uncommitted changes left untouched: <count>`, without listing them. Add one settings line: role `splitter` and the settings line of launch-settings' [child settings check](../independent-review/references/launch-settings.md#child-settings-check), with the source of each requested value. Under `--auto` add the `## Decisions` of [auto.md](../child-sessions/references/auto.md#decisions): the root's own and those of the child's status. After a verified `done`, remove the recorded file and, for a window, `close split-<spec-stem>`; otherwise the window, status and recorded file stay for the user. Nothing is reviewed, planned or executed here: the next step is `refining-task-docs <spec>`, then `delivering-spec-stages <spec>`.
