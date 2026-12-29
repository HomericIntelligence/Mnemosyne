---
name: planning-check-already-shipped-before-planning
description: "Check whether follow-up work already exists before planning or re-running it. Use for stale issue paths, counts, uncommitted work, partial delivery, closeout evidence, multi-item issues with a recorded remainder, re-dispatched task runs, a fresh planning dispatch on an issue that already has an open pull request, and quarantined-test restoration issues whose exception-manifest entries are already removed."
category: architecture
date: 2026-12-29
version: "2.7.0"
user-invocable: false
license: BSD-3-Clause
verification: verified-local
tags: [planning, already-shipped, stale-premise, extraction, migration, provenance, closeout, partial-delivery, remainder-list, class-conversion, cross-repo, acceptance-criteria, replan, redispatched-task, duplicate-report, open-pr-delivers-diff-only, plan-artifact-separate, rebind-review-conditions, quarantined-test-restoration, exception-manifest, exact-node-evidence, hosted-junit, moot-candidate]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/planning-check-already-shipped-before-planning.history"
history-cleanup-date: "2026-09-20"
---

# Planning: Check If Already Shipped Before Writing a Plan

## Overview

An issue describes a past snapshot, not necessarily the current tree. Before designing work, prove
whether the requested behavior is absent, already merged, or present as uncommitted work in another
worktree. A shipped implementation changes the deliverable from reimplementation to a
forward-looking verification-and-closeout plan; it does not eliminate the need for a plan. A prior
completed run of a re-dispatched task changes the deliverable from re-execution to a
verification-and-stop verdict; it does not call for a new report. When the consuming workflow
contract defines complete-on-main work as moot, for example an issue plan-and-review exchange with
a moot-candidate outcome, the deliverable is a verdict with evidence and no plan artifact.

The operational rules are retained here. Session transcripts and case-specific counts are in
[the notes](./planning-check-already-shipped-before-planning.notes.md); the exact superseded skill is
in [history](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/planning-check-already-shipped-before-planning.history). Verification remains
`verified-local`: the provenance and investigation commands were exercised, while cited downstream
plans and sibling-repository CI retain their documented evidence limits.

## When to Use

- An issue requests an extraction, migration, decomposition, consolidation, or follow-up filed
  before recent merges.
- It cites exact paths, line/method counts, or acceptance criteria phrased as future work.
- A target module already exists, the source directory is absent, or the named symbol moved.
- `git status` or `git worktree list` reveals sibling work that `git log` cannot see.
- A reviewer rejects a plan as a retrospective status note or as relying on false provenance.
- Tests are red and someone proposes dismissing them as unrelated or from another branch.
- A plan touches `../OtherRepo/` or claims another repository's CI is green.
- The same count appears in multiple sections, or the issue's estimate differs from disk.
- A long-running check tempts the author to emit an empty or placeholder plan artifact.
- An agent is about to claim an unassigned issue for a plan-implement cycle, and the issue's
  evidence cites files and symbols at report time; a merged fix that never referenced the issue
  leaves the issue open while the behavior already holds at the default branch.
- The same operational task was dispatched more than once, and an earlier run may have completed
  it, including its required report write.
- A fresh planning dispatch arrives on an issue whose body still carries the pre-implementation
  state, for example an early planning label or stale cited line content, and the session context
  may already hold a prior plan, a plan-review GO, and an open pull request for that issue.
- An issue asks to restore quarantined or skipped tests: its body lists exact pytest node IDs and a
  temporary-exception manifest, and a merged repair may already have fixed the fixture and removed
  the entries.
- Hosted pass evidence for one restored test node is needed while the aggregate job or workflow
  conclusion is green but does not name the node.

## Verified Workflow

### Quick Reference

