---
name: issue-review-red-nightly-tier-adjudication
description: "Adjudicate an issue-plan review when the most recent scheduled nightly run is red while the required pull-request gate is green. Use when a closeout plan says a red-main defect is already repaired at the base and only issue closure remains, when every failing nightly job or test module belongs to a nightly-only tier or scheduled-only profile, when a new nightly failure class appears that earlier runs did not have, or when the nightly head is an ancestor of the review base."
category: ci-cd
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - closeout
  - nightly
  - nightly-tier
  - test-tier
  - required-gate
  - red-main
  - residual-risk
  - scope-fidelity
  - review-verdict
  - stale-merge
  - ci-evidence
---

# Issue Review: Adjudicate a Red Nightly Against a Green Required Gate

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a red scheduled nightly run changes the review verdict for a closeout plan whose required pull-request gate is green at the base, and record out-of-tier redness honestly. |
| **Outcome** | Operational. Independent review re-derived the base evidence, classified every failing nightly unit through the test-tier inventory, compared failure classes across runs, and kept the verdict bound to the issue scope while reporting a new out-of-tier failure class as residual risk. |

A closeout plan for a red-main issue says that a merged repair satisfies the issue and only an
authorized closeout step remains. The required push run is green at the base. The most recent
scheduled nightly run is red. The reviewer must decide whether that red refutes the plan, is
background noise, or shows a second defect that the issue does not name. The tier classification
separates these cases.

## When to Use

- You review an issue plan that says an already-merged repair satisfies a red-main issue and only
  an authorized closeout step remains.
- The required pull-request or push gate passed at the review base, and the most recent scheduled
  (nightly) run failed.
- Every failing nightly job or test module is nightly-tier or scheduled-profile only.
- A nightly failure class appears that earlier nightly runs before the defect window did not show.
- The nightly head commit is an ancestor of the review base and therefore predates it.
- You must decide whether the out-of-tier redness is a finding against the plan, a residual risk,
  or a blocker.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the base and date the scheduled run against it.
git fetch origin <default-branch> && git rev-parse origin/<default-branch>
gh api "repos/<owner>/<repo>/actions/workflows/<nightly-workflow-id>/runs?per_page=5" \
  --jq '.workflow_runs[] | {id, head_sha, created_at, conclusion}'
git merge-base --is-ancestor <nightly-head> <review-base> && echo "nightly head predates base"

# 2. List the failing nightly jobs and classify each failing test module through the tier inventory.
gh api "repos/<owner>/<repo>/actions/runs/<run-id>/jobs?per_page=100" \
  --jq '.jobs[] | select(.conclusion != "success" and .conclusion != "skipped") | .name'
grep -n '<failing-module>' <tier-inventory>   # pr_modules, nightly_modules, or non-tier family

# 3. Extract failure classes from failed job logs of the latest run and an earlier run.
gh run view --repo <owner>/<repo> --job <latest-nightly-job-id> --log-failed \
  | grep -E '^(FAILED|ERROR) tests/'
gh run view --repo <owner>/<repo> --job <earlier-nightly-job-id> --log-failed \
  | grep -E '^(FAILED|ERROR) tests/'

