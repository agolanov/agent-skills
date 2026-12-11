# Document review

Read this for a `files`-form review (step 1.2): task documents in a docs repository that other sessions share. It replaces step 4's moved-HEAD rule and step 5's squash command for this review; the rest of the skill applies.

## Ownership

The run owns its documents: the documents to review and the context documents. The rest of the docs repository belongs to other sessions and the user, who may change, commit and merge it at any time. Project rules files are read live, like related code, and are not owned.

## Reviewed commit

Each attempt reviews the [pinned documents](../../independent-review/references/review-wrapper.md#target), including for scoped fixes, while recording Git evidence in the shared docs checkout.

## Ownership check

After a suite or reviewer stops, keep each difference (untracked paths included), the evidence of its origin and its disposition with the saved boundary in the round record. At a shared dual boundary classify once for all participants.

- A demonstrated producer write returns `checkout changed` for [write recovery](../../independent-review/references/checkout-state.md#phase-recovery-and-resume). Compare every affected path and its staged state with the pre-phase boundary. Preserve earlier staged and unstaged work and accounted-for external edits. Only the user performs or explicitly authorizes restoration or a revert.
  - **Same target:** every producer change, owned or not, must be undone. The remaining differences must all be external.
  - **New target:** record the new target and reconciled baseline explicitly authorized by the user or a caller acting within its existing authority, the disposition authorized under [new-HEAD reconciliation](../../independent-review/references/checkout-state.md#phase-recovery-and-resume) for each producer write on any path (including a commit), and the target of any restarted pass. Require no unexplained residue. Compare owned content and index against the original pre-phase HEAD and its saved staged and unstaged changes, including committed differences between the old and new HEAD: only independently established external changes may remain. Accepting a new HEAD cannot turn a producer’s owned edit into an external one.
  - Once the relevant conditions hold, settle write recovery and route remaining external owned edits to the ownership decision. A separate external merge does not by itself change the pinned target. If edits cannot be safely separated or recovery remains unavailable, preserve the block and evidence. Tell the user which paths remain unresolved and which pre-phase content and index state same-target recovery needs.
- Classify external changes by the shared [attribution criteria](../../independent-review/references/checkout-state.md#attribution). A commit’s author field alone cannot distinguish sessions. For external changes apply the comparisons below; unchanged owned paths preserve the otherwise valid review and its budget. Check suite input applicability separately.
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
