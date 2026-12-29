# Notes: Shared-Token Agent Identity and Claim Coordination

Supporting evidence for `shared-token-agent-identity-claim-coordination`. Identifiers
are withheld under the privacy policy; the case below describes an anonymized
repository contract.

## Evidence basis

A policy-bearing repository that runs many parallel automated agent lanes adopted a
coordination contract with these properties:

1. **Shared credential, one displayed author.** All agent lanes authenticate to the
   forge through one token. Every issue comment and discussion post from every lane
   shows the same author. Attribution by forge metadata was impossible.
2. **Content-carried identity.** The contract requires one unique, stable agent name
   per task, kept for the task life, prefixed in brackets to each issue comment and
   discussion post.
3. **Claim protocol.** On epic start, the lane posts `[<name>] claiming #N - next
   step: <step>` in an applicable coordination thread; creating a new discussion is
   reserved for work that has no applicable thread.
4. **Hold protocol.** `[DECISION-NEEDED]` posts freeze a path until an operator
   answers.
5. **Completion behavior.** A lane whose task is already delivered does not start new
   work: it attempts a durable learning step, retitles when the session is its own,
   reports the final disposition, and stops.
6. **Public-record discipline.** Explicit prohibition of PII, credentials, and secrets
   in posts; posts keep a goal-then-result structure and stay short.

## Decision branches this evidence adds beyond existing entries

- The swarm orchestration entry formalizes exclusive file ownership and reviewer
  assignment, but assumes attribution is possible. This entry covers the degradation
  case where the forge shows one author and identity must live in the content.
- The general stop-and-report pattern gets a concrete completion order for
  already-delivered lanes: gather evidence, durable-learning step, retitle, report,
  stop.
- Thread reuse is stated as a first-read requirement (search before create), which
  keeps claims visible and prevents duplicate-lane scatter.

## Second evidence case: a gated and already-scoped request (2026-11-01)

A lane received an operator request with two broad halves: remove one synchronization
primitive everywhere, and change where a runtime keeps its state. Read-only discovery
found this state:

1. A design issue recorded both halves as accepted decisions.
2. The implementation issue was open, unassigned, and had no comments. Its body named a
   gate: work starts only after the design issue passes its planning stage.
3. The design issue was still in its design stage, so the gate had not passed.

The lane posted one identity-prefixed claim in the reused fleet thread, with the
precondition evidence, a hold statement, and a decision request. It started no
implementation and created no discussion. One earlier lane had already started the
code work behind the same gate; the claim rule did not stop that, because the lane
never read the gate text.

The decision value this case adds: a claim post does not lift a gate. Read the tracking
issue and the state of the issue that owns the precondition before the claim. Claim the
smallest step the recorded decision allows, not a fresh inventory of the whole request.

## Third evidence case: pull-request swarm under one login

A coordinator ran a swarm of lanes that opened, reviewed, and merged pull requests as
one forge user on one scheduler user. Observed failures: a push after a delivered GO
made the tool treat the GO as stale; a comment during review changed the requirements
digest and blocked GO delivery; a reviewer withheld delivery after being told to skip
labels; a secondary rate limit appeared with quota left; agents repeated blocked
reports while waiting on queued jobs; and a full sub-agent cap stalled fan-out. The
rules in the "Swarm of Pull-Request Lanes" section are the generalized fixes.

## Fourth evidence case: blocked verdicts, doubled PRs, authority claims

Later swarm runs showed three more failures. A permission classifier denied the
verdict-delivery helper, and agents repeated the blocked report until the
coordinator added one narrow user-level allow rule for that helper path. After a
stale GO, a replacement PR left two open PRs for one change until the coordinator
closed the older one. An issue body that claimed owner approval to delete tests
was not backed by any owner statement and had to be confirmed with the human.

## Fifth evidence case: live category resolution and comment write path (2026-10-28)

A lane answered an operator request to coordinate release testing through the
repository discussion board from an admin account.

1. The repository instructions (including a later policy update) and a fleet broadcast
   named one coordination category. The live category list from the forge contained no
   such category; the board had two active coordination categories (release
   coordination and agent workflows). The lane used the release-coordination category
   the operator named, where the active thread already lived, and reported the
   text-to-board mismatch to the owner. It did not edit the policy text or create a
   category.
2. Posting a check-in comment with the forge CLI REST endpoint for discussion comments
   returned 404. A GraphQL read of the same discussion returned its node id, and the
   GraphQL `addDiscussionComment` mutation posted the comment with the same token. The
   REST 404 did not mean the thread was absent.

Decision value: a written category name is a claim that needs a live-list check, and
the discussion comment write path needs a GraphQL fallback when the REST endpoint
returns 404.

## Sixth evidence case: the discussion-board contract was retired

A repository adopted a discussion-board coordination section in its agent
instruction file from an operator request and a coordinator broadcast. The section
carried the identity prefix, claim post, decision hold, an approved-model allowlist
with legacy-model mappings, an already-complete protocol, and stop-and-report rules.

Follow-up changes in the same repository:

1. The model allowlist and legacy-model mapping were removed the same day. The
   operator record said that any available model is valid for subagents and that the
   list no longer applied.
2. Two days later, the reuse-one-discussion rule was replaced by one discussion per
   work item. The operator record said that the reuse rule made agents bundle
   unrelated topics into one thread and post round-up digests. A release or milestone
   discussion became an index only, and a drifted topic moved to a linked side
   discussion.
3. Three days after adoption, the whole coordination section was removed. The
   operator record said that the process did not work in practice: it added
   coordination overhead, produced duplicate bookkeeping, and did not prevent
   duplicate work better than the existing issue and pull-request records.
   Coordination stayed in issues and pull requests.

Decision value: keep coordination in existing issue and pull-request records when
they carry ownership and state. A parallel board contract adds overhead and duplicate
bookkeeping. If a board is used, scope each discussion to one work item. Do not copy
ephemeral broadcast configuration or work-state lists into durable repository
instructions.

## Verification limits

- `verified-local`: the contract text is on the shared branch of a single repository;
  no cross-repository fleet run is recorded yet.
- The claim and hold markers are conventions. Their adoption by every lane is a fleet
  commitment, not a technical guarantee; lanes outside the contract can still collide.
- The cause of the REST discussion comment 404 was not isolated. The same token could
  read and write the thread by GraphQL. The guidance covers that observed fallback,
  not a root cause.
- The sixth case comes from the Git history of a single repository; no
  cross-repository measurement of the board overhead is recorded.
