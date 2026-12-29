# Notes — mid-drive-peer-completion-audit

Evidence for `mid-drive-peer-completion-audit.md`. Generalized per the privacy
rules; repository identity, issue numbers, and internal identifiers are
withheld.

## Measured pass (2026-10-25)

Environment: a large shared monorepo under a many-lane release wave; a
coordinator directive issued a serial three-issue implementation queue with
pipeline state taken from a snapshot about one hour old. Queue rule per
issue: verify state, adopt any existing PR instead of re-implementing, run
the review exchange to a terminal verdict, swap the issue state label to the
terminal rank, arm merge, and drive checks green.

### Item 1 — peer finished the round under one actor

The driver's round-1 reviewer returned NO-GO with two inline findings. During
the driver's idle gap, a different lane performed the author-response, the
round-2 review, the terminal GO, and the merge — all under one GitHub actor,
and it skipped the issue-label swap. The driver audited the merged result
against its own head (same diff, one repair commit added), verified forge
coherence (review carrier bound to the exact GO head, merge commit on the
default branch), executed the missing issue-label swap, and recorded the
reviewer-independence gap in its report. Zero work redone.

### Item 2 — driver verdicts withheld on an immutable artifact

The driver's own round-1 reviewer completed a NO-GO assessment with two minor
findings but could not publish: a peer session had run its complete exchange
(NO-GO, then GO, then merge) on the same PR minutes earlier. The two heads
differed by one renumber-only commit; content equality was verified file by
file. The peer had again skipped the issue-label swap; the driver completed it
post-merge. Pre-merge checks at the reviewed head were green; post-merge
failures on the default branch were classified unrelated by comparing the
identical failure pattern on the adjacent commits before and after the merge.

### Item 3 — partial scope by plan decision table; two reviewers raced

Queue-start discovery found a prior session's PR, adopted after verifying it
matched the approved plan (attribution fix plus a surfaced exit-code contract,
with new tests). The environment blocked the plan's diagnostic probe (no
container runtime option, no read access to the weights directory), so the
plan's decision table selected the row that ships failure-attribution only
and keeps the crash fix open. The PR used a `Refs` body keyword per the plan.
Two background review processes then raced the PR — one attributable to a
prior lane, one to the current drive. A third session delivered terminal GO
and merged while both reviewers still ran. Both orphan reviewers were left
alive: they read from their own snapshot directories, and the exact-head
publication guard withholds delivery on a merged artifact. The driver posted
the lane-record comment on the still-open issue (decision-table row, shipped
scope, remaining scope), retained the plan-state label, escalated the
disposition, and removed the adopted worktree plus branch after binding the
merge commit and confirming no reviewer read from it.

### Cleanup evidence pattern

- Squash merge ⇒ lane-branch commits are not ancestors of the default branch;
  `git branch -d` refuses correctly, and deletion is justified only by the
  bound merge commit and the PR `MERGED` state.
- Pre-merge checks at the reviewed head were green on all three items; the
  default branch carried pre-existing cross-lane failures, classified with
  adjacent-commit comparisons rather than assumed.

### Delivered-evidence reproduction method (v1.1.0 added case)

A separate review session audited a delivered terminal carrier on a merged
artifact. Its anchor manifest published SHA-256 digests for two diff lenses.
A `git diff` over the same ranges with default flags produced different
digests from the published values; the identical ranges under the publisher's
documented serialization flags (a full-index diff format) matched both
digests exactly.

- Decision rule: before you report a digest or manifest mismatch as tamper
  evidence, find the flags the publisher documents for the record type and
  rerun with those flags. A difference under different flags is a flags
  mismatch, not a content mismatch.
- This changes a decision: without the clause, an honest audit can misreport
  a healthy delivered record as corrupted and can drive a wrong void/repair
  or an escalation of a false finding.

## Zero-delta takeover of a delivered rebase task (v1.2.0 case, 2026-10-31)

### Live read at pickup

- The forge reported the PR mergeable and clean, not conflicting.
- `git merge-base <default> <head>` equaled the default-branch head; the
  branch held only the two reviewed commits. The directive premise was
  already false at pickup.
- PR timeline: approval label at about 03:53 UTC; two head force-pushes at
  about 09:11 and 09:22; a handover comment at about 09:39, about 17 minutes
  before pickup. The shared forge actor made all posts, so worker identity
  comes from the name prefix in the comment, not from the actor field.

### Handover audit

The peer's handover comment named the old head (the approval head), the new
head, one resolved conflict (a modify/delete on a documentation page the
default branch had deleted; the PR-side section was not relocated — a
documented, deliberate content drop), two branch-caused check repairs (a new
test module missing from the tier partition, and a typed fake for a static
type gate), local validation results, and the final check status.
Independent verification agreed at every point: all checks green at the new
head, the approval label retained, mergeable and clean state, auto-merge not
armed, and the added commit signed and signed-off.

