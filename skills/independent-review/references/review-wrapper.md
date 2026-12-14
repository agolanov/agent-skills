# Review Wrapper

Every review attempt runs the reviewer system's native review tool: Codex `codex review -`, Claude `/code-review`. The tool finds the defects. The session that runs the review gives it a short wrapper, which says what is under review and where the task's data is, and a context file, which holds that data. After the attempt the session turns the native report into findings and derives the verdict. Nothing here tells the reviewer how to review, and no prompt of this skill replaces the native tool, not even when the tool is unavailable ([Validate](../SKILL.md#validate)).

Below, **the session** is whoever runs `independent-review` for the attempt: the loop owner, the dual review's controller, or the direct-use session.

## The wrapper

Exact text, with the range form of the target:

```text
Review the changes <base>..<head> (git diff <base>..<head>). Read supporting code at the corresponding commit.
Read the context file <absolute path> in full first. Use separate bounded reads for the target diff or files and for each required input or section not supplied in full in the context. If a preview, truncation or partial read leaves gaps, including in the context file, recover the missing lines in this attempt with bounded reads from the specified source, its pinned copy or the complete saved output. Complete every required read before reporting.
Report each finding with its original repository path:line and name the requirement it violates. When a finding repeats a prior finding, start its text with that finding's ID.
Do not change the checkout. Write the report in English.
```

With the files form the first line is instead:

```text
Review these files in full at <head>: <repository-relative paths>. Use the committed inputs identified in the context file.
```

`<absolute path>` is the attempt's `context.md` ([The context file](#the-context-file)). Every SHA is a full SHA.

### Target

The caller supplies one of two forms; direct use always has the range form.

- **Range**, for a task that is the changes of a commit range. A complete task (round 1, final pass, disposition round, direct use) is `<fixed base>..<reviewed commit>`; a scoped round is `<fix commit>^..<fix commit>`.
- **Files**, for a task that is named whole files whose history is no single task range: the documents `refining-task-docs` reviews, already committed between other tasks' commits when the loop starts. The complete passes (round 1, final pass, disposition round) name the files as they are at the reviewed commit, by repository-relative path; a scoped round is still the range of its fix commit.

For a range with differing live files, identify both endpoints in `context.md` and direct the reviewer to read supporting code at the corresponding commit. Require runtime evidence for those reads. Read named in-repository requirements for that range at the target commit unless the caller specifies another version. For document tasks, including scoped fixes, resolve each target and context path through its tracked links to a blob at the reviewed commit. Block on a missing, cyclic or out-of-tree input. Project rules governing the original paths and related project code always come from the live project checkout.

Name the original paths and commits in `context.md`. A tool that needs paths gets separate ordinary files with the committed bytes in the attempt directory. Map these files to the original paths and lines. Verify from the native records that it read the pinned inputs, including required context. A live file read counts only with evidence its bytes matched.

### Added lines

These lines follow the four lines above, in this order, each only when its row applies:

| When | Line |
| --- | --- |
| Round 1, final pass, direct use | `This pass also covers security: report vulnerabilities this change introduces.` |
| Disposition round | `This round re-examines decisions only: report again only the rejected prior findings you still hold, each with its ID and your evidence.` |
| Dual review, concurrent review calls only | `Another reviewer works in this checkout at the same time: run no complete test suite, and report a check that fails in a way a concurrent run could explain as such, not as a defect.` |
| The session has runnable reviewer-assigned checks under [Review wrapper](../SKILL.md#review-wrapper) | `Run these required checks yourself in this checkout and report each command with its exit code: <commands with cwd>` |

Nothing else goes into the wrapper: no `Auto:` line (a non-interactive reviewer asks nobody; a window's driver brief carries it), no rule on output-style skills, no tool-specific instructions. A wrapper line states what is under review, where to obtain the required text in full, or what the report must carry for the session's bookkeeping. Leave the review method to the native tool. English is asked for so that the ledger and the dual review's matching read one language.

### Carrying the wrapper

- **Codex:** the whole wrapper is `<attempt dir>/prompt.md`, sent on stdin to `codex review <settings> -` ([CLI guide](cli-reviewers.md#codex-reviewer)).
- **Claude:** stdin is one line, `<attempt dir>/prompt.md`:

  ```text
  /code-review <level> --max-findings all <target> <wrapper lines 2 to the end, joined by single spaces>
  ```

  `<target>` is `<base>..<head>` for a range, or the quoted paths to the mapped committed target files for files. The context file maps those paths to their original locations and supplies the committed context inputs. A bare commit SHA is never the target: the command reads it as "review this commit". `--max-findings all` is always explicit.
- **Window:** the driver brief carries the same arguments ([window guide](window-reviewers.md#prepare)).

**Claude level.** The `/code-review` level is the review's effort, so it equals the resolved reviewer effort: `medium`, `high` or `xhigh`. Effort `low` for a Claude reviewer is refused before launch as an unsupported pair, naming `medium`: at `low` the command reads the diff only. Level `max` is used only when the user set the reviewer effort to `max` explicitly, never by policy; `ultra` never. Under the effort opt-out (`cli-default`) the level is omitted and the command uses the level it remembers; the observed effort is recorded, and an observed `low` makes the attempt `invalid: /code-review ran at low`. The level, or `none (cli-default)`, is recorded in the attempt's `Assignment:` line.

### Empty target

Before the before-evidence of **Launch**, the session checks that the target holds something:

- range: `git -C <launch checkout> diff --quiet <base> <head>` exits 1 (exit 0 is an empty range; any other exit is unavailable evidence and launches nothing);
- files: `git -C <launch checkout> cat-file -e <head>:<path>` exits 0 for each path.

An empty target launches nothing and spends no attempt. Direct use asks for the target as **Direct use** says; `review-fix-loop` reports `blocked: empty review target`.

## The context file

`<attempt dir>/context.md`, outside every checked tree, written by the session before the launch. It holds data only, under these headings in this order:

```markdown
# Review context

## Under review
<one line on the task; the review kind: complete task | fix commit <sha> of round <n> | decisions only; task-owned paths and exclusions; for a document review, `Related code: <absolute project checkout>`>

## Requirements
<task text if supplied verbatim; for each required input, exact original path, source version and scope (whole file, exact headings or inclusive line ranges); in direct use, the stated only sources>
<include short required excerpts verbatim under their source entries when the combined context stays small; leave large inputs at their sources>

## Prior findings
<one line per ledger finding: ID; severity; path:line; scenario and violated requirement; evidence; decision with its basis; fix commit>
<or> None. This is the first review round.

## Candidates
<outside-round candidates carried to the final pass, with their evidence> | None.

## Check commands
<resolved complete-suite and targeted commands with cwd; for each, the last result and the commit it ran on; `no complete suite defined`; merge-candidate checks as `pending: merge candidate`> | None.

## Limits
<unavailable coverage, including checks whose inputs differ from the target> | None.
```

Select required inputs by [Review coverage](../SKILL.md#review-coverage). Use the [commit and path mapping](#target) for pinned inputs and the live paths for project rules governing the original files. Other references remain optional.

Label each contiguous excerpt with its inclusive source line range. Give it a separate fenced block with a fence longer than any run of the same character in the excerpt.

Before launch, compare each intended excerpt in the finished context file with its source range at the specified revision or in verified live content. Correct any mismatch before launching. Count the excerpt once without a separate reread only if it matches and the attempt’s bound runtime record shows full delivery.

Run and acceptance record paths are not passed: the reviewer gets the commands and their results as data, and may run targeted checks itself. In a dual review both reviewers get context files with the same content.

## Findings and derived verdict

Native reports carry no verdict, no IDs and no report sections of ours. After a valid attempt the session reads the answer and writes `<attempt dir>/findings.md`, one entry per finding in report order. It neither rewrites nor merges findings.

```markdown
# Findings
Answer: <absolute answer path>; engine: native: codex review | native: /code-review <level>
- F1; native P1; important; ratelimit/limiter.py:26; requirement Q3; repeats: none; class: in scope
  Text: <the finding verbatim>
```

- **Source ID:** `F<n>` by report order, per attempt. It is provenance, not a ledger identity: the dual review qualifies source IDs by reviewer (`codex F1`, `claude F1`) and gives ledger IDs `D<n>`; a single-system loop gives a new finding the ledger ID `R<round>-F<n>` (for example `R1-F2`) and a repeat keeps the ledger ID it repeats. Prior findings in the context file carry ledger IDs.
- **Severity**, native as given and normalized:

  | Native | Normalized |
  | --- | --- |
  | Codex `P0` | critical |
  | Codex `P1`, `P2` | important |
  | Codex `P3` | minor |
  | Claude `important` | important |
  | Claude `nit` | minor |
  | Claude `pre_existing` | no severity: an outside-task candidate |
  | anything else | recorded as given, `unrated` |

- **Location** as given, mapped to the original repository path and line using the committed input mapping.
- **Text** verbatim.
- **Requirement** the finding names, if any.
- **Repeats:** the prior ID the finding starts with, or the ledger finding it matches by the dual review's rule: the same failure scenario against the same requirement ([matching](dual.md#4-matching)).
- **Class:** in scope, outside-round candidate, or outside-task candidate. In a scoped round a finding is in scope when it concerns a prior finding's fix or a defect the fix commit introduced, wherever its line lies; anything else is an outside-round candidate. In a disposition round every finding that repeats no rejected prior finding is an outside-round candidate. A Claude `pre_existing` finding is an outside-task candidate in every review kind.

**Derived verdict** of an attempt: `CHANGES` when an in-scope finding is critical, important or `unrated`; otherwise `CLEAN`. It is written `Derived verdict: CLEAN|CHANGES` and always named as derived by the session from the native report, never as the reviewer's statement. It takes the place of a raw reviewer verdict wherever the loop, the dual review, the records and the status contract read or show one.

The loop adjudicates as before. Two things a reviewer used to state are now read by the session:

- **New evidence** of a repeated finding: the report gives a reproduction, a code reference or a requirement quote that the ledger entry does not hold.
- **A fix's check:** an accepted finding fixed in the reviewed range and not raised again is recorded `not re-raised`, never as verified by the reviewer.
