---
name: parallel-pr-worktree-workflow
description: "Use when executing or rescuing multiple independent PRs concurrently, or when you build or audit a command that prepares and publishes a repair for one PR: each writer needs an isolated worktree, one integration root per independent PR, a bound start point, a receipt-enforced publication gate with sibling-ancestry rejection, dependency-aware batching, current-head CI triage, explicit merge-method/base handling, exact-lease rebases, contamination rescue, and bounded cleanup."
category: ci-cd
date: 2026-12-30
version: "2.4.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags: [parallel-prs, git-worktree, agent-isolation, dependency-waves, current-head-ci,
  mergeability, stacked-pr, auto-merge, contamination-rescue, force-with-lease,
  integration-root, start-point-binding, ancestry-rejection, receipt-binding,
  sibling-ancestry, readback-classification]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/parallel-pr-worktree-workflow.history"
history-cleanup-date: "2026-09-20"
---

# Parallel PR Worktree Workflow

## Overview

Parallelize independent PR work across isolated worktrees while preserving one writer per branch,
explicit dependency order, and current-head evidence. Worktrees isolate `HEAD` and index state;
waves isolate dependencies. A task can begin from a `main` pin. After it begins, evidence decides
whether work is blocked, a main artifact is required, a conflict needs resolution, or CI/CD should
integrate the branch without an agent rebase.

Detailed examples are indexed in
[`parallel-pr-worktree-workflow.notes.md`](parallel-pr-worktree-workflow.notes.md). The complete
superseded source is in
[`parallel-pr-worktree-workflow.history`](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/parallel-pr-worktree-workflow.history).

## When to Use

- Two or more agents will commit or push in the same repository.
- A swarm, fan-out, or repair wave covers more than one independent PR.
- Five or more independent fixes/PRs can be batched for throughput.
- Many PRs need conflict triage, checks, and conditional merge.
- A shared prerequisite must land before a fan-out wave.
- Branch/file contamination has already occurred and individual cleanup is becoming quadratic.
- A stacked PR must be retargeted before auto-merge, or an earlier stacked merge was orphaned.
- Checks are stale/missing, mergeability is DIRTY/CONFLICTING, or a branch predates a trunk CI fix.
- A required review tool is unavailable, although the changes are already in a PR.
- A command prepares a repair worktree for one PR and publishes it in a later call, or you must audit such a publication gate.

## Verified Workflow

### 0. Verify the delivery path before increasing a wave

Before you add workers, verify that the host can perform each required delivery stage.
Apply the repository and host policies. Do not replace a required capability with a weaker check.

| Stage | Required evidence |
| --- | --- |
| Local work | The assigned worktree, owned paths, local commit, and applicable author checks. |
| PR publication | The remote PR exists and its head matches the intended local commit. |
| Source review | An independent review identifies the exact source and its findings. |
| Review validation | The required execution boundary exists and supplies the required exact-head evidence. |
| Merge readiness | The complete review, current-head checks, merge policy, and authority all permit the merge. |

Success at one stage does not prove success at another.
Green CI does not replace separate reviewer validation when that validation is required.
A source review with no findings does not remove an unmet validation requirement.

If a required capability is unavailable, identify the affected stage and its owner.
Stop work that depends on that stage. Continue only authorized work with independent dependencies and adequate delivery capacity.
Preserve completed work and existing PRs. Publish completed units when their publication gates permit it.
Do not enlarge the wave while completed work accumulates behind the same unavailable stage.
Do not repeat unchanged planning or source reviews to substitute for the missing capability.

Report the last verified stage, exact commit, missing capability, next action, and any required authority.
If the user pauses development, stop implementation and preserve the recorded delivery state.
Do not claim that the missing capability or recovery has been verified.

### 1. Inventory live state before editing

For every PR, record number, head branch/OID, base, draft/state, mergeability, merge-state status,
and check rollup. Query required checks and allowed merge methods once for the repository.

```bash
gh pr view <pr> --json number,state,isDraft,headRefName,headRefOid,baseRefName,\
mergeable,mergeStateStatus,statusCheckRollup,url
gh pr checks <pr>
gh repo view --json squashMergeAllowed,rebaseMergeAllowed,mergeCommitAllowed
```

Do not rely on `gh pr checks` alone: it may display earlier-head results. Missing required checks can
mean GitHub cannot synthesize a merge ref because the PR conflicts. Read the full failed job log
before changing code.

