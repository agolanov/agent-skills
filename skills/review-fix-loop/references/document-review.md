# Document review

Read this for a `files`-form review (step 1.2): task documents in a docs repository that other sessions share. It replaces step 4's moved-HEAD rule and step 5's squash command for this review; the rest of the skill applies.

## Ownership

The run owns its documents: the documents to review and the context documents. The rest of the docs repository belongs to other sessions and the user, who may change, commit and merge it at any time. Project rules files are read live, like related code, and are not owned.

## Reviewed commit

Each attempt reviews the [pinned documents](../../independent-review/references/review-wrapper.md#target), including for scoped fixes, while recording Git evidence in the shared docs checkout.

## Ownership check

Report a demonstrated producer write or a change of unknown origin as `checkout changed`, even if the owned-path comparison fails. Preserve an unexplained change for clarification without charging for it. First adjudicate proven reviewer writes under step 4 and [suite writes](../../independent-review/references/checkout-state.md#run-records-and-applicability) without reviewer spend for the suite. Only external changes reach the ownership decision below. If owned paths are unchanged, keep the pinned review without charging for the change. Record the evidence of origin and disposition, including complete producer records when used to rule out a write.

Before launch, after a suite or reviewer stops (once per shared dual phase), on continuation, before fixing and at finishing, run in the docs checkout and keep the command and exit in the round's record:

    git -C <docs checkout> --literal-pathspecs diff --quiet <R> -- <run documents>

At this same checkpoint also compare `R` with HEAD and with the index (the same command with `<R> HEAD` and with `--cached <R>`, respectively). Apply the outcomes below across all three comparisons: an error blocks, then any difference is a breach; continue only when all exit 0. Include every tracked link and final referent used to resolve an owned document at the reviewed commit.

`R` is the attempt's reviewed commit; at finishing, the loop's last commit when it follows the last review, else the last reviewed commit. Before using an unreviewed minor-only fix as that baseline, require its parent to match the last reviewed commit on those paths (the same diff between the two commits); combine any breach on `<last reviewed commit>..<fix parent>` with every breach from the fix to the current HEAD, index and working tree. Ask once, naming the commits and paths from both ranges and any uncommitted edits before accepting a restart.

- **0:** continue from the docs checkout's current HEAD (same top level and branch); nothing is spent. Fix commits go on that HEAD, own paths only.
- **1:** ownership breach. Stop and ask the user, naming the changed documents and their commits (`git --literal-pathspecs log --oneline <R>..HEAD -- <paths>`) or "uncommitted":
  - **Continue on the new content:** once no uncommitted change to them is left (the user commits or removes it), start again from step 2 with a complete files pass on the current HEAD, even if the old final pass ran; earlier answers no longer apply; the record, round count and round limit carry on. Record the approved commit IDs and owned paths with the decision and pass them to the refiner in the status report.
  - **Stop:** `blocked: ownership breach: <paths>`.

  Recommend continuing when the change looks intended, such as the user's own edit, stopping otherwise. Under `--auto` it is an ordinary blocked question.
- **Any other exit:** at any checkpoint, return `blocked: ownership comparison unavailable` and spend nothing for the comparison. At a phase boundary, ordinary capture failures and the `checkout changed` outcomes above keep their precedence. Record the checkpoint, original baseline, any answer paths and independently spent attempts (charged once). On explicit resume repeat the check against the same target. On exit 0 finish [Validate](../../independent-review/SKILL.md#validate) on any saved answers and apply the budget.

## Finishing

Step 5's conditions on final HEAD and the last reviewed commit read the run documents' content: they hold when the finishing check exits 0. Print no squash command; list the loop's own commits instead.
