---
name: pr-review-loop-orchestration-agent-patterns
description: "Use when implementing or debugging an agent-driven PR review/fix loop: progress must be commit-gated, GO convergence bounded, inline comments diff-valid, review evidence fully paginated, branch/head identity live-bound, pre-existing threads disposed before a fresh panel, non-blocking threads correctly dispositioned, non-blocking findings kept out of inline threads when threads gate GO, and merge conditional on the reviewed head."
category: ci-cd
date: 2026-08-08
version: "2.4.0"
license: BSD-3-Clause
verification: verified-ci
user-invocable: false
tags: [implement-review-loop, review-thread-resolution, commit-gated-progress,
  verdict-go-convergence, inline-comment-diff-hunk, "422", no-commit-retry,
  graphql-review-threads, go-only-short-circuit, headrefname, ci-gate-owns-policy,
  state-skip-on-exhaustion, out-of-scope-thread-disposition, head-bound-review,
  connection-pagination, reviewed-head-rebind, rebase-conflict-budget,
  duplicate-plan-ownership, homericintelligence, nonblocking-summary-body,
  zero-unresolved-thread-go-gate]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pr-review-loop-orchestration-agent-patterns.history"
history-cleanup-date: "2026-09-20"
---

# PR Review Loop Orchestration and Agent Patterns

## Overview

A review loop advances only on externally observable evidence: a real commit, a complete thread
snapshot, an explicit verdict, and a head-bound merge check. Model self-report, zero comments, or a
branch-name convention are not evidence. Keep reviewer, fixer, CI-policy gate, and merge owner
responsibilities distinct.

Case-level evidence is indexed in
[`pr-review-loop-orchestration-agent-patterns.notes.md`](pr-review-loop-orchestration-agent-patterns.notes.md).
The full superseded source is in
[`pr-review-loop-orchestration-agent-patterns.history`](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pr-review-loop-orchestration-agent-patterns.history).

## When to Use

- Threads are resolved even though the fixer produced no commit.
- The loop exits on AMBIGUOUS/NO-GO, zero threads, or one unchanged iteration.
- GitHub rejects generated inline comments with HTTP 422.
- A no-commit CI-fix needs one bounded retry with unresolved evidence.
- A reviewer/fixer lacks shell or GitHub capabilities, or GraphQL fields fail at runtime.
- Existing PR discovery assumes an issue-derived branch rather than `headRefName`.
- Review duplicates a policy already enforced by a required CI gate.
- Non-blocking/out-of-scope comments are incorrectly edited or marked addressed.
- A GO gate requires zero unresolved review threads, and the review has non-blocking findings.
- Review evidence can span multiple pages or nested comment connections.
- The reviewed head changes, becomes behind/conflicting, or is merged from a queue.
- A fresh review launch ends in seconds without agent jobs and routes to remediation because the pull request already has an unresolved review thread.

## Verified Workflow

The state transitions below describe the recorded automation protocol. Preserve its
machine-consumed outcomes when maintaining that loop; they are not additional
approval or commit gates for unrelated interactive work. Reuse task authorization,
and continue independent work when one PR lacks evidence or a required decision.

### 1. Bind the loop to the live PR and head

Resolve the PR first, then use its real `headRefName`, `headRefOid`, and base. Never infer the head
from an issue number. Persist the reviewed head and branch-point snapshot as part of the review
record.

```bash
gh pr view <pr> --json \
  number,state,headRefName,headRefOid,baseRefName,mergeable,mergeStateStatus,statusCheckRollup,url
```

If the current branch already belongs to a MERGED PR, it is a spent identity. Follow-up work uses a
fresh branch and PR. Duplicate plan publishers should lose an ownership/admission race as a benign
terminal outcome, not poison an already completed run.

### 1a. Dispose of pre-existing threads before a fresh review panel

When an automated review stage adopts a pull request that already has an unresolved review thread,
the stage can route directly to implementation remediation before it starts the reviewer panel. In
that path it emits a failure disposition in seconds with zero agent jobs and no new verdict. The
pre-existing thread owns the gate; the head, checks, and reviewer model are not the cause.

1. Read the complete open-thread snapshot before a fresh review launch. If a launch ends quickly
   with a remediation disposition and zero reviewer jobs, check the open-thread count first.
2. Reply to each pre-existing thread with its evidence-based disposition, then resolve it. A bot
   finding on a changed line still counts as a pre-existing thread; do not assume a new panel round
   supersedes it.
3. For a false-positive bot finding, resolve the thread with the canonical evidence instead of
   changing correct code to satisfy the analyzer. Keep the fix evidence separate from the false
   positive.
4. Relaunch the review after the unresolved-thread count is zero. An unchanged head can proceed to
   the panel after thread disposition; a new fix commit changes the head and needs a fresh review.

### 2. Assign capabilities and ownership explicitly

The reviewer needs repository/diff inspection and review-posting capability. The fixer needs shell,
editing, tests, commit, and push. A constrained code-reviewer agent that cannot run commands or post
reviews is not a fixer or GitHub review publisher. The coordinator owns iteration limits, head
binding, state transitions, and merge admission.