```bash
# Synchronize and inventory all possible sources of truth.
git fetch origin
git status --short
git worktree list
git log --oneline -20 origin/main

# Measure and locate rather than trusting issue prose.
wc -l path/to/file.py
grep -cE '^\s+(async )?def ' path/to/file.py
grep -rn '<SymbolOrBehavior>' --include='*.py' .

# Prove whether an artifact and its wiring belong to HEAD or local WIP.
git cat-file -e HEAD:path/to/test.cpp
git status --short path/to/test.cpp path/to/CMakeLists.txt
git show HEAD:path/to/CMakeLists.txt | grep '<test-name>'

# Find a landed fix when the issue-number search comes back empty:
# the fix commit may reference the issue only in its subject, or not at all.
git log --oneline origin/main -S '<SymbolOrErrorStringFromTheIssue>' -- <cited/path.ext>
git show <fix-commit> --stat

# Quarantined-test restoration: find the repair commit by the exact node ID in the
# temporary-exception manifest, then check current membership with a fixed-string search.
git log --oneline origin/main -S '<exact pytest node ID>' -- <exception-manifest-path>
grep -Fn '<exact pytest node ID>' <exception-manifest-path>   # empty = entry already removed

# Exact-node hosted pass: read the JUnit XML artifact of a run at the default-branch
# commit and find the testcase for the exact node with no failure, error, or skipped
# child. Affected-node CI logs also print a machine record whose "passed" list names
# the selected case. A green job or workflow conclusion is not exact-node proof.
gh api repos/<user>/<repo>/actions/runs/<run-id>/artifacts

# Verify a merged closing PR and the actual main-branch content.
gh pr list --state all --search '<issue-number> in:body' \
  --json number,state,mergedAt,url
git show origin/main:path/to/file | grep '<acceptance-marker>'

# Re-dispatched task: bind live state and the latest prior-run report first.
git fetch origin
gh pr view <number> --json headRefOid,baseRefName,mergeStateStatus,labels,comments
git merge-base --is-ancestor origin/main HEAD && echo "branch sits on the current base"

# The issue still cites the defect and may carry an early planning label.
# Enumerate the issue's own prior artifacts before you plan anything.
git show origin/main:<cited-path> | sed -n '<cited-first>,<cited-last>p'   # defect still at the tip?
gh issue view <issue-number> --json state,labels,comments \
  --jq '{state, labels: [.labels[].name], comments: [.comments[].body[0:120]]}'
gh pr list --state open --search '<issue-number> in:body' --json number,state,\
headRefOid,baseRefOid,mergeable,mergeStateStatus,labels,url
gh pr diff <candidate-pr>       # is the requested change already the whole diff?
```

An open pull request delivers only the change its diff contains. It does not deliver the plan. The
plan artifact stays the actor's obligation, and a re-plan must still bind every condition of the
retained review to the current tip. Report both facts: the implementation is complete, and the plan
now records the residual work, for example a check classification and a merge.

### 1. Freeze the evidence boundary

Record `git rev-parse origin/main`, the issue update time, repository status, and worktree list.
Search open and merged PRs by issue number and key symbols. A local branch name or a GitHub issue's
open state does not establish that work remains. Re-fetch before making the final determination.

When the issue-number search returns nothing, do not conclude that work remains: the fix commit may
reference the issue only in its subject, or not at all, and a closing keyword may be absent from the
fix PR body. Search the change history for the cited symbol instead, and read the cited region at
the default branch. A pickaxe hit whose subject or body references the issue, or whose diff
implements the requested behavior, is the landed fix.

Inspect every worktree. `git log` cannot reveal an uncommitted implementation in a sibling checkout.
For each candidate, compare status, branch, base, and the relevant paths. Never overwrite or absorb
uncommitted work while performing this read-only investigation.

### 2. Verify prior runs of a re-dispatched task

The same operational task can reach several agent runs, and each run receives the same snapshot
prompt. An earlier run may have finished the whole task, including its required report write.
Before you execute, bind the live state and the latest prior report to the task's completion
criteria:

- Read the destination surface first: branch head, base, merge state, gate labels, check results,
  and the latest status comments.
- Treat the latest completion report as evidence, not as truth. Re-prove each reported claim
  against live state.
- If every completion criterion already holds and the latest report matches that state, the
  deliverable is complete. Verify, record the verdict, and stop. Add no new report.
- If live state moved after the latest report, do only the delta: re-run the affected step,
  publish one updated report, and keep prior evidence that still holds.
- Separate the two deliverables before you reuse prior work. A planning artifact and an
  implementation are different artifacts. An open pull request for the issue, even one with a
  terminal review GO and a recorded one-change diff, satisfies the implementation only. The
  planning artifact is still owed, and a prior plan whose anchors decayed must be replaced rather
  than repeated.

### 3. Test the issue premise cheaply

Run existence, absence, and symbol searches before a full build:

```bash
find <target>/src -type f -name '*.<ext>'
test ! -d <source>/src/<moved-dir>
grep -rl '<MovedSymbol>' <source> <target>
git diff --stat origin/main...HEAD
```