### 2. Build dependency waves and ownership maps

Partition work into:

- independent PRs that can start from the same trunk SHA;
- prerequisite PRs that must land first;
- dependents that branch from the prerequisite and target it temporarily; and
- shared hot files that must be serialized.

Use roughly three to four PRs per worker for repetitive conflict work, but one worktree and one writer
per writable branch. Give every worker exact PRs, branch/base, worktree path, owned files, validation,
push lease, and merge policy. Never use the primary checkout when another session may move it.

### 3. Create explicit worktrees

Before you create any worktree, decide the integration root for each independent PR. One integration
result has one integration revision. Independent PRs are not children of one integrated result, so each
independent PR gets its own integration root: receipt, namespace, worktree, and publication call. A
shared root turns one PR head into the common start point for unrelated repairs, and the result then
publishes another PR's complete history.

Bind the start point to the PR instead of supplying one:

| Case | Start object | Required relationship |
| --- | --- | --- |
| In-place repair | The exact observed PR head | The PR head is an ancestor of the result. |
| Clean rebuild | The exact observed base tip | The base is an ancestor. The prior PR head must not become an added ancestor. |
| Declared stack | The exact observed dependency PR head | The live PR base repository, branch, and object equal that dependency head. |

A different PR head is permitted only when the live base identifies that dependency. Reject a start
point taken from any other PR head.

Enforce the binding with an immutable receipt, not with prose or session state. Name the receipt
by a digest of its fields and validate the digest on every read. Bind the target repository, PR
number and URL, base and head repository, branch and tip, mode, start repository, branch and
object, dependency, preparation census, source configuration digest, namespace and worktree
identity, and expected remote head. Keep publication progress (candidate object, completed
preflight, outcome) in a separate locked outcome record. Do not change the receipt after
preparation.

Give each receipt its own bare Git namespace below a build directory. Put every new ref, the local
branch, and the worktree in that namespace. Keep the source checkout read-only. When preparation
fetches the start branch, require the fetched commit object to equal the recorded start object. A
mismatch is a rejection: prepare again from the live PR; do not use the moved branch.

```bash
git fetch origin
git worktree add -b <branch> <absolute-path> origin/main
git -C <absolute-path> status --short --branch
```

For an existing remote PR branch, create a unique detached or local-branch worktree without
switching a possibly dirty local checkout:

```bash
git worktree add --detach <absolute-path> origin/<pr-branch>
```

Use the worktree path for all edits and commands. Verify branch and changed paths before commit.
Unique paths are permanent isolation boundaries for the run; do not recycle a path across agents.

### 4. Triage current-head CI and mergeability

Connect failures to `headRefOid`. If a check is red, inspect the actual job log. If a required check
is absent and `mergeable=CONFLICTING`/`mergeStateStatus=DIRTY`, the reported conflict permits a
rebase—waiting cannot create a merge ref. After a push, `mergeable=UNKNOWN` usually means
recomputation; poll rather than inventing a new defect.

When a branch fails on dependencies or workflows, inspect trunk history before editing branch code.
For an active task, rebase only if the main fix is required to complete that task. A stale base alone
does not permit a rebase. For a completed task without a conflict, let CI/CD or the merge queue
perform integration.

```bash
git fetch origin main <pr-branch>
git rebase origin/main
<focused-tests-and-lints>
git push --force-with-lease=refs/heads/<pr-branch>:<observed-old-head> \
  origin HEAD:refs/heads/<pr-branch>
```

Run focused tests for the edited surface and the repository's complete required validation. After
each push, query checks again because one gate can mask the next. Distinguish unrelated local host
failures from the repository's current-head CI evidence, but report both honestly.

### 5. Handle shared prerequisites and stacked PRs

Land a common blocker as its own PR. Branch dependents from that prerequisite and target the
prerequisite branch only while it is genuinely expected to merge. Before arming auto-merge on a
dependent, confirm the prerequisite content is on trunk and retarget the dependent to trunk. Do not
rebase a completed dependent merely to remove redundant commits; CI/CD owns ordinary integration.
Rebase only if the retargeted PR reports a conflict:

```bash
gh pr edit <dependent-pr> --base main
# Run only when the retargeted PR reports a merge conflict.
git rebase origin/main
git push --force-with-lease=refs/heads/<branch>:<old-head> origin HEAD:<branch>
```

