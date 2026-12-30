---
name: post-merge-ci-failure-attribution
description: "Attribute default-branch check failures at a merge commit before treating them as caused by that merge. Use when a merged pull request shows red checks on the default branch at its merge commit, when an aggregate gate fails while it names an unrelated upstream job as the cause, when one merge commit carries disagreeing runs from more than one lane (for example a push event on the default branch and a pull_request event from a promotion lane at the same SHA), when a default-branch job fails in a setup, install, or tool-fetch step before its check runs, or when a completion report must decide between a delivered and a blocked disposition after the merge."
category: ci-cd
date: 2026-10-26
version: "1.1.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags:
  - post-merge
  - merge-commit
  - check-runs
  - preexisting
  - attribution
  - cascade-gate
  - parent-commit
  - job-set-diff
  - disposition
  - default-branch
  - same-sha-twin-lane
  - run-event
  - head-branch
  - setup-failure
  - transient
  - rerun
  - tool-install
---

# Post-Merge CI Failure Attribution

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-26 |
| **Objective** | Decide whether default-branch check failures at a merge commit were caused by that merge or already existed on the parent, before a lane changes its final disposition or starts out-of-scope repair work. |
| **Outcome** | Successful — one resumed lane showed red checks at its merge commit; a parent-commit job-set comparison proved the identical failing set pre-dated the merge, the current default-branch head was green, and the delivered disposition stood with zero mutations. A second case verified the lane-identity precondition: one merge commit carried a green push-event default-branch run and a red pull_request-event promotion-lane run at the same SHA, and only the push lane was evidence about the merge. A third case classified a pre-work setup failure at a merge commit as transient infrastructure, verified the pinned tool asset locally, and cleared it by rerunning only the failed jobs on the default-branch run. |

A merge commit inherits the health of its parent. A fast-moving default branch can be broken by
unrelated merges at the moment a change lands. Red checks at the merge commit are a trigger for
attribution, not evidence of cause. The correct comparison is the merge commit against its own
parent on the default branch, not against an old pull-request run or against the current head.

This skill complements pre-merge pull-request check triage: that workflow applies while a branch
can still be fixed, rebased, or rerun. After a squash or merge commit lands, those levers are gone
for the pull-request branch; the question that remains is attribution and disposition, not repair
of the branch. The default-branch push run at that commit can still be rerun for a proven transient
setup failure, as described below.

## When to Use

- The pull request merged, and the default-branch run at the merge commit shows failures.
- A completion report must choose between a delivered and a blocked disposition.
- An aggregate or required gate fails, and its message names a different upstream job as the cause.
- The branch is deleted or superseded, so pull-request-side reruns are no longer possible.
- Several unrelated merges landed in the same window, so other lanes can own the breakage.
- One commit carries disagreeing runs of the same workflow, for example a push-event run on the
  default branch and a pull_request-event run from a promotion lane whose head is the same SHA.
- A default-branch job fails in a setup, install, or tool-fetch step before its check runs, and
  the script prints its own setup-failure category token.
- A plan or governing instruction limits scope, so repairing the default branch is out of scope.

## Verified Workflow

### Quick Reference

```bash
# Latest conclusion per job name at the merge commit
gh api "repos/OWNER/REPO/commits/MERGE_SHA/check-runs?per_page=100" \
  --jq '[.check_runs[] | {name, conclusion, started_at}]
        | group_by(.name) | map(max_by(.started_at))
        | map(select(.conclusion == "failure")) | .[].name' | sort > /tmp/merge-failing.txt

# The same set at the parent commit on the default branch
gh api "repos/OWNER/REPO/commits/PARENT_SHA/check-runs?per_page=100" \
  --jq '[.check_runs[] | {name, conclusion, started_at}]
        | group_by(.name) | map(max_by(.started_at))
        | map(select(.conclusion == "failure")) | .[].name' | sort > /tmp/parent-failing.txt

diff /tmp/parent-failing.txt /tmp/merge-failing.txt

# Confirm the merge is an ancestor of the current default-branch head
gh api repos/OWNER/REPO/compare/MERGE_SHA...main --jq '.status'

# Lane identity for every workflow run at the merge commit
gh api "repos/OWNER/REPO/actions/runs?head_sha=MERGE_SHA&per_page=100" \
  --jq '.workflow_runs[] | {name, event, head_branch, conclusion}'

# Classify a failing job before the job-name diff: read the failing step and
# the script's own failure category from the job log.
gh api repos/OWNER/REPO/actions/jobs/JOB_ID \
  --jq '{name, conclusion, steps: [.steps[] | select(.conclusion == "failure") | .name]}'
gh run view --job JOB_ID --repo OWNER/REPO --log 2>&1 \
  | grep -E 'setup-failed|install-failed|scan-failed'

# Reproduce the script's pinned tool fetch, digest check, and extraction
# locally; rerun only the failed jobs when the asset is sound.
gh run rerun RUN_ID --repo OWNER/REPO --failed
```

