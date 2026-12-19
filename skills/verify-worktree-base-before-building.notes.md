# verify-worktree-base-before-building — Evidence Notes

Privacy-safe supporting evidence for the main skill. Repository, branch,
model, issue, and pull-request identifiers are generalized per the privacy
rules.

## Source Context

The implementation ran in a fresh worktree created from a verified
default-branch commit. The primary checkout sat on an unrelated documentation
branch. The planning reads for a configuration guard, a configuration recipe,
and a test module came from the primary checkout's working tree before the
worktree existed.

## Evidence for the edit-anchor branch

- The first edit attempt in the worktree used the exact source text read from
  the primary checkout. The edit tool reported that the old text did not
  exist in the worktree file.
- A comparison between the worktree base commit and the primary checkout
  showed that the files were different revisions:
  - the configuration guard was at a much later line in the worktree base
    than in the primary checkout;
  - one recipe file had a different topology value and different per-cluster
    fields at the base;
  - the test module had different imports and different expected-error
    assertions at the base.
- After the target sites were re-read from the worktree, the edit plan and
  line references were valid for the worktree base.
- The worktree had no local virtual environment. The focused test baseline
  used the primary checkout interpreter with the worktree source prepended to
  `PYTHONPATH`, after an import check resolved the package inside the
  worktree. See `borrowed-python-env-runs-wrong-worktree.notes.md`.

## Validation Record

- Baseline focused tests at the worktree start commit: 17 passed after the
  import check and `PYTHONPATH` binding.
- The content diff between the primary checkout and the worktree base was
  inspected before any edit.