### Disposition

The delta was empty: every contract step, including the report, was already
delivered. The pickup did not re-run the rebase, did not push, and did not
post a duplicate comment. It reported the takeover (old head, new head,
evidence, label coverage) and stopped. A second rebase would have produced a
third head, invalidated the peer's green checks, and duplicated the report.
The approval label binds to the exact old head; the record states that it
does not cover the new head even while the label stays on the PR.

## Merged-artifact review stop (v1.3.0 case, 2026-11-01)

Environment: a repository with a bounded review-exchange protocol (round
carriers bound to an exact head, an exclusive implementation-state label).
A reviewer directive assigned a round-1 review of one pull request, with the
requirements binding supplied as a separate issue URL.

### Observed sequence

- Target resolution returned an open artifact with a captured base and exact
  head, so the reviewer prepared source inspection from those OIDs.
- Strict evidence collection then rejected the artifact as not open. A fresh
  forge read showed a merged state, a merge timestamp, and a merge commit
  about six minutes after target resolution.
- The publication helper for the implementation-state label also refused the
  change, with a message that the head, target, or state changed.
- The artifact already carried a delivered terminal review carrier bound to
  the exact reviewed head, so a new carrier for that head would have repeated
  a reviewer round.

### Disposition

No carrier, no label, and no verdict were published. The exact head tree was
still readable from immutable objects, so the reviewer completed a read-only
audit of the changed files and the requirement, and reported the results with
an explicit no-score note. Scoring was withheld because the strict
requirements binding could not be produced for a closed artifact.

### Decision value added over v1.2.0

- The trigger is new: the review role, not the driver bookkeeping role.
- The layer that detects the change is new: strict collection, after target
  resolution.
- The stop point is new: no carrier and no score, instead of a finished
  takeover report.

Environment: the same shared monorepo under many-lane operation. A directive
assigned one open-PR task: rebase the branch onto the default branch and
resolve each conflict. The directive asserted that the PR was conflicting
against the default branch and could not merge.

## Provenance (v1.2.0)

- Delivery base: `188d710bc0b0bc1ba873402133fea0d79c61a300` (main). The parked
  checkout was on a merged feature branch, so the delivery worktree bound
  directly to the fetched default head.
- Duplicate checks at write time: the four then-open PRs in the delivery
  repository changed no byte of this entry. A bound-corpus sweep (mid-drive,
  peer, stale, premise, lane, claim) found no same-intent entry: the
  stale-premise family splits into `stale-plan-already-resolved` (defect
  premise on captured artifacts) and this entry (peer-completion takeover),
  and no current entry carries the zero-delta branch or the rebase-shape
  probes (merge-base equality, force-push timeline).

## Provenance

- Delivery base: `8cdb8d577bc7e984bfcd295b855a91e77cc5a65d` (main, refresh
  verified at write time).
- Duplicate checks at write time (bound corpus, 857 retrievable mains):
  - `shared-repo-interruption-yield-to-peer-pr` — resume-after-interruption
    yield for prepared-but-undelivered work. Distinct: this skill covers an
    active drive whose own artifacts move under it.
  - `hephaestus-interrupted-implementation-lane-recovery` — salvage before
    first publication. Distinct trigger.
  - `parallel-agent-swarm-dispatch-patterns` — dispatch-time `Refs`/ `Closes`
    keyword rule. This skill supplies the post-merge issue-side bookkeeping
    that the keyword rule does not cover.
  - `github-pr-review-record-void-repair` — post-publication carrier repair;
    different boundary (already-published records).
  - Keyword sweeps performed for: lane adoption/salvage/handoff, refs-vs-
    closes/partial scope/decision table, review race/duplicate reviewer,
    multi-lane coordination. No additional intent match found.
- Open PRs at write time: 15 enumerated in the delivery repository. Two are
  adjacent and pending: one adds a queue-start leftover-branch classification
  (zero-ahead merge-state check — pre-drive, not mid-drive), one amends the
  resume-yield entry for a different case. None conflicts with this entry.

## Peer-reported closed-unmerged artifact (2026-12-01)

Environment: an isolated delivery repository under parallel agent sessions. A
peer session sent a cross-session report: one PR was "blocked" because it
lacked an owner-applied state label, so its gate check failed and every other
check stayed skipped behind it. The peer asked the receiving session to apply
the label.

### What the live forge showed

- `state`: CLOSED. `mergeable`: CONFLICTING. `mergedAt`: null.
- `closedAt`: four days before the report, with a close comment naming an
  unrelated replacement PR.
- The replacement PR: MERGED at a merge commit, having implemented the
  accepted plan revision for the tracked issue.