An empty diff of the failing job-name sets means the failures pre-date the merge: classify them
pre-existing. `compare` reporting the head ahead of the merge commit confirms ancestry. The lane
listing assigns every run to its lane: keep the push-event runs on the default branch for the
attribution comparison. Runs with a pull_request event or another head branch belong to their own
lanes — for example a promotion pull request whose head is the merge SHA — and their conclusions
are that lane's evidence, not the merge's.

A failing job whose failure is in a setup, install, or tool-fetch step, before the check runs, is a
setup failure. The script can print its own failure category (for example `setup-failed`) and exit
nonzero with no check output. The parent-pair job-name diff alone then says "possibly introduced",
because the parent attempt passed. Read the failing step name and the category token first. Verify
that the pinned tool asset fetches, matches its digest, and extracts locally, then rerun the failed
jobs on the default-branch push run with `gh run rerun <run-id> --failed`.

### Suggested Approach

1. **Bind observations to exact commits.** Use the merge commit SHA, its parent SHA on the default
   branch, and the current head SHA. A squash merge makes the first parent the correct comparison
   base.
2. **Establish lane identity before any comparison.** One commit can carry runs from more than one
   lane: a push event on the default branch, or a pull_request event from a promotion or lane
   branch whose head is the same SHA. Record the event and the head branch of every run and
   compare only runs from the same lane. The default-branch attribution uses push-event runs on
   the default branch; a pull_request-event run at the merge SHA belongs to its own lane, and its
   failures are that lane's evidence, not the merge's. An unfiltered latest-per-name listing can
   select a failing foreign-lane attempt over a green push-lane attempt and misclassify the merge
   as introduced.
3. **Dedupe by job name first.** Each commit can carry several attempts of each check. Keep the
   latest attempt per name before any comparison.
4. **Compare failing job-name sets between merge commit and parent.** The same failing set at both
   commits is pre-existing breakage: everything except the merged change is controlled. Do not
   compare against the current head for this step; newer unrelated merges change the set.
5. **Classify a pre-work setup failure before the job-name diff decides introduced.** Read the
   failing job's step list and its log. When the failure is in a setup, install, or tool-fetch
   step, the job did not evaluate the merged change. The script can print its own category token
   (for example `setup-failed`) and exit nonzero with no scan output. Verify the pinned tool
   asset locally: fetch it, check its digest, and extract it. When the asset is sound, rerun only
   the failed jobs on the default-branch push run. A rerun is available on that run after the
   pull request merges; it is recovery for a proven transient, not a substitute for attribution
   when a check ran and reported defects.
6. **Read cascade messages before counting gates.** An aggregate or required gate that fails with a
   message such as "required job did not succeed: \<job\>" reports the named upstream job as the
   cause. Judge the named job, not the gate. When the same named job fails at the parent, the gate
   failure is also inherited.
7. **When job-name sets differ, compare failing node identities in the logs.** Shard planners can
   give one flaky test a different shard number in each run, so the shard-name set moves while the
   root stays the same. Fetch failed-node lines per job and compare the test identifiers.
8. **Corroborate with the current head and later history.** Ancestry of the merge under a green
   current head, plus later unrelated commits that repair the same failing signatures, confirms the
   breakage was foreign-owned and already absorbed.
9. **Resolve by classification:**
   - Pre-existing: the delivered disposition stands. Record the attribution evidence in the report.
     Do not repair the default branch from a narrow-scoped lane, do not rerun full suites for
     attribution, and do not report blocked.
   - Foreign-lane: a red run at the merge SHA with a pull_request event or a non-default head
     branch belongs to its lane, not to the merge. Attribute it to that lane's owning process and
     judge the merge only on the default-branch push-event runs.
   - Transient setup failure: a job that failed in a setup, install, or tool-fetch step before its
     check ran is infrastructure, not introduced breakage and not a check finding. Record the
     failing step, the script category token, the local asset check, and the rerun conclusion.
   - Introduced or uncertain after the node-identity comparison: report the delta with its evidence
     and escalate to the process that owns the default branch. A merged change that breaks the
     default branch needs a reviewed fix or revert decision, not a silent pass.

