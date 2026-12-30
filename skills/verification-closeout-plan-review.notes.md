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

## Third source case (v1.2.0)

One independent round-1 issue-plan review in a private repository, for an evidence plan that said
four acceptance items were already satisfied at its base commit by a merged test-only repair and
that only an evidence record, re-verification, and closure steps remained.

- Local execution boundary: unavailable. Local test execution was reported as not applicable
  under the reviewer contract; the issue's acceptance criterion named hosted CI passing results,
  and the review verified immutable hosted artifacts.
- Repair provenance: the repair merge commit was an ancestor of the base and changed exactly three
  test-surface files (a test module, a new helper module, and the exception manifest). Before the
  merge, the two child-target functions lived in the large test module; the plan's recorded import
  time and memory measurement explained the missed readiness bound under the spawn start method.
  The merge removed both exception entries and left production files untouched.
- Base state: both restored cases existed at the cited lines with no skip or quarantine marker;
  the helper module kept the real lock and access-update operations; the exception manifest held
  eight groups and no target node ID; the module stayed in the nightly tier list; duration records
  existed for both nodes.
- Skip-hook semantics: the exception-collection hook marks listed nodes as skipped, so a listed
  case cannot report a pass. Every restored-node PASS therefore came from an unskipped testcase.
- Hosted per-case results: four scheduled runs (source heads all ancestors of the base; every
  artifact source record matched its run head) concluded failure overall; both restored nodes
  passed in all four artifacts with sub-second durations against multi-second pre-repair records.
  Each artifact also showed fourteen sibling failures in the same module (a different test family)
  and hundreds of failures in other environment-sensitive suites; no target node ever failed.
- Cited review records: the cited repair pull request body and review records showed an
  independent plan review GO, an implementation and text review GO, a rebase-resolution review GO
  at the cited head, and a terminal bounded review-exchange state with verdict GO at the recorded
  head after one required finding was resolved.
- Policy and attribution: the exception policy document recorded the environment-sensitive state
  and the closure sequence (repair, entry removal, restored-case runs). The plan also named a
  tracker issue for that state; the live tracker owned shard-duration partitioning instead. The
  substantive exclusion held; the review recorded one non-blocking FYI finding for the imprecise
  attribution and kept GO.
- Outcome: GO with one FYI finding, published and verified through the exchange helpers; next
  action finalize. Limits: no local test execution; the four cited runs predate the base, and the
  plan's re-verification step covers one scheduled run after the current default-branch state
  before closure.

## Fourth source case (v1.3.0)

One independent round-1 issue-plan review in a private repository, for an evidence-only closeout
plan on an issue whose requested value had already moved to the target account in a promotion
merge and whose superseding change request had merged. The plan proposed no code change.

- Base binding: the plan base equaled the current default-branch head at review time. The cited
  superseding merge commit and the cited promotion merge commit were both ancestors of the base.
- Cited claims: the profile file at the base declared the requested account values in both blocks
  named by the issue; the cited consumer lines read those values into the rendered allocation
  header; the sibling profile was unchanged, with its last change predating this work.
- Relocated test name: the issue acceptance criterion named a regression test that no longer
  exists at the base. `git log -S '<test-name>' -- <test-path>` located the removal in the same
  promotion commit that moved the profile. The replacement contract lives in an identity-pin test
  module; its base pins were read, and the identity test node ran 10 passed at the base.
- Selection failure: the plan's declared `-k` selection ran 11 passed and 1 failed. The failing
  node asserted a trusted-group allowlist required of every peer context, and another context file
  lacked the key at the base. That invariant is disjoint from the account values under review, and
  the named owner issue was open with matching scope. The failure was recorded as a residual risk,
  not a closeout blocker.
- Hosted context: the most recent scheduled nightly was red across all database shards at a commit
  that is an ancestor of the base; the current base push checks were green. Recorded as residual
  risk only.
- Exchange delivery: round-1 assessment with coverage complete, zero findings, and an empty scope
  list. A fresh snapshot and identical re-prepare produced the same precondition and operation
  digests; the create operation was published and the publication readback verified. The
  post-review inspection reported next action `finalize`; the issue was later closed by the
  authorized actor. The detached review worktree was removed and the shared checkout stayed
  untouched.

## Fifth source case (v1.4.0)

One independent round-1 issue-plan review in a private repository, for a verification-and-closeout
plan of an already-merged packaging-metadata normalization: a build-time cache manifest removal,
out-of-tree and absolute manifest-row drops, and a hash refresh that previously matched only bare
row names.