Required CI gates own deterministic policy such as issue linkage and signed commits. Do not ask an
LLM reviewer to rediscover those facts, especially when a policy fetch can fail open into a false
violation. Keep advisory gates advisory and read the live required-check configuration.

### 3. Collect complete review evidence

Before concluding that no blocking evidence exists, paginate every review-thread connection and
every nested comment connection. Preserve stable thread/comment IDs, author, body, path, line/side,
resolution state, and timestamps. A first page or top-level review summary is insufficient.

Take the branch-point snapshot before any post-review rebase. Review the proposed patch relative to
that original base; rebasing first can erase the context that the reviewer was supposed to inspect.

### 4. Validate inline comment locations

GitHub accepts an inline review comment only on a line represented by the PR diff. Parse hunk headers
of the form `@@ -oldStart[,oldLen] +newStart[,newLen] @@`; omitted lengths mean one line. Track old
and new coordinates through context, deletion, and addition lines. RIGHT-side comments target new
file `+`/context lines; LEFT-side comments target old file `-`/context lines.

Before posting, verify path, side, and line against the parsed changed-line set. If no legal inline
anchor exists, post a non-inline review body or omit the comment according to policy; do not retry
the same invalid payload.

### 5. Run a commit-gated review/fix cycle

For each bounded iteration:

1. Snapshot the current head and unresolved blocking threads.
2. Run the reviewer and parse an explicit GO, NO-GO, or AMBIGUOUS verdict.
3. If GO, ensure required checks and head-binding conditions are satisfied. Before a coordinator issues GO, run the fast checks that CI enforces without a long build, or require the reviewer to list them: test-tier or shard registration of new tests, allowlist counts, command and binary documentation tables, formatter, and type check. A GO that skips these costs an extra CI round on most pull requests when one coordinator batches many review-and-babysit jobs in parallel.
4. If non-GO with blocking threads, dispatch the fixer with their verbatim bodies and IDs.
5. Compare the repository head before and after the fixer.
6. Resolve only threads whose disposition is supported by the resulting commit or an accepted
   no-edit disposition.
7. Re-review the new head; never treat the fixer's self-report as convergence.

Thread resolution belongs to the reviewer/coordinator, not the fixer. A claimed change without a
new commit is no progress. Run pre-commit against the full PR diff from the merge base, not merely
the files the last agent remembers editing.

Existing PR idempotency short-circuits only on a valid GO for the current head. `has_go or has_no_go`
is wrong: it permanently skips PRs that need another iteration. Zero threads is not equivalent to
GO; AMBIGUOUS/NO-GO continues until explicit GO or the configured maximum is truly exhausted.

### 6. Handle no-commit outcomes and bounded retry

When a CI/review fixer produces no commit while blocking threads remain, perform exactly one forced
engagement retry. Inject unresolved thread text verbatim, state that a real commit is required for
progress, and provide the current failure/check evidence. Persist a forensic marker containing PR,
head, attempt, unresolved IDs, and outcome.

If the retry also produces no commit, leave threads unresolved and classify the terminal state
honestly. Do not resolve based on prose. For stale PRs, a deterministic zero-thread NO-GO can be an
intentional no-progress escalation to `state:skip`; inspect the anomaly comment before diagnosing a
reviewer defect. A freshly implemented PR entering the same state warrants investigation.

### 7. Disposition non-blocking and out-of-scope threads

A reviewer may explicitly classify a comment as non-blocking, pre-existing, follow-up-worthy, or
outside the approved plan. Give it a recorded disposition without changing code and keep it out of
the `addressed` set when the contract defines addressed as in-scope remediation. Resolving a comment
means deciding what happens; it does not always mean editing.

If a requested edit violates an approved guard—such as a required count not increasing—preserve the
guard and create/link a follow-up instead. An empty addressed set is a valid no-op when all comments
were correctly deferred.

### 7a. Put non-blocking findings in the review body when threads gate GO

A review verdict can require zero unresolved review threads before it can apply a GO label. An
inline review comment opens a review thread. An inline comment for a non-blocking finding therefore
creates a thread that blocks the same verdict.

1. Classify each finding as blocking or non-blocking before you publish the review.
2. Put blocking findings in inline comments at the exact changed line. Put non-blocking findings,
   such as minor nits, documentation-count errors, or test-coverage suggestions, in the review
   summary body with an explicit severity label.
3. Use one review publication for the summary and the inline comments. The reviewer still posts one
   batched review.
4. Read the thread snapshot after publication. If an inline comment is non-blocking, reply with its
   disposition and resolve it before you apply GO.
5. Do not expect a zero-thread gate to ignore an open minor thread. Do not omit a non-blocking
   finding only to keep the thread count at zero; record it in the summary body.

### 8. Validate GraphQL against the live schema

Do not guess mutation fields. Introspect the live schema or use documented leaf selections before
shipping. Distinguish:

- `Field 'X' doesn't exist on type 'Y'`: wrong selected output field.
- `InputObject '<Input>' doesn't accept argument '<arg>'` plus unused variable: wrong mutation
  input/name.