If the check-runs API is unavailable, report the attribution limit and keep the disposition
provisional. Do not claim pre-existing on the color of one rollup.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | -------------- | ---------------- |
| Single-rollup judgment | Reading the red rollup at the merge commit as evidence the merge broke the branch | A squash or merge commit inherits the parent state; unrelated merges can break the same jobs earlier | Attribution needs the parent-commit comparison; one commit proves nothing |
| Shard-name diff | Treating a different failing shard number as a different failure | The planner can give one flaky node a different shard each run | Compare job names first, then failing node identities in logs |
| Blanket rerun | Re-running the full suite at the merge commit to reach green | Pre-existing failures repeat; the rerun spends CI capacity and cannot change attribution | Reruns do not attribute; the parent diff does |
| Unfiltered same-commit rollup | Reading the red run at the merge commit without checking each run's event and head branch | The same SHA carried a green push-event default-branch run and a red pull_request-event promotion-lane run of the same workflow; the unfiltered latest-per-name listing selected the failing foreign-lane attempt | Establish lane identity (event plus head branch) before the parent comparison; a pull_request lane at the merge SHA belongs to its own process, and only push-event runs on the default branch are evidence about the merge |
| In-lane main repair | Fixing the broken default branch from the same narrow-scoped lane | The scope rules forbid adopting adjacent work; the repair belongs to the owning process | Report the classification; escalate introduced breakage; stay in scope |
| Parent-diff-only attribution of a setup failure | Read the parent-versus-merge job-name difference (parent green, merge red) and prepared to classify the merge as introduced | The failing job never ran its check: the script could not fetch its pinned tool archive during setup and exited with its own `setup-failed` category. The fetch, digest check, and extraction succeeded when replayed locally. | Read the failing step name and the script's own failure category before the job-name diff decides introduced. A pre-work setup failure is transient infrastructure. |

## Results & Parameters

Classification outcomes:

| Evidence | Classification | Action |
| -------- | -------------- | ------ |
| Failing job-name sets identical at merge commit and parent | Pre-existing | Keep delivered disposition; record evidence |
| Aggregate gate fails at both commits naming the same upstream job | Pre-existing cascade | Judge the named job, not the gate |
| Merge is an ancestor of a green current head; later unrelated commits fixed the same signatures | Corroborated foreign breakage | Note as confirmation, not as the primary proof |
| Job-name sets differ; the same test identifiers fail in the logs of both | Same flaky root | Pre-existing or flaky; not introduced |
| Job fails in a setup, install, or tool-fetch step before its check runs, and the script prints a pre-work failure category; the parent attempt passed | Transient setup failure, not introduced | Verify the pinned tool asset locally (fetch, digest, extract), rerun only the failed jobs on the default-branch run, then record the new conclusion |
| Job-name sets differ; new failing identifiers exist only after the merge | Possibly introduced | Report the delta and escalate to the owner of the default branch |
| Red run at the merge commit has a pull_request event or a non-default head branch while the push-event default-branch run is green | Foreign-lane failure, not the merge's | Attribute to that lane's owning process; judge the merge on push-event runs only |

Evidence to record in the completion report: merge commit SHA, parent SHA, the two deduped failing
job-name sets or their diff, each cascade message read, ancestry status, and the current head state.
For a setup-failure rerun, also record the failing step name, the script's failure category token,
the local asset check result, and the rerun conclusion.

## Evidence Boundary

The decision method was exercised on one active default branch with a sharded matrix and an
aggregate required gate: the merge commit and its parent carried the identical failing job set,
the gate message named an unrelated upstream job at both commits, ancestry held under a green
current head, and later unrelated commits repaired the same signatures. The lane-identity
precondition was exercised on one merge commit that carried two disagreeing runs of one workflow:
a push-event default-branch run and a pull_request-event promotion-lane run at the same SHA. The
setup-failure branch was exercised on one merge commit whose default-branch push run failed a
tool-fetch step in a security scan before the scan ran; the script printed its own setup-failure
category, the pinned asset fetched and matched its digest when replayed locally, and a rerun of
only the failed jobs concluded success.
Commit topology, planner behavior, lane structure, and gate wording are repository-specific;
re-read the live runs before each use.
Supporting session detail is in
[post-merge-ci-failure-attribution.notes.md](post-merge-ci-failure-attribution.notes.md).
