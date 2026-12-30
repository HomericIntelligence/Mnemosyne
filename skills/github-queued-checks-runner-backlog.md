---
name: github-queued-checks-runner-backlog
description: "Tell a shared CI runner backlog from a broken pull request when every required check stays QUEUED. Use when a pull request's check rollup is entirely queued with no conclusions, especially after an outage or on a resumed turn, and you must decide whether to wait, rerun, or change the branch."
category: ci-cd
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [github-actions, queued-checks, runner-backlog, pull-request-triage, outage-recovery, resume, external-blocker, merge-state, status-check-rollup]
---

# GitHub Queued Checks: Shared Runner Backlog, Not a PR Defect

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Classify an all-queued check rollup as a shared runner backlog, and report the exact blocker without branch changes. |
| **Outcome** | Operational. On a post-outage resume, a pull request whose workflows had been `QUEUED` for 5.5 hours was traced to a repository-wide runner backlog by sibling runs. No branch change was made, and the pull request merged at the same head when the queue drained. |

## When to Use

- `gh pr view` shows `mergeable: MERGEABLE` and every `statusCheckRollup` entry is `QUEUED` with an empty `conclusion`.
- A resumed turn after an outage or a model-availability stop asks for the next concrete result or the exact blocker, and an open pull request is the remaining item.
- The check rollup is `BLOCKED` while all required checks are queued and no review is requested.
- You must decide between waiting, rerunning workflows, cancelling runs, and changing the branch.
- Do not use this entry when a check ran and failed. Use [ci-failure-triage-and-diagnosis](ci-failure-triage-and-diagnosis.md) for checks with a conclusion.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the live rollup. QUEUED with an empty conclusion means no runner started the job.
gh pr view <PR> -R <owner>/<repo> --json state,mergeable,mergeStateStatus,headRefOid,reviews,comments
gh pr view <PR> -R <owner>/<repo> --json statusCheckRollup \
  --jq '[.statusCheckRollup[] | {name: (.name // .context), status: (.status // .state), conclusion}]'

# 2. Compare workflow runs across the repository. Sibling runs queued in the same minute show a shared backlog.
gh run list -R <owner>/<repo> --limit 10 \
  --json databaseId,name,status,conclusion,createdAt,event,headBranch \
  --jq '.[] | "\(.createdAt) | \(.status) | \(.conclusion) | \(.name) | \(.headBranch)"'

# 3. Optional: confirm the run's start time and head.
gh api repos/<owner>/<repo>/actions/runs/<run-id> \
  --jq '{status, conclusion, run_started_at, head_sha}'
```

### Suggested Approach

1. Read the live state first. On a resumed turn, do not trust the interruption notice or a prior-turn snapshot. Read the pull request state, head, reviews, comments, and check rollup from the forge. The interrupted turn can have completed its delivery before the stop.
2. Classify `QUEUED` separately from a failed check. A queued job has no runner, no log, and no defect to repair. `BLOCKED` with all checks queued is not a review request and not a failure.
3. Test for a shared backlog. List recent workflow runs for the repository. When unrelated pull requests have runs created in the same minute and all stay `queued`, the cause is runner availability. One pull request can also show all its workflows queued at the same second.
4. Report the exact blocker and wait. Name the queued workflows, the queue start time, the unchanged head, and the sibling evidence. Do not rerun, cancel, rebase, push, or rework the branch. A rerun adds one more queued run.
5. Recheck after the queue drains. If a check then fails, handle it as a normal CI failure. In the evidence case every check passed and the pull request merged at the unchanged head. Do not merge a learning-delivery pull request yourself.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| N/A | The direct approach was successful: the resume turn identified the shared queue from sibling runs and reported the blocker. | N/A | No change was necessary. The pull request merged unchanged when the queue drained. |

## Results & Parameters

### Configuration

```yaml
queued_signal: [status == "QUEUED", conclusion == null]
shared_backlog_evidence: sibling workflow runs created in the same minute and queued
action_on_shared_backlog: report-blocker-and-wait
avoid: [rerun-workflows, cancel-runs, branch-change, rework]
```

### Expected Output

- A blocker report with the queued workflow names, the queue start time, the sibling-run evidence, and the unchanged head.
- A statement that no branch change or rerun is necessary.
- Checks that run against the unchanged head when runners become available.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private knowledge-corpus pull request | Post-outage resume with one open learning pull request | Three workflows and 17 check entries queued for about 5.5 hours; an unrelated pull request queued 20 s later; the pull request merged at the same head. See [notes.md](github-queued-checks-runner-backlog.notes.md). |

## References

- [CI failure triage and diagnosis](ci-failure-triage-and-diagnosis.md) — boundary: checks that ran and failed; this entry covers checks that never started.
- [Automation multi-repo PR sweep](automation-multi-repo-pr-sweep-rebase-resolve.md) — queued checks as a CI runner backlog in the multi-repo sweep context.
- [GitHub ruleset review count governance](github-ruleset-review-count-governance.md) — `BLOCKED` with queued checks is not a review request.
- [Merged delivery resume audit](merged-delivery-resume-audit.md) — boundary: resume audit for an artifact that already merged; this entry covers an open artifact with an external blocker.
- [Mid-drive peer-completion audit](mid-drive-peer-completion-audit.md) — fresh forge read against a stale resume premise.
