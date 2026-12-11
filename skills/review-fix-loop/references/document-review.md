# Document review

Read this for a `files`-form review (step 1.2): task documents in a docs repository that other sessions share. It replaces step 4's moved-HEAD rule and step 5's squash command for this review; the rest of the skill applies.

## Ownership

The run owns its documents: the documents to review and the context documents. The rest of the docs repository belongs to other sessions and the user, who may change, commit and merge it at any time. Project rules files are read live, like related code, and are not owned.

## Reviewed commit

Each attempt reviews the [pinned documents](../../independent-review/references/review-wrapper.md#target), including for scoped fixes, while recording Git evidence in the shared docs checkout.

## Ownership check

After a suite or reviewer stops, classify every difference from its saved boundary, including untracked paths. Record the evidence and disposition with the captures.

- A demonstrated suite or reviewer write returns `checkout changed` for [recovery](../../independent-review/references/checkout-state.md#phase-recovery-and-resume), even on an owned path.
- An edit attributed to another writer by a commit, merge or the writer’s confirmation goes through the comparisons below. If owned paths are unchanged, retain the otherwise valid review and its budget. Suite results still require matching inputs.
- Unknown authorship blocks without spending. Ask who made the edit. Under `--auto` too, only evidence or confirmation from the writer can settle that fact. The user can confirm their own edit and answer the ownership question together.

Resolve those phase differences before applying the outcomes below. At a later pre-fix or finishing checkpoint, changes since the resolved phase are compared directly.

When each attempt ends (once per shared dual phase), before any fix, and once at finishing, run in the docs checkout and keep the command and exit in the round's record:

    git -C <docs checkout> --literal-pathspecs diff --quiet <R> -- <run documents>

At this same checkpoint also compare `R` with HEAD and with the index (the same command with `<R> HEAD` and with `--cached <R>`, respectively). Apply the outcomes below across all three comparisons: an error blocks, then any difference is a breach; continue only when all exit 0. Include every tracked link and final referent used to resolve an owned document at the reviewed commit.

`R` is the attempt's reviewed commit; at finishing, the loop's last commit when it follows the last review, else the last reviewed commit. Before using an unreviewed minor-only fix as that baseline, require its parent to match the last reviewed commit on those paths (the same diff between the two commits); combine any breach on `<last reviewed commit>..<fix parent>` with every breach from the fix to the current HEAD, index and working tree. Ask once, naming the commits and paths from both ranges and any uncommitted edits before accepting a restart.

- **0:** continue from the docs checkout's current HEAD (same top level and branch); nothing is spent. Fix commits go on that HEAD, own paths only.
- **1:** ownership breach. At phase end this outcome requires a resolved external change; at pre-fix and finishing it also covers subsequent edits. Stop and ask the user, naming the changed documents and their commits (`git --literal-pathspecs log --oneline <R>..HEAD -- <paths>`) or "uncommitted":
  - **Continue on the new content:** once no uncommitted change to them is left (the user commits or removes it), start again from step 2 with a complete files pass on the current HEAD, even if the old final pass ran; earlier answers no longer apply; the record, round count and round limit carry on. Record the approved commit IDs and owned paths with the decision and pass them to the refiner in the status report.
  - **Stop:** `blocked: ownership breach: <paths>`.

  Recommend continuing when the change looks intended, such as the user's own edit, stopping otherwise. Under `--auto` it is an ordinary blocked question.
- **Any other exit:** unavailable evidence; block.

## Finishing

Step 5's conditions on final HEAD and the last reviewed commit read the run documents' content: they hold when the finishing check exits 0. Print no squash command; list the loop's own commits instead.
