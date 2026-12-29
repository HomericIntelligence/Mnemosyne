# Notes: fresh-checkout-mode-restore

Supporting detail for the main skill. Not loaded during retrieval.

- Observed signature on a fresh worktree on a shared mount with `umask 002`: tracked files show 0o664/0o775 deltas, committed modes are 0o644/0o755, and mode-sensitive hooks/tests refuse the tree.
- Detection: `git ls-files -s` (committed modes) vs `stat -c '%a' -- <file>` (disk). A single mismatch on an unedited file is the signature; a whole-tree mismatch is the same signature at scale.
- Restore: two `git ls-files -s` awk sweeps (100755→755, 100644→644). Do not run `chmod -R` from a directory default; that over-chmods the whole tree and can flip a file the gate genuinely needs.
- After the restore, the mode-sensitive hooks and tests passed on the same tree with no content change. The failures were environmental, not a defect in the code.
