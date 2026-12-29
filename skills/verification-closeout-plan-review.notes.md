# Notes: verification-closeout-plan-review

## Source context

One independent round-1 issue-plan review in a private repository, for an issue whose fix was
already merged before the review. The plan claimed a verification-and-closeout disposition with an
empty diff, three requirements stated as satisfied at a base commit, a red-checked regression test,
and a hosted-evidence disclosure section.

## What the review verified independently

- The plan base matched the current default-branch head. Every cited path and line range was read
  at that commit in a detached worktree and matched the stated behavior, including the existing
  precedent inside the same function.
- The named regression test passed at the base. Removing only the two cited comparison filters
  produced the expected failure with a path-naming message. The tree was restored; `git diff HEAD`
  was empty and the file matched a byte-level backup.
- The module run at the base had one failure. That node was a disclosed pre-existing failure with
  the same signature as the hosted nightly artifact. It passed in isolation and failed only in
  module context, which shows order dependence.
- The newest scheduled nightly JUnit artifact was downloaded and recomputed. The target node
  passed, the disclosed unrelated node failed with the recorded signature, and the artifact source
  commit was an ancestor of the base. The broad nightly red was dominated by service-group
  permission failures and gateway allocation failures.
- The push-triggered workflow ran a profile whose module list excluded the tested module. The
  structural absence was verified; the exact profile test total stated by the plan was not
  recollected and was recorded as a limit.
- The merged change's merge commit was an ancestor of the base. The merge-time check failed on one
  unrelated test node, as the plan disclosed.

## Outcome

Verdict GO with zero findings. The disclosed pre-existing failure was recorded as an out-of-scope
follow-up and a residual risk under the closeout rule in the main entry. The review carrier was
prepared, re-prepared identically from a fresh snapshot, published once, and the publication
receipt verified.

## Limits

- The exact push-profile test total was not recollected; the absence claim was verified
  structurally.
- The unrelated failing node is order-dependent; a dedicated failure-analysis issue is the
  appropriate follow-up.

## Second source case (v1.1.0)

One independent round-1 issue-plan review in a private repository, for a zero-diff closeout plan
whose issue claimed that an owner-only file mode was never asserted on read or write. The plan
disproved the premise at its base commit and cited policy registration, sibling policy carry,
descriptor mode checks, post-read metadata comparison, and temporary-file creation and re-check
before atomic replace.

- Every cited range was read at the base commit with `git show <base>:<path>` (the working
  checkout sat on another branch). Statement order was confirmed for both ordering claims: the
  descriptor mode refusal occurs before the byte read, and the temporary-file mode re-check
  occurs before the atomic replace.
- The named refusal test node and its containing module were re-executed at the base in a fresh
  detached worktree: 33 passed. The runner used an owner-only `TMPDIR` on a local filesystem with
  extended-attribute support because the shared mount does not list extended attributes.
- Hosted evidence: the push CI run at the exact base head had zero failed jobs. The newest wider
  nightly run was red (33 of 40 jobs) at a commit that is an ancestor of the base; its failed-node
  set contained no module in the plan scope (four failures in one unrelated module). The plan did
  not cite it; the review confirmed it is not load-bearing and did not use it as evidence.
- The review worktree was removed; the planner's evidence worktree and the shared checkout stayed
  untouched.
- Exchange delivery: round-1 assessment with coverage complete, zero findings, and an empty scope
  list (the helper inherited the plan's declared targets). The prepared state reached `complete`
  with verdict GO and next action `finalize`. A fresh snapshot and identical re-prepare produced
  the same precondition and operation digests; the create operation was published and the
  publication readback verified. The review stopped at `finalize` without editing the issue body
  or labels.
- Limit: this case had no in-scope hosted failure, so the four-condition closeout rule was not
  exercised again.
