# Document review

Read this for a `files`-form review (step 1.2): task documents in a docs repository that other sessions share. It replaces step 4's moved-HEAD rule and step 5's squash command for this review; the rest of the skill applies.

## Ownership

The run owns its documents: the documents to review and the context documents. The rest of the docs repository belongs to other sessions and the user, who may change, commit and merge it at any time. Project rules files are read live, like related code, and are not owned.

## Reviewed commit

Each attempt reviews the [pinned documents](../../independent-review/references/review-wrapper.md#target), including for scoped fixes, while recording Git evidence in the shared docs checkout.

## Ownership check

After a suite or reviewer stops, keep each difference (untracked paths included), the evidence of its origin and its disposition with the saved boundary in the round record. At a shared dual boundary classify once for all participants.

- If a producer wrote, return `checkout changed` for [write recovery](../../independent-review/references/checkout-state.md#phase-recovery-and-resume). Keep the checkpoint blocked as `checkout changed` while that write remains unresolved. The ownership decision cannot accept residual producer changes as external content, even after a commit. Tell the user which paths need their pre-phase contents and index restored for same-HEAD recovery. Attribute HEAD movement separately: an unrelated external merge with unchanged owned paths preserves the pinned target. Compare any producer-written paths and index entries to their pre-phase state and account for all remaining differences before accepting restoration. If the producer moved HEAD, apply new-HEAD reconciliation only on the user’s confirmed target and baseline, recording how they disposed of the producer commit. Require any producer change to owned content to be removed before resuming this loop; retaining it deliberately requires a separate user-requested review of that content, not an external-edit restart. Keep the block if residue is unexplained or recovery lacks authority. Preserve earlier local edits; when safe recovery cannot be established, leave the block in place.
- Classify a change as external when another writer’s action or confirmation accounts for it, or a verified read-only restriction or complete record of producer actions and their effects excludes a write to that path. The absence of an edit-tool call does not rule out a writing shell command or test. A commit’s author field alone cannot distinguish sessions. For external changes apply the comparisons below; unchanged owned paths preserve the otherwise valid review and its budget. Check suite input applicability separately.
- If the origin is unresolved, return `checkout changed` with spend pending until attribution; nothing is charged meanwhile. The loop owner alone asks for missing facts, reusing the phase’s record. Under `--auto` too, only evidence or the writer’s confirmation settles origin. The user can confirm an owned edit and answer the ownership question together. Otherwise stay blocked.

Once the round has a pinned commit, before each launch, at each attempt end (once per shared dual phase), before fixing, at continuation and at finishing, compare owned paths in the live docs checkout. Resolve any pending phase first. Between phases use the pinned commit and current state directly; there is no producer to attribute a new edit to. Record the commands and exits in the round record:

    git -C <docs checkout> --literal-pathspecs diff --quiet <R> -- <run documents>

At this same checkpoint also compare `R` with HEAD and with the index (the same command with `<R> HEAD` and with `--cached <R>`, respectively). Apply the outcomes below across all three comparisons: an error blocks, then any difference is a breach; continue only when all exit 0. Include every tracked link and final referent used to resolve an owned document at the reviewed commit.

`R` is the attempt's reviewed commit; at finishing, the loop's last commit when it follows the last review, else the last reviewed commit. Before using an unreviewed minor-only fix as that baseline, require its parent to match the last reviewed commit on those paths (the same diff between the two commits); combine any breach on `<last reviewed commit>..<fix parent>` with every breach from the fix to the current HEAD, index and working tree. Ask once, naming the commits and paths from both ranges and any uncommitted edits before accepting a restart.

- **0:** continue from the docs checkout's current HEAD (same top level and branch); nothing is spent. Fix commits go on that HEAD, own paths only.
- **1:** ownership breach. It covers pre-existing or between-phase edits and resolved external changes. Pending attribution or write recovery must be settled first. Stop and ask the user, naming the changed documents and their commits (`git --literal-pathspecs log --oneline <R>..HEAD -- <paths>`) or "uncommitted":
  - **Continue on the new content:** once no uncommitted change to them is left (the user commits or removes it), start again from step 2 with a complete files pass on the current HEAD, even if the old final pass ran; earlier answers no longer apply; the record, round count and round limit carry on. Record the approved commit IDs and owned paths with the decision and pass them to the refiner in the status report.
  - **Stop:** `blocked: ownership breach: <paths>`.

  Recommend continuing when the change looks intended, such as the user's own edit, stopping otherwise. Under `--auto` it is an ordinary blocked question.
- **Any other exit:** unavailable evidence; block.

## Finishing

Step 5's conditions on final HEAD and the last reviewed commit read the run documents' content: they hold when the finishing check exits 0. Print no squash command; list the loop's own commits instead.
