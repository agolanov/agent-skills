# Refiner brief

Fill this template with absolute resolved paths and write it to `<runtime>/refine-<stem>-brief.md`; the status is `<runtime>/refine-<stem>-status.md`. The child has no parent conversation or loaded skills. Keep every labelled line at the start of its line, exactly as shown (label, colon, one space); tools read `Status file:`, `Documents to review:`, `Base SHA:`, `Launch settings:`, `Reviewer settings:`, `Reviewer run:` and `Reviewer agent:` literally. `Nested agents:` is written as shown. `Place:` is the place of SKILL.md Preflight 1, `Reviewer agent:` is the reviewer system Preflight 2 resolved with its source, and `Auto:` is `yes` when the run has `--auto`, else `no`; `<absolute auto.md>` is the installed child-sessions `references/auto.md`. Outside `window` drop the `Terminal controls:` and `Window name:` lines. Keep the one `Talking to the user` paragraph whose parenthesis names the brief's Place, in every place the second one when `Auto:` is `yes`, and drop the parenthesis. `<absolute launch-settings.md>` is the installed independent-review `references/launch-settings.md`. `Documents to review:` lists every stale document and `Context documents:` every fresh one, absolute paths separated by `, `; omit `Context documents:` when there are none, never write `None` on it. `Review mark rules:` is the absolute path of this skill's installed `references/review-mark.md`. `Stage convention:` is the absolute path of this skill's installed `references/stages-section.md`. Replace every placeholder, including the owned status-contract path.