# 4. Re-run one node of the new failure class at the base in a disposable worktree.
git worktree add --detach <scratch-path> <review-base>
```

### Suggested Approach

1. **Bind the review base and verify the required gate first.** Re-fetch the default branch and
   confirm the review base commit. Re-read the hosted push or pull-request run that binds the
   base: its head SHA, its conclusion, and the required jobs named by the issue. A green run at
   the exact base is the primary evidence for the closeout claim. Do not accept a run for another
   commit as base evidence.
2. **Classify every failing scheduled-run unit by tier.** Read the repository test-tier inventory.
   For each failing test module, record whether the inventory lists it for the pull-request tier
   or the nightly tier. A module that only the nightly tier selects never runs on the required
   pull-request gate, so its failure cannot refute a claim that the required gate is green. Do
   the same for failing jobs: a scheduled-only database or integration profile that push runs
   skip by path filter is not a required push gate. State the tier of each failing module and
   job in the review evidence.
3. **Date the scheduled run against the base with ancestry.** A nightly run often executes before
   the base commit lands, so its head SHA is an ancestor of the base. Such a run cannot prove
   the nightly tier is green at the base, and its failures are not yet base failures. Use it only
   to classify failure classes and their first appearance. Re-run one node of a suspect class in
   a disposable worktree at the base to establish whether it persists there.
4. **Compare failure classes across consecutive runs.** List the failed and errored classes from
   runs before the defect window and from the run that includes the repair. A class present for
   weeks before the window, such as host-permission, runtime-identity, or lifecycle failures, is
   pre-existing background redness. A class whose occurrence moves from zero before the window to
   positive in the post-repair run is a probable second casualty of the same merge or stale-merge
   window. Count per class; a total job count hides a new class behind an unchanged total.
5. **Keep the verdict bound to the issue scope, and report what you saw.** A plan that claims
   only what the issue requires stays correct when unrelated nightly-tier work is red. Do not
   raise a finding against the plan for a surface that the issue does not require and the plan
   does not claim; a finding needs a requirement basis. Do not hide the observation either.
   Record the out-of-scope failure class in the visible review residual-risk section with run
   identifiers, tier classification, failure counts, and the local reproduction result. Leave
   issue creation and closure to the authorized actor, because the review boundary permits no
   other issue writes.
6. **Re-derive the rest of the plan's claims at the base.** Verify the forge merge record for the
   repair, its ancestry to the base, the exact diff bytes, the empty log range on the identity
   files, the required jobs of the base run, and a local re-execution of the cited test node and
   module. Report only evidence that the reviewer re-derived or ran.

### Decision table

| Situation | Verdict effect | Review disposition |
| --- | --- | --- |
| Required gate green at base; all nightly failures in nightly-tier modules or scheduled-only profile jobs | No effect | GO; record the tier classification and the red run in residual risk |
| Nightly failure class was already present before the defect window | No effect | State it as pre-existing background redness |
| New nightly failure class appears in the same merge window, absent before it | No effect on the issue's stated requirements | Residual risk with run evidence and local reproduction; do not expand plan scope |
| A required-tier module fails at the base, or the base push run is red | Blocks the closeout claim | NO-GO with a required finding |
| Nightly head is an ancestor of the base | No evidence about the base | Never claim nightly green or red at the base; name the ancestry |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Read a red nightly conclusion as a failed closeout | Treated the latest nightly failure as proof the required gate was still red | Every failing module was nightly-tier and the scheduled-only database profile does not run on pushes; the required gate was green at the base | Classify failing modules and jobs through the tier inventory before you judge the gate claim |
| Dismissed all nightly red as out of scope without reading the failure list | Saw the tier classification and stopped reading logs | A failure class appeared in the post-repair nightly run that earlier runs did not have | Compare failure classes across runs; report a new out-of-scope class as residual risk |
| Reported the nightly head as the base state | Treated the scheduled run as evidence about the review base | The nightly head is an ancestor of the base; it ran before the base existed | Prove ancestry; an older nightly says nothing about the base |
| Raised a required finding on the plan for out-of-tier redness | Asked the plan to cover the nightly-tier failure | The issue never required that surface and the plan never claimed it; the finding has no requirement basis | Keep the verdict bound to scope and use the residual-risk section for new observations |
| Created a follow-up issue during the review | Filed the new failure class from the review session | The review boundary permits no other issue writes; closure and follow-up creation belong to the authorized actor | Report the class and its evidence; let the closing actor file it |

## Results & Parameters

### Configuration

```yaml
# Tier inventory shape this rule reads (names vary by repository):
version: 1
pr_modules:
  - tests/test_<required>.py
nightly_modules:
  - tests/test_<scheduled-only>.py
```

### Expected Output

- A review evidence block: review base SHA, base push-run ID with its head SHA and required job
  conclusions, nightly run ID with its head SHA and ancestry result, and a tier classification
  per failing module and job.
- A per-class comparison between a pre-window nightly and the latest nightly, with a persistence
  check at the base for any new class.
- A verdict that matches the issue scope, with out-of-tier observations in residual risk and no
  extra findings or issue writes.

## Verified On

| Project | Context | Details |
| ---------- | ---------------- | --------------- |
| A Python repository with a tiered test inventory and a nightly-only database profile | One independent issue-plan review round 1 (2026-12) | The base push run was green with the required jobs passing; the latest nightly was red only in nightly-tier modules and scheduled-only database shards, and its head was an ancestor of the base. Local re-execution at the base confirmed a new out-of-tier error class absent from pre-window nightlies. The class went into the review residual-risk section; the verdict stayed GO and created no issue. See [notes](./issue-review-red-nightly-tier-adjudication.notes.md). |

## References

- [ci-test-partition-new-modules](./ci-test-partition-new-modules.md) — the tier partition inventory and the fix-side triage when a larger profile fails tests the pull-request profile passed.
- [ci-release-gate-stricter-than-branch-green-not-transferable](./ci-release-gate-stricter-than-branch-green-not-transferable.md) — the opposite direction: a green result on one path does not transfer to a stricter path.
- [pr-ci-failure-triage-preexisting-vs-introduced](./pr-ci-failure-triage-preexisting-vs-introduced.md) — classifying red checks as pre-existing, introduced, or environmental.
- [stale-plan-already-resolved](./stale-plan-already-resolved.md) — verifying and closing an issue whose defect is already repaired on the default branch.