Only then enable the repository-supported merge method. A dependent left based on a branch that is
closed unmerged can merge into that dead branch and become orphaned. If already orphaned, cherry-pick
the intended squash/commit onto a fresh trunk branch, validate, and open a new PR to trunk.

### 6. Commit and publish each isolated unit

For each worktree:

1. Make only the assigned change.
2. Run pre-commit on all PR-diff files and relevant/full tests.
3. Inspect staged paths and commit under repository signing/DCO policy.
4. Push the exact branch, create/update its PR, and verify the live head.
5. Enable auto-merge only if authorized, the base is final, and the method is allowed.

Do not assume `--rebase`; detect repository settings and use the accepted method, commonly squash.
Do not publish generic PR bodies: summarize the actual delta, dependency, and runnable evidence.

Hold the receipt lock across the publication preflight and each outcome-record update. Run the
preflight in this order before the push:

1. Validate the receipt, namespace manifest and configuration, worktree identity, local branch,
   and candidate object from the worktree `HEAD`. Validate the mode start and ancestry
   relationship.
2. Read the live target PR and, in `stacked` mode, the dependency PR. Compare every receipt-bound
   field: repository, number, URL, state, base repository, branch and tip, head repository, branch
   and tip, and the stacked relationship.
3. Read a fresh bounded open-PR census from the base repository. Request explicit pages of 100 PRs
   and permit at most 100 pages. Reject malformed rows, duplicate numbers in one page, and a
   full final page that prevents proof of complete traversal.
4. Fetch each live sibling head into a private namespace ref. Reject any sibling head that is an
   ancestor of the candidate unless it is the declared stacked dependency. Compare the candidate
   with the union of the receipt-time and live census heads.
5. Record the candidate and the completed preflight in the outcome record.
6. Read the target PR and, in `stacked` mode, the dependency PR again after the census and sibling
   fetches. Compare every field again. A change during the census rejects the publication.
7. Read the exact remote head branch from the canonical head repository and require the recorded
   expected head tip. Push the recorded object (not a symbolic ref) with the exact lease to the
   canonical URL of the head repository. Use the head repository for a fork-owned branch.

```bash
git push --force-with-lease=refs/heads/<head-branch>:<observed-head-oid> \
  <head-repository-url> <result-oid>:refs/heads/<head-branch>
```

Validate local state again immediately before the push process starts: the namespace manifest,
directory identities, configuration, and that worktree `HEAD` equals the candidate. The validator
runs only when a child process starts, never for a dry-run. Its failure starts no child and is not
a retryable network failure.

An exact lease proves only that the remote head did not move. It does not prove that the local
history starts from this PR's base, so a lease can succeed while it publishes unrelated ancestry.
After the push, read the exact head branch again and classify the result:

- The branch equals the result object: record `published`, or `reconciled` for an earlier
  publication.
- A failed push leaves the expected old head: record `temporary-failure`.
- The branch equals another object: record `rejected`.
- Readback fails after a possible push: record `unknown` and do not retry.

Record the outcome in the locked outcome record. A later call with an `unknown` record reads back
before another push and returns `reconciled` when the result is present. Permit a retry only when
the final target and dependency validation still matches and the remote still shows the exact
expected old head. Never roll back a confirmed publication: a new correction uses a new receipt
that binds the newly observed PR head.

### 7. Rescue cross-contaminated branches

If concurrent workers used a shared checkout and commits are tangled, stop publishing individual
branches. Export staged/unstaged safety patches, identify every intended commit, and create one fresh
integration worktree from trunk. Cherry-pick the worker commits in dependency order, resolve once,
run combined validation, and open one consolidation PR referencing every issue. Close superseded
worker PRs with a link.

This rescue is preferable when per-branch disentangling is O(N²). For a single hijacked branch,
stash/export the local delta and apply it in a fresh owned worktree; never continue after another
session moves `HEAD`.

### 8. Merge in waves and preserve cleanup state

Wait for current-head required checks and mergeability. Merge or arm only authorized PRs. After all
PRs in a wave land, fetch the new trunk and create the next wave from that head. Never branch a
dependent wave from stale local main.

Cleanup happens per PR only after merge/closure and work preservation are proven:

```bash
git worktree remove <absolute-path>
git worktree prune
```

