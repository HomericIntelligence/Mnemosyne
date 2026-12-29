# Notes: fresh-checkout-mode-restore

Supporting detail for the main skill. Not loaded during retrieval.

- Observed signature on a fresh worktree on a shared mount with `umask 002`: tracked files show 0o664/0o775 deltas, committed modes are 0o644/0o755, and mode-sensitive hooks/tests refuse the tree.
- Detection: `git ls-files -s` (committed modes) vs `stat -c '%a' -- <file>` (disk). A single mismatch on an unedited file is the signature; a whole-tree mismatch is the same signature at scale.
- Restore: two `git ls-files -s` awk sweeps (100755→755, 100644→644). Do not run `chmod -R` from a directory default; that over-chmods the whole tree and can flip a file the gate genuinely needs.
- After the restore, the mode-sensitive hooks and tests passed on the same tree with no content change. The failures were environmental, not a defect in the code.
- Triage/verification branch (local verification): a detached worktree created under `umask 002` had a known executable at 0o775 while git recorded 100755. At the base revision the full module reported 11 failed and 69 passed; each failure had the same mode-refusal message. After the committed-mode restore on the same tree (0o755), the same 11 nodes passed in the same session. A worktree created at the fix pull-request head under `umask 002` passed the same 11 nodes and the full module (78 passed). So a restored or `umask 022` checkout gives a false green at the base revision during triage.
- Goal separation: restore is for unblocking your own local gate on an unedited tree. When the mode mismatch is the reported defect or the subject of a fix you verify, preserve the mis-moded checkout for both the base run and the fix-head run.
- Scratch hygiene: keep test scratch on a local filesystem in an owner-only 0700 directory. The reproduction checkout can stay on the shared mount. The umask pin for created scratch files and the permissive creation umask for the reproduction worktree are two separate settings.
- Fix pull-request CI: an open fix pull request can be red for its own reasons (a regression in its own test fixture). Read one failing job log before recording it as a dependency delay; a red CI does not invalidate the base-fail and fix-head-pass evidence.
- Plan context: when another issue's approved plan and open fix pull request own the defect class, the plan-issue delivers an evidence/closeout disposition (no new code) and names the reframe trigger if the pull request closes unmerged or a node still fails after the merge.