For replies, use the schema-supported review-thread reply mutation and select a valid leaf (for
example the returned comment ID). Resolution uses the separate resolve-thread mutation. Keep query
pagination and mutation behavior covered by focused tests.

### 9. Rebind before merge

A GO applies to one exact reviewed head. Immediately before a normal conditional or queue merge,
re-read the PR head and required checks. If the head changed, discard the stale GO and re-review.
If it reports a merge conflict after review, use the host-owned bounded rebase path, restore the
writer checkout, re-run validations, and re-enter review. If it is only behind, let CI/CD or the
merge queue integrate the base update. Enforce a conflict/retry budget; remote-head drift must not
become an unbounded force-push loop.

A push does not clear an armed auto-merge request or a state label. Both survive a rebase or a
small follow-up commit, so no mechanism blocks a merge on a head that no reviewer has seen. After
such a push, require a fresh review of the new head before you trust the earlier GO. The review can
be short when the change is a rebase plus a mechanical edit (for example a registry-only change):
check the range-diff or the new commit, and name the new head in the verdict.

A state label is not a review. A pull request can carry the GO label with no review comment at all,
because a person, a script, or an earlier head set the label. Before you rely on an armed
auto-merge, list the review comments and find one that names the current head. If none exists,
review the diff and post the verdict first. Do not treat the label as the review record.

### 10. Take over a draft PR

Before you rebase, fix, or mark a draft PR ready, read its body and comments to learn why it is a
draft. Common reasons are a pending dependency, an unfinished plan, and an author who still
works on it. Check that the author's worktree or session is idle (recent commits, a lock, or a
claim comment). Only then rebase, fix, review the new head, and mark the PR ready. If the author
is active or the reason is unresolved, report that to the coordinator and do not take over.

Merge evidence includes the reviewed head, final head, required check conclusions, merge commit or
squash OID, and complete thread disposition snapshot.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Resolve on model self-report | Resolve on model self-report | No repository evidence changed | Gate progress on actual commit/head |
| Exit on zero comments | Exit on zero comments | Verdict may still be NO-GO/AMBIGUOUS | Require explicit GO or true exhaustion |
| Skip existing PR on NO-GO | Skip existing PR on NO-GO | Prevents remediation forever | GO-only idempotency shortcut |
| Retry invalid inline payload | Retry invalid inline payload | Line is not on a diff hunk | Parse old/new hunk coordinates first |
| Infer branch from issue number | Infer branch from issue number | Fetches the wrong/nonexistent head | Read live `headRefName` |
| Reviewer rechecks CI-owned policy | Reviewer rechecks CI-owned policy | Fetch errors create false violations | Let deterministic required gates own policy |
| First-page thread audit | First-page thread audit | Misses blocking nested/page-two evidence | Paginate both connection levels |
| Resolve every comment by editing | Resolve every comment by editing | Violates scope and follow-up semantics | Record explicit no-edit dispositions |
| Merge after head drift | Merge after head drift | GO no longer covers the code | Rebind and re-review exact head |
| Start a fresh panel over an unresolved bot thread | The launch ended in seconds with a remediation disposition and zero agent jobs; no reviewer ran | The open thread short-circuited the stage before panel start; a new panel does not clear existing threads | Resolve or reply to pre-existing threads first; check open threads when a launch produces zero reviewer jobs |
| Inline comment for a non-blocking finding under a zero-thread GO gate | Posted a minor finding as an inline review comment on a clean head | The inline comment opened an unresolved thread, so the review could not apply GO without a thread resolution round | Classify findings before publication; put blocking findings inline and non-blocking findings in the review summary body |

## Results & Parameters

Loop state contract:

```text
MAX_REVIEW_ITERATIONS = <bounded positive integer>
reviewed_head = <oid>
branch_point = <oid>
verdict = GO | NO-GO | AMBIGUOUS
unresolved_blocking_thread_ids = [...]
head_before_fixer = <oid>
head_after_fixer = <oid>
forced_no_commit_retry_used = true | false
addressed_thread_ids = [...]
deferred_thread_dispositions = [{id, reason, follow_up}]
required_checks = [{name, conclusion, head_oid}]
merge_proof = {final_head, merge_oid}
```

Review/fixer prompts should include PR URL, exact head/base, owned files, forbidden scope, unresolved
thread bodies, expected commands/tests, commit requirements, and the iteration budget.

## Verified On

- Verified-ci orchestration, thread, GraphQL, branch-point, and head-rebind behavior through
  2026-08-08.
- Compacted for issue #3335 without promoting any evidence classification.
- PR automation host: 2026-12-18 pre-existing-thread short-circuit: a bot thread on a changed line
  made a review launch exit before panel start with zero agent jobs; after a fix and thread
  resolution, the next launch ran the panel and returned a verdict. Verified-local.
- PR review channel selection: on a clean head, non-blocking findings in the review summary body
  opened zero threads and permitted GO under a zero-unresolved-thread gate; an inline comment
  would have opened a blocking thread. Verified-local.