- The tracked issue: CLOSED at the same minute as the replacement merge.
- The default branch still carried the delivered test file.

So the peer's premise was true when written and false when received. The
artifact was superseded, not blocked.

### How the premise was missed at first

The first read of the peer's PR number used `mergeable` and the check list.
Those fields were consistent with an open but failing gate, so the receiving
session surfaced the unblock command to its owner. The read did not include
`state`, `closedAt`, or `mergedAt`. `mergeable: MERGEABLE` and a failing label
gate both look the same on a closed artifact until the closure fields are read.

The owner then applied the label to the closed PR. The result:

- the label-absence gate check passed in 3 seconds;
- a separate provenance workflow ran under `pull_request_target` and failed in
  14 seconds;
- no other workflow ran, and nothing merged.

The label had no unblocking effect. The provenance failure was noise on a
closed artifact, not a regression in the change.

### Decision value added over v1.3.0

- New trigger: a peer session reports a PR number and a blocking state.
- New branch: closed-unmerged means superseded, with a verification chain
  (close comment, replacement merge, issue closure, delivered artifact on the
  default branch) that ends in a report, not a mutation.
- New diagnostic: a gated label applied to a closed artifact cannot unblock
  it, and a check that fails there is noise.
- New parameter: read `state` and `closedAt` together with `mergeable`;
  `MERGEABLE` does not prove `OPEN`.

## Provenance (v1.4.0)

- Delivery base: `5f1be69b3ae4b12805d33aa364b909a29b483137` (default branch,
  refresh verified at write time).
- Duplicate checks at write time (bounded selector, 6 open PRs enumerated in
  the delivery repository): no open PR changes this entry. One open PR amends
  the label-gate construction entry for an open PR that waits for its label;
  that case is distinct, because an open artifact can be unblocked by a label
  and a closed artifact cannot.
- Same-family entries inspected and rejected as the write target:
  - `stale-plan-already-resolved` — same stale-premise family, but its scope is
    defect and plan artifacts, and it already exceeds the size guideline.
  - `peer-relayed-authorization-is-not-user-authorization` — same refusal
    result, different invariant: authority, not state currency.
  - `peer-rewrote-pr-head-orphaned-push` — a peer moves an open branch head;
    this case is a peer that does not know the branch is gone.

## Concurrent peer wave on PR-bound loop lanes (2026-12)

Environment: a large shared repository under active multi-agent operation. An
explicit-scope automation loop drove a bounded set of issues while a concurrent
peer agent wave pushed to the same pull-request branches, merged pull requests,
and closed issues.

Observed loop signatures (identifiers generalized):

- After `implementation:<item>: existing PR #<n> (branch '<branch>'); preparing
  adopted worktree` and `requesting worktree job`, the loop logged `worktree
  job failed: worktree creation failed: writer_transition` three times and
  finished `FAIL:git_error` on three PR-bound items. The peer wave had pushed a
  commit to each PR branch during the run. The branch was already advanced on
  the remote, and the preserved worktree stayed for debugging.
- Several other items finished after implementation with `push landed after
  ownership failure; treated as published (head=<sha>)` and exited. The loop
  skipped the PR review stage. A pull request existed at the pushed head. One
  such pull request later received an independent read-only review with NO-GO
  findings (an unmet owner-decision gate plus an accuracy finding). Publication
  did not imply review completion.
- The coordinator held an earlier open-issue snapshot while the peer wave closed
  two obsolete epics and merged many pull requests. A live re-read reduced the
  open scope from seven issues to four.

### Decision value added over v1.4.0

- New trigger: a concurrent peer wave moves a PR branch or closes issues while
  an explicit-scope automation loop runs.
- New failure signatures: `worktree creation failed: writer_transition` or
  `writer_receipt` on worktree adoption, and `push landed after ownership
  failure; treated as published` followed by loop exit without PR review.
- New decision branch: a loop terminal state is a claim about the loop, not the
  PR contract. Bind the live PR head and review state; audit peer delivery or
  finish the missing review. Do not relaunch blindly or assume review/merge
  completion. Do not reopen peer-closed issues without an owner decision.

## Provenance (v1.5.0)

- Delivery base: `098cd64acff5b408a2157d57d099731725c6b639` (default branch,
  write-mode refresh verified at creation time).
- Duplicate checks at write time: bounded selector returned 1,288 entries;
  `mid-drive-peer-completion-audit` is the only entry for active parallel-lane
  reconciliation. Adjacent entries examined and rejected as the write target:
  `shared-repo-interruption-yield-to-peer-pr` (resume after interruption),
  `hephaestus-interrupted-implementation-lane-recovery` (pre-publication
  salvage), `hephaestus-automation-loop-branch-sync-drive-green` (PR-bound
  drive-green and branch sync; near the 30,000-byte guideline at 29,960 bytes),
  `cross-lane-issue-closure-ownership` (closing keyword ownership), and
  `blocked-label-backlog-triage-interview` (blocked-label owner triage).
