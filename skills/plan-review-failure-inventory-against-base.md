---
name: plan-review-failure-inventory-against-base
description: "Verify a verification-and-closeout plan's failure residue and routed out-of-scope failure list against the base revision it binds. Use when the plan derives remaining or routed failures from a set diff between two hosted runs, when a routed failure may already be fixed by a merge that is an ancestor of the base, when the newest hosted run head lags the base, or when a stated failure count disagrees with its enumerated list."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - issue-plan
  - failure-set
  - baseline-diff
  - routed-anomalies
  - hosted-runs
  - stale-evidence
  - verification-closeout
---

# Plan Review: Verify the Failure Inventory Against the Bound Base

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Confirm that a verification-and-closeout plan's failure residue and routed-anomaly list match the base revision that the plan binds before acceptance. |
| **Outcome** | Successful. One plan review found the plan's residue count and routed inventory stale at the bound base, issued one required evidence finding, and the corrected plan reached GO. |

## When to Use

- A plan routes out-of-scope test failures as "not fixed here" from a set diff between two hosted runs.
- A plan states that N failures remain RED because of causes outside the issue for an affected module.
- The plan binds a base commit, and the newest hosted run head is older than that base.
- A routed failure names a test whose source or subject may have been fixed by a merge after the blamed change.
- A failure count ("four more new failures") appears beside an enumerated list.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the base and the blamed window.
git fetch origin <default-branch>
git rev-parse origin/<default-branch>                          # compare with the plan's bound base
git merge-base --is-ancestor <blamed-change> <base>            # exit 0 = the change is in the base
git log --oneline <older-run-head>..<newer-run-head>           # commits in the diff window

# 2. Pull exact failed-node sets from one hosted job log.
gh api repos/<owner>/<repo>/actions/jobs/<job-id>/logs > job.log
grep 'FAILED' job.log | grep -oE 'FAILED [^ ]+' | sort -u > failed-new.txt
comm -13 failed-old.txt failed-new.txt                         # failures that are new in the window

# 3. Test each routed item and the residue claim against the base itself.
git log --oneline -S '<symbol>' -- <test-or-subject-path>      # locating and aligning commits
git merge-base --is-ancestor <fix-commit> <base>               # exit 0 = fixed at the base
git worktree add --detach <scratch-wt> <base>
cd <scratch-wt> && <project-test-command> <affected-module>    # failed node list for the residue claim
git worktree remove --force <scratch-wt>
```

### Suggested Approach

1. **Bind the base and the failure window.** Record the base commit that the plan binds. List the hosted runs that the plan cites and find the newest hosted run on the default branch yourself. That run head can be an ancestor of the base and several commits behind it. Check `git log --oneline <run-head>..<base>` and read the newest run's failed set too.
2. **Diff exact node sets, not counts.** Fetch each cited run's job log, extract the `FAILED <node>` lines, sort them, and use `comm` to get the new and resolved sets. Do not use the "N failed" summary line. A failure that enters between the newer run and the base does not appear in the plan's window diff.
3. **Attribute a failure only to a surface that changed.** If the diff window has more than one commit, the window cannot pin every new failure to one blamed change. For each new failure, find the window commit that touched the failing test or its subject (`git show --stat <commit>`, `git log -S '<symbol>' -- <path>`). Report window-level attribution when commit-level evidence is absent.
4. **Check each routed item against the base.** A later merged commit may already fix a routed failure. When the fix or alignment commit is an ancestor of the base, the item is closed at the base: remove it or mark it fixed. A failure in the newest run whose head is an ancestor of the base still exists at the base unless a later commit fixes it.
5. **Run the full affected module at the base in a detached worktree.** Compare the failed node list with the plan's named residue items and routed items. Each difference is an evidence finding: an omitted failure, a routed item that no longer fails, or a wrong residue count. Remove the worktree after the run.
6. **Reconcile counts with enumerations.** When a numeral ("four more failures") disagrees with the list beside it or with the measured set, report the inconsistency with the exact command and output.
7. **Separate the evidence finding from the diff and gates.** A wrong residue or routing statement does not fail a verified diff or gate, but a plan that seals its evidence must still correct it. Use a minor required finding when the plan's purpose is verification and closeout and the wrong inventory would propagate into the delivery record and the sealed plan.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Trusted the plan's cited hosted runs | Used the two runs named in the plan as the complete evidence | The newest run on the default branch had a later head and a larger failure set; one out-of-scope failure was absent from the plan's list | List the newest hosted run yourself; its head can be an ancestor of the base with failures that still exist at the base |
| Diffed pre-blame to post-blame only | Treated every new failure in the window as owned by the one blamed merge | The window held several commits; one new failure class matched a later commit that touched the exact code under test | Check the window commit list and per-commit changed files before attributing a failure to one change |
| Trusted the plan's residue count | Accepted "two failures remain RED" from the plan text | The affected-module run at the base showed one more out-of-scope failure than the plan named | Run the affected module at the bound base in a detached worktree and compare exact node IDs |
| Routed a failure as open without checking the base | Kept a routed anomaly that an intervening alignment commit had already resolved | The fixing commit was an ancestor of the base and the test no longer failed in the newest run | Check `git merge-base --is-ancestor <fix> <base>` for each routed item |
| Accepted a count that contradicted its list | Read "four more new failures" and the five names beside it as equivalent | The numeral and the enumerated list disagreed; the measured set diff showed five out-of-scope failures | Reconcile every stated count with its enumerated list and the measured set |

## Results & Parameters

| Parameter | Rule |
| ------------ | ------ |
| Failure evidence | Exact `FAILED <node>` set from the specific job log through the jobs log API; compare sets with `comm`, not counts |
| Blamed-window check | `git log --oneline <older-head>..<newer-head>`; attribute only when a window commit touched the failing surface |
| Routed-item check | `git merge-base --is-ancestor <fix-commit> <base>`; absence from the newest run is a second signal |
| Residue ground truth | Full affected-module test run in a detached worktree at the bound base; failed node list compared with the plan's named items |
| Count consistency | Every "N failures" or "N more" numeral must equal the enumerated list and the measured set |
| Finding severity | Evidence-accuracy error in residue or routing prose: minor, required when the plan seals its evidence; the diff and gates remain assessed on their own evidence |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal CI-gated repository | One independent plan review of a verification-and-closeout plan; the single diff and four-node gate verified, one evidence finding raised in round 1, and the corrected plan reached GO in round 2 | Local module run at the bound base, hosted job-log set diff, ancestry checks; see [notes](./plan-review-failure-inventory-against-base.notes.md) |

## References

- [local-failure-set-baseline-diff](local-failure-set-baseline-diff.md) — developer-side head-versus-base failure-set comparison.
- [stale-plan-already-resolved](stale-plan-already-resolved.md) — verify a captured premise against the current default branch before implementing.
- [ci-failure-triage-and-diagnosis](ci-failure-triage-and-diagnosis.md) — hosted run-log retrieval and fix-ancestry checks.
- [planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md) — planning-side already-shipped and routing boundary rules.
- [testing-stale-assertions-after-config-channel-migration](testing-stale-assertions-after-config-channel-migration.md) — stale test-assertion triage.