Measure cited LOC, methods, files, and generated artifacts directly. Store each measurement once and
reuse it throughout the plan. If the issue estimate differs, state both the estimate and the current
measurement; do not silently mix them.

### 4. Map acceptance criteria to evidence

Create a table with one row per acceptance criterion: current observation, exact command, expected
result, evidence boundary, and remaining action. Build and run the actual suite needed by “CI passes”;
file presence alone proves only structure. Account for feature guards such as `#ifdef`, optional
dependencies, test labels, and generated code. A green subset is not full-suite evidence.

Read repository wrappers before adding arguments. In the cited Python case, `pixi run mypy` already
targeted the whole tree, so adding paths created duplicate modules; ad-hoc pytest subsets needed
`--no-cov` to avoid interpreting an aggregate coverage gate as a test failure. These flags are
repository-specific; inspect the wrapper's argument contract when selecting commands.

When work is already present, test the current tree and, when relevant, `origin/main`. Distinguish:

- **merged:** present at immutable `origin/main` SHA;
- **local WIP:** present only as tracked/untracked changes in a worktree;
- **partially shipped:** structural criterion passes but runtime/integration criterion does not;
- **not shipped:** requested artifact and equivalent behavior are absent.

Disposition for a merged fix found at claim time: when the landed fix commit's own tests cover the
evidence paths the issue cites, record a disposition comment naming the fix commit and the covering
tests, close the issue as completed, and release the claim. Start no plan cycle and add no
duplicate regression guard: the fix's own tests are the guard. Reserve the regression-guard route
for the case where the invariant holds but no test pins it.

### 4a. Separate the closed items from the open items

An issue that names several items is usually a partial delivery. Do not select "already shipped,
close it" or "not shipped, plan it" from the issue state or from the latest merged PR alone. Read the
primary record to get an explicit remainder list, then decide for each item:

1. Read the issue, its deciding comments, and the authority record it cites (ADR, design plan,
   owner decision). The authority record carries the general rule and the per-item verdicts.
2. Open the primary record of the merged delivery and find the section that names what it did **not**
   do. Use that list as the remainder boundary. Do not derive the remainder from the diff alone.
3. Verify each item marked done: read the cited symbol and confirm it has the new behavior, not only
   that the file changed.
4. Verify each listed remainder: read the cited site and confirm it still has the old behavior.
5. For each remainder, write down the decided class: convert, keep, delete, or defer with an owner.
   A site that the authority record places in the same class as a shipped item belongs to the
   remainder, even when the last merged PR kept it.

   `Keep` is a decision that needs a named owner and record. When the requirement retires a
   decision option, a row that still carries that option is not a keep. It is an open item that
   blocks the requirement. Mark each such row as blocking with the option it still offers, and
   do not report it as shipped or retained.
6. Plan only the remainder, and state the evidence for each closed item in the plan.

Before you write the plan, scan the tree for every other site that carries the same defect class.
The authority record usually samples this population. A hand-written list of remaining sites
understates the work, and the plan then passes an early review and fails at implementation. Bound
the scan by a decision rule that names the keep class in words, for example authority and
authentication checks.

A class conversion changes control flow across many callers. Put these counts in the plan; they are
the sites a reviewer finds first:

- the count of changed function signatures, and each caller of each signature;
- each reference to a symbol you delete, including the import line, every `except` clause, and
  every module-level tuple or re-export that names it;
- each trusted module that cannot import the new dependency by design, which needs a callback or a
  threaded value instead.

Measure each count with a search command and keep the command result as the evidence.

### 4b. Already-repaired test-restoration issues (exception manifests)

A temporary-exception manifest lists exact skipped pytest node IDs next to repair issues. A repair
issue can stay open after its repair merged and its manifest group was removed. Triage it before any
plan:

1. Confirm the manifest no longer contains the exact node ID on the default branch. Use a
   fixed-string search, and keep the parameter suffix of a parameterized node ID in the pattern.
2. Pickaxe the exact node ID through the manifest history to find the repair commit and its pull
   request. Read the repair diff: the fixture change and the manifest removal are in the same or
   adjacent commits.
3. Prove the exact node passed hosted. For a nightly-selected module, read the JUnit XML artifact of
   a recent run at the default-branch commit and find the testcase for the exact node; it must
   exist with no failure, error, or skipped child. For an affected-node or pull-request run, read
   the job log's machine record and require the node in its `passed` list with empty `failed` and
   `skipped` lists. A green job or workflow conclusion alone is not exact-node proof, because
   selection can deselect or skip the node.