Dirty, locked, submodule-containing, or otherwise force-required worktrees need the repository's
guarded cleanup policy; do not improvise destructive commands.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Concurrent work in primary checkout | Concurrent work in primary checkout | Shared HEAD/index contaminates branches | One explicit worktree per writer |
| Check delivery capabilities after implementation | Increased a wave before verifying a required review capability | Published work could not complete its review | Verify each required stage before increasing the wave |
| Branch all dependents from trunk | Branch all dependents from trunk | Shared prerequisite blocks every PR | Land prerequisite, then fan out |
| Arm auto-merge while still stacked | Arm auto-merge while still stacked | May merge into a dead intermediate base | Retarget to trunk; rebase only if the retargeted PR conflicts |
| Trust stale check table | Trust stale check table | Results may belong to an old head | Bind checks to `headRefOid` |
| Wait for missing validate on conflict | Wait for missing validate on conflict | No merge ref exists | Rebase when mergeability is conflicting |
| Fix branch code before checking trunk | Fix branch code before checking trunk | Duplicates already-landed CI/dependency fixes | Inspect logs and trunk history; rebase only if an active task needs the main fix |
| Bare force-with-lease | Bare force-with-lease | Does not pin the observed PR head explicitly | Lease exact branch and old OID |
| One integration root for a multi-PR repair wave | Gave independent PR repairs one integration revision taken from another PR head | Each repair published the other PR's history; the diff grew from four files to more than a hundred | Give each independent PR its own integration root and reject any start point from another PR head |
| Check candidate ancestry only against the recorded start point | Compared the result with its own start object and relied on the exact lease | The lease succeeds when the remote head did not move, but a merge can put another live PR head into the candidate ancestry | Reject any live open-PR head that is an ancestor of the candidate unless it is the declared stacked dependency |
| Read the live PR once before the census | Used one target and dependency read before the census and sibling fetches | A base branch, base tip, or dependency can change during the census, so the preflight validates stale data | Read the target and dependency again after the census and before the push |
| Fetch the start branch without a recorded-object check | Accepted the fetched branch tip as the start object | The branch can move between the API read and the fetch, so preparation starts from a new tip | Require the fetched commit to equal the recorded start object; reject a mismatch |
| Keep publication progress only in the preparation receipt | Stored the candidate and outcome in the receipt that preparation wrote | A changed receipt no longer shows the prepared state, and an unknown outcome cannot be reconciled against an unchanged receipt | Keep the receipt immutable and write progress to a separate locked outcome record |
| Repair many contaminated PRs separately | Repair many contaminated PRs separately | Tangled commits create quadratic cleanup | Consolidate by cherry-pick in one fresh branch |
| Reuse worktree paths | Reuse worktree paths | Risks stale state and ownership ambiguity | Unique path per writer/run |

## Results & Parameters

Worker brief:

```text
PR and issue: <identifiers>
worktree: <absolute path>
head branch/OID: <branch>/<oid>
base branch/OID: <branch>/<oid>
owned and forbidden paths: <lists>
dependency wave: <number and prerequisites>
focused/full validation: <commands>
push: exact force-with-lease if rewritten
merge: off | authorized method after final-base confirmation
```

Publication gate parameters:

```yaml
publication_gate:
  receipt: digest-named immutable JSON, validated on every read
  outcome_record: separate locked file with states preflight-complete, published,
    reconciled, temporary-failure, rejected, unknown
  namespace: receipt-owned bare Git repository below the state root
  census: {page_size: 100, max_pages: 100, reject_full_final_page: true}
  sibling_ancestry: reject a live open-PR head ancestor unless declared stacked dependency
  final_rechecks: [target_pr, dependency_pr, exact_remote_head]
  lease: --force-with-lease=refs/heads/<head-branch>:<observed-head-oid>
  push_target: canonical https URL of the head repository
  exit_classes:
    published_or_reconciled: 0
    rejected: 1
    argument_error: 2
    temporary_failure_before_write: 75
    unknown_after_possible_write: 76
    interrupted_before_write: 130
```

Orchestrator acceptance requires one writer per branch, no unowned files, current-head green required
checks, correct final base, supported merge method, and a recorded final head/merge OID.

## Verified On

- Verified-ci parallel PR, current-head triage, conflict rebase, endpoint/workflow drift, and stale
  automation branch rescues through 2026-07-01.
- Verified-local implementation session on 2026-12-30: real-Git tests for receipt binding, all
  start modes, fork heads, exact leases, bounded census validation, sibling-ancestry rejection,
  late live drift, and readback classification, plus subprocess-level command outcome tests.
- Compacted for issue #3335 without changing the evidence classification.
