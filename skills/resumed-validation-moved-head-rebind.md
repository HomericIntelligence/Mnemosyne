---
name: resumed-validation-moved-head-rebind
description: "Rebind a prior exact-head validation report when an interrupted integration or validation task resumes and the worktree head advanced. Use when a continuation request follows an earlier report bound to an old commit, the live head differs from the reported head, or another step added commits during the interruption."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [git, resume, validation-evidence, exact-head, worktree, delta-revalidation, evidence-rebind]
---

# Resume Validation After a Moved Head

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Resume an interrupted validation or integration task without reporting stale evidence for a moved head or discarding commits added during the interruption. |
| **Outcome** | Operational. The prior report stays bound to its original head, and new evidence binds to the live head after checks cover the added commits. |

## When to Use

- A continuation or resume request arrives for an integration or validation task whose earlier report named an exact head.
- A live read shows the worktree is clean on the expected branch, but its head advanced past the reported head.
- Another step or peer added commits during the interruption.
- The added commits change only some paths, and most earlier test evidence still applies to unchanged source.

Do not use this skill for a branch that moved while you were actively writing to it. Use the shared-worktree head-overtake guidance instead.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind live state first; do not trust the head named in the prior report.
git rev-parse HEAD
git status --short

# 2. Measure the delta from the reported head to the live head.
git log --oneline <reported-head>..HEAD
git diff --stat <reported-head>..HEAD
git show --stat <new-commit>

# 3. Run the checks that cover the changed paths.
<test command for the changed behavior>

# 4. Confirm the worktree stayed clean.
git status --short
```

### Suggested Approach

1. Read the live head and cleanliness before you continue. If the live head
   matches the reported head and the worktree is clean, the prior evidence
   keeps its binding. Report that state and do no more validation.
2. If the head moved, do not reset to the reported head, do not revert the new
   commits, and do not repeat the prior report as if it describes the live
   head.
3. Classify each added commit and changed path as code, configuration, or
   documentation. Use the commit log, the diff summary, and the changed lines.
4. Map each changed path to the check that consumes it. A changed configuration
   data file is covered by the test that reads that file, not by unrelated
   suites. Run that path-specific selection first.
5. Rebind the repo-wide gates and the cheap previously selected suite at the
   live head so the report carries exact-head evidence. State the source commit
   for each result. Keep heavy evidence for unchanged source bound to its
   original commit when a repeat run is not justified.
6. If the task has an owned-path scope guard, check the delta against it. A
   changed path outside the allowlist is a stop condition: report it and do
   not resolve it.
7. Report the live head, the commits added since the prior report, each check
   result with its exit code and counts bound to a named commit, and which
   prior evidence remains valid for unchanged source. Confirm that the
   worktree is clean.

### Decision Branches

| Observation | Required outcome |
| --- | --- |
| Live head equals the reported head and the worktree is clean | Keep the prior binding; report no delta. |
| Head advanced; the delta is configuration or documentation only | Run the path-specific test that consumes the changed file; rebind cheap repo-wide gates at the live head; state that unchanged code evidence stays bound to its original commit. |
| Head advanced; the delta includes code paths | Run the affected module tests and the regression set at the live head, then rebind repo-wide gates. |
| The delta contains a path outside the owned-path allowlist | Stop and report the conflict; do not reset, revert, or edit by hand. |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| N/A | The direct approach was successful. | N/A | No change was necessary. |

## Results & Parameters

### Configuration

```yaml
reported_head: <commit named in the prior report>
live_head: <output of git rev-parse HEAD on resume>
delta_commits: <output of git log --oneline reported_head..live_head>
changed_paths: <output of git diff --stat reported_head..live_head>
path_specific_checks: <test selection that covers the changed paths>
rebound_gates: <repo-wide gates run at live_head>
evidence_binding:
  - check: <path-specific test>
    source: <live_head>
  - check: <unchanged code suite>
    source: <original head or live_head when re-run>
```

### Expected Output

- The live head and the clean-worktree check.
- The commit list added since the reported head.
- One result section for each check, with its exit code and pass or fail
  count, bound to a named commit.
- A statement of which prior evidence stays bound to the original commit.
- A final clean-worktree result at the live head.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A software repository | An interrupted validation lane resumed after a one-line configuration commit was added on top of the reported head | The delta was classified from the diff, the consumer test of the changed configuration file and the selected test set ran at the live head, and repo-wide format, lint, and type checks passed at the live head. |

## References

- [Bind check evidence to the selected commit](github-pr-review-head-bound-check-evidence.md)
- [Shared worktree: rebind to the branch head before push](shared-worktree-branch-head-overtake-before-push.md)
- [Merged delivery resume audit](merged-delivery-resume-audit.md)