4. Do not let a local failure from an environment-specific prerequisite guard reopen the issue.
   Read the guard: a hard setup failure for a missing machine-specific test root or an unavailable
   shared-mount ACL is a host boundary, not a repair failure. Use the hosted exact-node result for
   the verdict.
5. When the issue exchange contract accepts a moot-candidate verdict, record it with the repair
   commit, the manifest-removal evidence, and the exact-node hosted pass link. Publish no plan or
   review carrier. The remaining bookkeeping, such as posting the run link and closing the issue,
   is not plan work.

### 5. Establish provenance before disposing of failures

A failing test is not “someone else's branch” merely because its source file is untracked. Inspect
the test, build wiring, generated registrations, and configuration separately. An untracked test
whose `CMakeLists.txt` entry is a modified local line is current-tree WIP and can affect the real
build. A correct scope conclusion supported by a false provenance claim is still a planning defect.

Use `git cat-file -e HEAD:<path>` for tracked-at-HEAD status, `git status --short <paths>` for `??`
versus `M`, and `git show HEAD:<wiring>` to compare committed wiring. Then either include the failure,
exclude the WIP from the deliverable without discarding it, or route a real pre-existing defect to a
separate issue with evidence.

### 6. Reframe shipped work as a forward-looking plan

Do not submit a retrospective list of what already happened. Plan remaining actions with named
actors and gates, for example:

1. Re-verify the immutable base and every criterion.
2. Correct documentation, ADR/index attribution, stale issue language, or missing tests.
3. Run the scoped and repository-required checks.
4. Publish evidence and close or update the issue only after gates pass.

Use the authorized validation path, including delegation where the host requires it. A future reviewer check is planned work rather than passing evidence. Emit the complete artifact
from the evidence available at the deadline. If a long job is pending, mark that row pending and
provide the rest; an empty placeholder is not a plan.

### 7. Preserve repository and PR boundaries

A change in `../OtherRepo/` requires a branch and PR in that repository. A local build of the sibling
does not prove its hosted CI; use `gh pr checks --repo <user>/<other> <pr>`. Keep red local WIP out
of a closeout/docs commit, run the labels that cover the deliverable, and route unrelated defects
without claiming they are green.

### 8. Final consistency audit

Immediately before publishing, re-fetch and re-run the cheap checks because another PR may have
merged during planning. Reconcile all counts, paths, SHAs, issue/PR states, and test totals. Ensure
every “already shipped,” “unrelated,” and “CI passes” statement names its precise evidence boundary.
If code comments attribute work to an ADR, open the ADR itself; comments are not provenance proof.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Trust the issue snapshot | Planned against cited paths and counts | Later merges had moved or completed the work | Measure current disk and `origin/main` first |
| Search only commit history | Concluded no fix existed from `git log` | Uncommitted sibling-worktree changes were invisible | Inventory worktrees and status |
| Trust the issue-number PR search alone | `--search '<issue> in:body'` found no PR, so a plan cycle started for an already-fixed behavior | The merged fix PR's body never referenced the issue; its subject carried the reference | Follow with a pickaxe search on the cited symbol: `git log -S '<symbol>' -- <cited/path>` |
| Submit a status note | Listed what had already shipped | It contained no actor-owned future steps or gates | Reframe as verification-and-closeout |
| Emit a placeholder | Withheld the plan while a background test ran | The required artifact was empty at handoff | Publish complete known evidence and mark the one pending gate |
| Dismiss red tests by assumption | Called an untracked test foreign WIP | Modified committed wiring made it part of the current build | Prove source and wiring provenance independently |
| Bundle sibling-repository work | Edited `../OtherRepo/` from the current PR | A branch cannot deliver changes to another repository | Create a separate PR and verify its hosted checks |
| Repeat remembered counts | Different sections used different totals | Reviewers could not tell which snapshot was authoritative | Measure once and reconcile everywhere |
| Re-run a dispatched task from its snapshot prompt | Started the task again after an earlier run had completed it and posted the report | The prompt described stale state, and no run compared the latest report with live state before acting | Bind live state and the latest report first; when they already satisfy the criteria, verify, record the verdict, and add no new report |
| Stop the plan because the open pull request already holds the change | The issue still cited the defect and carried an early planning label, so a duplicate one-line fix looked likely; stopping would also have left the prior review conditions unbound | An open pull request delivers only its diff, not the planning artifact; the prior plan named a test baseline that later measurement did not reproduce | Separate the deliverables: mark the implementation complete, re-bind every retained review condition at the current tip with a measured baseline, and plan only the residual work |
| Mark a row `retained` while a retired decision option is still live in it | A row was placed in the retained group because most of its requirements still applied | The owner decision retired a decision option, and that row still offered the option, so the row blocked the requirement | Test retired options separately from retained requirements, and mark each row that still carries a retired option as blocking |
| Plan a quarantined-test restoration from the issue's node list | The issue cited skipped test nodes and a manifest exception, so a plan cycle started | A prior repair pull request had already fixed the fixture and removed the exact manifest group | Pickaxe the exact node ID through the exception manifest and check current membership before planning |
| Treat a green job conclusion as exact-node proof | Read the successful workflow conclusion as evidence that the restored node passed | Affected-node selection can deselect or skip the node; the conclusion covers only the selected set | Find the exact node in the JUnit testcase or the machine record `passed` list |
| Reopen a restored test from a local setup error | A local run failed in fixture setup on the development host | The host lacked a machine-specific prerequisite or shared-mount ACL; the guard was a hard setup failure, not a test defect, and the hosted run passed the node | Read the guard type and use hosted exact-node evidence for the verdict |