- Open PRs inspected at write time: 38 open pull requests enumerated. None
  changes `mid-drive-peer-completion-audit` or has the same intent. Adjacent
  open candidates examined and not selected: #4407 head `166074d7d2`
  (`skills/pr-drive-stop-on-operator-hold.md`, operator hold stop), #4424 head
  `a0b8d0d480` (`skills/pr-drive-post-merge-closeout-steps.md`, issue-link
  decision), #4425 head `37866d9f92`
  (`skills/github-release-board-realignment.md`, release board), and #4410 head
  `de43e9a495` (`skills/review-exchange-head-refresh-carrier-repair.md`,
  review exchange).
- Commands run: bounded selector and open-PR list at the delivery base;
  validation results are recorded in the pull request and commit.

## Peer commit absorbs the worktree's dirty baseline (2026-11-01)

Environment: a shared repository under parallel agent operation. An assigned
review-round worktree started on the task branch with uncommitted edits in the
target file. The edits matched the open review findings and looked like work
from an interrupted prior attempt.

Observed sequence (identifiers generalized):

- The session recorded the start head, read the forge state, built a harness
  from the target file's own command blocks, and validated the uncommitted
  edits against the findings. It added one small prose correction and ran the
  covering tests.
- Mid-session, a peer lane committed the pre-existing edits on the same
  worktree and branch, pushed the commit, resolved all review threads, and
  posted the round report. The peer snapshot did not include the session's
  late prose correction.
- The session later ran `git checkout -- <path>` to rebuild a baseline for
  per-finding commits. Because HEAD now held the peer commit (the old dirty
  state), the restore kept the peer commit and silently discarded only the
  session's own edit. A failed re-application, `git reflog --date=iso` (a
  `commit:` entry inside the session window), a clean `git status`, and a
  forge head ahead of the recorded start head exposed the move.
- The session diffed the pushed file against its saved validated copy to
  isolate the delta (one prose paragraph), re-ran the harness on the pushed
  content, and finished only safe unclaimed bookkeeping: removed a literal
  closing-keyword token from the PR body. It did not reopen resolved threads
  or push another commit for the residual, and named the residual for the
  fresh review.

### Decision value added over v1.5.0

- New trigger: an assigned worktree starts dirty with a prior attempt's
  uncommitted edits, and a peer lane commits and pushes that state mid-session,
  moving HEAD inside the session window.
- New failure mode: after the peer commit, `git checkout --` or `git restore`
  keeps the peer's baseline and silently deletes only the session's own delta.
  Recovery: save your own delta outside the worktree before any restore, and
  diff HEAD against the saved validated artifact.
- New decision branch: when the peer already resolved the threads and posted
  the round report, a residual tied to a resolved finding does not justify a
  new commit or a reopened thread. Finish only safe unclaimed bookkeeping and
  record the residual for the fresh review.

## Provenance (v1.6.0)

- Delivery base: `c0ad8155c4ae0cb84e2d1ec6de05f1f9c50f19d6` (upstream default
  branch; `ls-remote` and the forge commit endpoint agreed at write time). The
  local knowledge checkout's `main` carried a local-only commit, so the
  checkout helper reported a freshness limit; the worktree was prepared from
  the live default-branch commit.
- Duplicate checks at write time: bounded selector returned 1,357 entries at
  the delivery base; `mid-drive-peer-completion-audit` is the only entry for
  active parallel-lane reconciliation. Adjacent entries examined and rejected
  as the write target: `shared-repo-interruption-yield-to-peer-pr` (resume
  after interruption; sibling), `peer-rewrote-pr-head-orphaned-push` (a peer
  force-rewrites your commit), `shared-checkout-foreign-working-tree-changes`
  (preserve foreign uncommitted changes before git operations),
  `worktree-stale-snapshot-restore` (stale snapshot classification),
  `dirty-worktree-batch-pr-shipping` (shipping dirty trees), and
  `scoped-dirty-checkout-cleanup` (cleanup authorization).
- Open PRs inspected at write time: 123 open pull requests enumerated. None
  changes `mid-drive-peer-completion-audit` or the three sibling entries. The
  single adjacent open candidate examined and not selected: #4565 head
  `skill/resumed-validation-moved-head-rebind`
  (`skills/resumed-validation-moved-head-rebind.md`, resumed validation and
  integration after an interruption with head advance).
- Commands run: bounded selector and open-PR list at the delivery base;
  validation results are recorded in the pull request and commit.