- Every cited line range was read at the base with `git show <base>:<path>` and matched the claim
  exactly. The fix merge commit was an ancestor of the base.
- Local re-execution in a detached worktree at the base: the script syntax check exited 0, and two
  time-boxed name-filtered selections from the covering test modules passed (selected plus
  deselected reconciled with the plan's complete-module totals). The worktree was removed after
  the runs.
- The covering end-to-end fixture created no dist-info target trees, so the changed normalization
  loops executed over empty match sets; the plan disclosed this as an owner decision to defer
  dedicated behavior tests, with a concrete follow-up shape and a named owner gate. The review
  accepted the deferral as a nonblocking suggestion because the issue scoped the work as review
  and merge only and a regression fails loudly at the promotion preflight compare.
- The most recent scheduled run was red with a large failing set across many modules; the plan
  named a few failing cases and claimed that none touched the changed script. Full failed-node
  extraction and a failing-module search for the script path and normalization terms confirmed the
  operative claim; the census difference was recorded as a nonblocking FYI. The database shards
  failed on container-daemon errors, an infrastructure failure mode.
- Environment note: a detached worktree created under a permissive session umask produced
  group-writable executable modes where Git records 0755, and a mode guard refused the scripts.
  A fresh worktree created under a pinned restrictive umask produced the reviewed modes and the
  checks passed; see [fresh-checkout-mode-restore](fresh-checkout-mode-restore.md).
- Outcome: round-1 GO with two nonblocking observations; publication readback verified.

## Sixth source case (v1.5.0)

One independent round-1 issue-plan review in a private repository, for a zero-diff
verification-and-closeout plan whose issue body had no acceptance-criteria heading. The snapshot
acceptance-criteria list was empty; the plan mapped the issue's own fix bullets as requirements
(three fix behaviors, one already-delivered merge path, and one out-of-scope helper follow-up).

- Base binding: the plan base equaled the current default-branch tip and passed the ancestor
  check. Every cited line was read at that commit: a configuration field existed, the worker
  evidence mapping carried the derived root, the port admission set held the base and two slot
  offsets, the URL-validation mirror held the same set, and the consumer assertion raised only
  when the derived root was absent or mismatched.
- Re-execution: the exact named behavior node ran at the base in a detached worktree and passed
  (1 passed in about 7 seconds); the worktree was removed after. The full containing module run at
  the base failed broadly on the reviewer host (101 failed, 54 passed, 87 errors); every sampled
  failure was the same host-environment permission probe in a credential key-cache snapshot check,
  and the named behavior node was not in the red set. Hosted base CI had 60 check runs (55
  success, 5 skipped, 0 failed), including the 32-shard test matrix, so the local cascade was
  recorded as an environment limit and a non-blocking note about the local module gate.
- Nightly artifact: the most recent scheduled nightly run executed at a commit nine behind the
  base and recorded 263 failed, 14037 passed in 4:42:57. Its JUnit artifact had 242 cases in the
  plan's own module with exactly four unrelated batch-retry permission failures; the named
  behavior node passed there. This matched the plan's module-boundary disclosure exactly.
- Provenance: the cited promotion merge was an ancestor of the base. `git log -L` bound the
  port-check line to the merge, but bound the surviving evidence-field line to an earlier commit
  already on the default branch before the merge; the merge commit removed a duplicate declaration
  and a duplicate mapping entry and kept the default-branch copy. The end state was true and the
  attribution was imprecise; the review recorded it as a non-blocking FYI finding.
- Stale comment: an earlier issue comment said one pull request would not merge and named a
  second pull request as the single landing copy. The forge records inverted both claims: the
  first pull request merged and the second closed unmerged as superseded by the default branch.
  The plan disclosed the inversion; the review confirmed both state records and recorded the
  stale comment as residual risk for the closeout comment to correct.
- Follow-up: the issue's "consider" follow-up existed as an open issue, not a pull request, and
  was out of scope.
- Exchange delivery: fresh canonical snapshot, prepare-review, fresh snapshot, identical
  re-prepare, publish create, verify publication readback. Verdict GO with two non-blocking FYI
  findings (provenance attribution; environment-sensitive local module gate); next action
  finalize; the review stopped after the verified readback.

Limits: the reviewer host could not run the containing module green; the local module gate result
is an environment limit. The plan claimed no red reproduction, so no mutation probe was run.
