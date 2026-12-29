# Notes: issue-plan-review-residual-after-shipped-defect

Supporting evidence for the main entry. One independent issue-plan review in a bounded review
exchange. Repository names, issue identifiers, and internal paths are generalized.

## Session measurements

- Base commit bound by the plan: verified equal to the default-branch tip and an ancestor of it.
- The issue reported a declared path that no code created, one strict path resolution, and an
  absent-field error message with no field name. The plan stated that creation and the error wrap
  had landed before the issue was filed.
- Forge date check: both repair merges were dated earlier than the issue creation timestamp, and
  both merge commits were ancestors of the base.
- Template check at the base: three rendered job-script templates export the path from the context
  field and create the directory with a symlink guard, `mkdir -p -m 0700`, and owner-and-mode
  checks. The gateway template performs the same creation inline.
- Error branch check at the base: the absent-path branch wrapped the OS error in a bounded
  `ValueError` that named the check, the observed path, and the error type, with the OS error as
  the cause. It did not name the context field. That was a real acceptance-criterion gap.
- Reference count: 12 source attribute references and 3 template exports; no source-level creation.
  The creation exists only in the rendered scripts under the exported environment variable name.
- Re-run evidence at the base in a detached worktree with its own synced environment and the
  plan's clean environment: the cited parametrized evidence node ran 6 cases and passed all 6
  (about 84 seconds). The disclosed pre-existing failure pair failed at the base with the same
  runtime-identity error signature, and 3 other cases in that module passed.
- Hosted run: the cited nightly was the most recent run of its workflow; its head commit was an
  ancestor of the base. The aggregate report artifact had 268 failed/error test cases; none of the
  temporary-root evidence tests was among them. The pre-existing failure pair and a known sentinel
  failed there with the same signature.
- Two prose slips were found and filed as one non-blocking nit: the plan said four other module
  failures where the aggregate had three other plus the sentinel, and attached one line number to
  the adjacent test rather than the named test. The load-bearing claim (no evidence test failed)
  was correct.
- Verdict: GO in round 1 with no active required finding. The exchange verified the published
  review comment, and the next action became finalize.

## Verification boundary

- Local validation: the evidence nodes ran in the detached worktree; no full profile ran.
- Finalization was outside the reviewer scope and did not run in this session.