## Results & Parameters

| Decision | Required evidence |
| --- | --- |
| Work is merged | Immutable `origin/main` SHA plus source/behavior check |
| Fix landed without an issue reference | Pickaxe commit (`git log -S`) whose diff implements the behavior, plus its tests covering the issue's evidence paths |
| Work is local only | Worktree path, branch, and `git status --short` |
| Migration is complete | Destination present, source absent, residual-symbol search, build/tests |
| Failure is unrelated | HEAD/local provenance plus a separately routed owner/issue |
| Cross-repo CI is green | `gh pr checks` in that repository |
| Count is authoritative | One runnable command and one recorded result reused throughout |
| Re-dispatched task is already complete | Live head/base/label/check state plus the latest prior report that matches it; deliver no new report |
| Implementation already delivered by an open pull request | The pull request diff equals the whole requested change, plus live head, base, merge state, and gate label; the planning artifact is still owed |
| Quarantined restoration already repaired | Exact node ID absent from the current exception manifest, removed by a repair commit whose diff fixes the fixture, plus the repair pull request |
| Exact node passed hosted | JUnit testcase for the node with no failure, error, or skipped child, or the CI machine record `passed` list names the node with empty `failed` and `skipped` |
| Local setup error is environmental | The failing guard is a hard setup failure for a host prerequisite, and hosted exact-node evidence passes |
| Closeout is ready | All mapped criteria and repository-required checks pass |

## Verified On

- 2026-06-19 through the 2026-07 amendments: provenance, worktree, and extraction-premise
  investigations were exercised locally (`verified-local`).
- 2026-10-31 amendment: the pickaxe fallback for a merged fix whose PR body lacks the issue
  reference, and the fixed-elsewhere closeout disposition, were exercised on a live claim decision
  (`verified-local`).
- 2026-10-31 amendment: the re-dispatched-task check was exercised on a live rebase task whose
  prior run had already completed it, including its report write (`verified-local`).
- 2026-11-07 amendment: the separation of a planning artifact from an implementation already held by
  an open pull request was exercised on a planning dispatch whose issue premise was still true, with
  read-only verification of the pull-request diff and live merge state (`verified-local`).
- 2026-11-07 amendment: the blocked-row classification for a retired decision option was exercised
  in a read-only plan review; the finding and the corrected classification were recorded, and the
  implementation stayed out of scope (`verified-local`).
- 2026-12-29 amendment: the quarantine-restoration check, the exact-node hosted evidence branch, and
  the moot-candidate disposition were exercised on a five-issue plan-and-review batch. Three issues
  were already repaired with exact-node hosted evidence and produced no plan carrier; two live
  issues reproduced and published a one-round GO (`verified-local`).
- Individual case outcomes and limitations are indexed in
  [the notes](./planning-check-already-shipped-before-planning.notes.md).

## Companions

- [Case notes](./planning-check-already-shipped-before-planning.notes.md)
- [Version history and exact superseded snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/planning-check-already-shipped-before-planning.history)