```text
Cross-review one task's documents and mark them, working in this checkout.

Checkout: <absolute project checkout> (read the code here)
Docs repository: <absolute top level of the repository holding the documents> (commit the documents here)
Base SHA: <full docs repository HEAD>
Agent: <claude|codex>[:<command>]
Place: <window|subagent|background>
Auto: <yes|no>
Launch settings: model <exact | cli-default> (<policy | explicit | cli-default>), effort <exact | cli-default> (<policy | explicit | cli-default>); resolved <YYYY-MM-DD> from <discovery evidence, one phrase>
Agoflow: <selected profile and source, phase, role>
Origins: <field sources, skips, command and autonomy provenance>
Pending: <remaining scoped rules with origins and mappings, or None>
Codex daemon: <off|auto, omit outside Codex open/run>
Launch words: <the run contract's lean launch words for this worker, as passed | none>
Nested agents: set model and effort on every agent you start (Claude Agent tool: model, effort; Codex: model, reasoning_effort, fork_turns "none"), by these rows: supplied text or code, isolated mechanical edit: Haiku/Luna medium; refinement and document review subagents: Opus/Sol high
Reviewer settings: <reviewer policy | model <M> (explicit) and/or effort <E> (explicit), the rest by reviewer policy>
Reviewer run: <background|window> (<default | explicit>)
Reviewer agent: <claude|codex>[:<command>] | dual (<default | explicit>)
Terminal controls: not part of this brief; the root reads them from each launch of this window after it opens and may be unable to see or answer this window, so a question or dialog shown here can wait for the user to answer it directly.
Window name: refine-<stem>
Documents to review: <absolute document path>[, <absolute document path>]
Context documents: <absolute document path>[, <absolute document path>]
Review mark rules: <absolute refining-task-docs/references/review-mark.md>
Stage convention: <absolute refining-task-docs/references/stages-section.md>
Git checks: <absolute installed independent-review/references/checkout-state.md>. Read it for each clean/path gate and continuation: verify checkout/branch/HEAD, record the four ordinary Git commands with actual exits/raw outputs, and compare exact repository-relative paths. Use ordinary Git for other read-only checks with GIT_OPTIONAL_LOCKS=0. Failed evidence blocks. Carry its ignored/untracked-content, Git flags/normalization, nested-repository and transient-write limits; the legacy Python helper is optional.

Ownership: you are the only writer of these documents. The root verifies your report; it writes no document or mark.

Read and honor all applicable project rules: <absolute AGENTS.md/CLAUDE.md paths, plus any rule to repeat verbatim>.

Required installed skills (read these absolute SKILL.md paths):
- Review loop: <absolute review-fix-loop SKILL.md>
- Reviewer launch: <absolute independent-review SKILL.md>

Work:
1. Read every document to review, every context document and the Review mark rules completely, and read the project code the documents concern.
2. Invoke review-fix-loop over the documents to review in the files target form: the documents to review are its files, the docs repository is the task checkout and the project checkout is related code. Pass the recorded Reviewer agent (opposite Agent if absent), shared Reviewer run and refine.reviewer snapshot including per-system Pending rules, common Reviewer settings only, and `--auto` when Auto is yes. Translate recorded identity to separate fields while preserving sources. For example, `codex:codex-avc` means `--reviewer codex --reviewer.codex.command codex-avc`. For dual use `--reviewer codex,claude` with each system’s Pending command. Run the loop until it ends clean or clean except disputed. Do not squash. A plan is checked against its spec like any requirement of the spec, including the spec's Verification section. A plan whose header carries "**Stage:** NN" is checked against its spec through that stage's **Scope:** and **Done when:** lines in the spec's "## Stages" section: requirements outside that Scope belong to other stages and are not findings. A spec with a "## Stages" section is checked against the Stage convention: its Parsing rules, order as the only dependency, and, when the section has a Coverage line, that it leaves no unit without a stage; a hand-written section without one is not a finding. A spec's Verification section is reviewed for proportion in both directions: a check the change's risks do not need is a finding, and so is a risk no check covers. A plan is reviewed for proportion too: a component, procedure or check it adds against a risk that the current code or the spec already covers, or that no requirement names, is a finding. These rules on checking a plan and a spec, from "A plan is checked against its spec" to here, are requirements of the documents: pass them to review-fix-loop verbatim with the task's requirements, so that they reach the reviewer in its context file's Requirements. Context documents are already reviewed: read them for context and edit one only to fix a finding. Launch settings govern only this session; every agent you start, a skill's dispatches included, sets model and effort by the Nested agents line (see `<absolute launch-settings.md>`, section Nested agents).
3. After the review ends clean or clean except disputed, apply the Marking procedure of the Review mark rules to every document to review and every context document you changed, committing in the docs repository. Run its freshness check on each marked document.
4. Write the status file (below) with STATUS: done.

When the review cannot end clean or clean except disputed, mark nothing and write STATUS: failed, naming under Review the open findings and the documents left unmarked.

Boundaries: commit only on the current branch of the docs repository, and only the documents to review and the context documents you changed, always naming them with a pathspec (git --literal-pathspecs add -- PATHS, then git --literal-pathspecs commit -m MESSAGE -- PATHS, where PATHS are those documents' paths and MESSAGE is your commit message), so that other staged changes stay staged and out of your commits; --literal-pathspecs keeps Git from reading a file name such as ":(glob)…" as pathspec magic. Quote each value yourself as one literal shell argument, for the shell you run in, so that `(`, spaces, `$` and quotes reach Git unchanged: in a POSIX shell inside single quotes, a single quote in the value written `'\''`; in PowerShell inside single quotes, a single quote doubled. Do not create a worktree or branch, merge, push or rebase. Edit no other file, and leave every other uncommitted change, staged or not, as it is: the user works in this checkout too and may commit there meanwhile.

Talking to the user (window): the user is beside this window: ask your questions here, and use STATUS: blocked only for what the root must resolve (a Git problem, a missing input). After writing the status file, stay in this window; the root closes it.

Talking to the user (subagent, background, or Auto yes): nobody answers you directly. Ask every question, the review loop's included, by writing STATUS: blocked with the question, options and your recommendation; continue when the answer arrives. End every turn by writing the status file, with its exact first line as your last message and nothing after it. When Auto is yes, also read <absolute auto.md> and follow it as a child: answer yourself a question its Deciding step 1 settles, ask only the rest this way, and list every answer you gave without the user under ## Decisions in the status.

Record each out-of-scope finding as: what — where (path:line) — why it is out of scope. In Review, report the final refine mode separately from the derived reviewer verdict; a clean except disputed closure may keep a derived CHANGES. Never rename that derived verdict CLEAN. Include disputed findings and both positions.

Status file: <absolute status path>
Read and follow the complete child-sessions status contract at <absolute child-sessions/references/status-file.md>, including the optional ## Artifacts section, which this task requires. Write every identity field and section for done, blocked or failed; BRANCH, CHECKOUT and HEAD name the docs repository (current branch, top level, full HEAD). Commits lists exactly your own commits in the docs repository, one git log --oneline line each, oldest first; leave out commits by anyone else. Checks: one line per marked document, the freshness check -> PASS or FAIL. Review: the final refine mode and the derived reviewer verdict, separately. Artifacts: every document you marked or changed, one absolute path per line. Use None where empty and state unrun work honestly. For blocked, Questions includes the question, options and recommendation. Write the complete report atomically (temporary file, then rename); its exact first line must be STATUS: done, STATUS: blocked or STATUS: failed. The root reads it and never edits it.
```

For a silent-exit reopen, retain the brief and append:

> Continue from the current state of the checkout: read git log and record the ordinary Git evidence and verify checkout/branch/HEAD first. Uncommitted changes on your owned paths are your earlier session's work: inspect them and continue from them.
