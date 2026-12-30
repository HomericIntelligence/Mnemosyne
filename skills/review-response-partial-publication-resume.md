---
name: review-response-partial-publication-resume
description: "Resume a review-response task when an earlier attempt pushed fixes but failed during reply, resolution, or pull-request body publication. Use when: (1) a follow-up says that a prior attempt claimed to fix review findings and pushed a head, but failed only when posting replies or updating the pull request, (2) you must finish an interrupted review response on an existing open pull request, or (3) you must decide whether to redo claimed fixes or verify the current head and complete only the remaining publication steps."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - review-response
  - resume
  - partial-failure
  - publication
  - review-threads
  - verification
  - git-head
  - preserve-commits
---

# Review Response Partial Publication Resume

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Complete an interrupted review response without discarding or duplicating fixes that an earlier attempt already pushed. |
| **Outcome** | Operational. In the source session, an earlier attempt pushed all seven claimed fixes and then failed only in reply publication. Source inspection and focused tests confirmed each fix at the pushed head. The follow-up added two missing behavior tests, pushed one new head, posted evidence replies, and resolved all threads. No commits were reset or discarded. |

A failed publication step does not prove that the preceding code work failed. The
push can complete before reply or pull-request publication fails. Treat the
pushed head and its tests as the starting state. Verify each claimed fix at that
head, then deliver only the missing delta.

## When to Use

- A follow-up asks to finish a NOGO review response on an open pull request, and
  a prior attempt pushed fixes but failed during reply, thread-resolution, or
  pull-request body publication.
- You must decide whether to redo the claimed fixes, add missing tests, or only
  finish the remaining publication steps.
- A prior attempt report or commit message claims that all findings are fixed,
  but it supplies no runtime test result from the exact head.
- The worktree holds existing commits that must remain in history.

Do not use this skill for a merged or closed pull request. Use
`merged-delivery-resume-audit` for a terminal merge state. Do not use it to
publish changes that were never pushed; first establish the real local and
remote Git state.

## Verified Workflow

### Quick Reference

```bash
# Establish the real state before any edit.
git status --short
git log --oneline -5
git rev-parse HEAD origin/<branch>
git show --stat <head>

# Verify each claimed fix in source at the exact head.
git show <head> -- <path-to-changed-file>
<focused-behavior-test-command>
```

Rule: preserve existing commits, verify every claimed fix at the exact head, and
commit only the missing work.

### Suggested Approach

1. **Inspect the Git state before you modify it.** Read the working tree status,
   the recent commit log, and the local head against the remote branch. If the
   tree is clean and the local and remote heads match the reviewed head, the
   prior push is real. Preserve the existing commits. Do not reset, amend, or
   rebase to redo work.
2. **Map each review finding to source and a test at the exact head.** Read the
   current source lines, not only the commit diff or message. A fix is present
   only when the current code contains the required decision branch and a test
   asserts the observable behavior. Run the focused test files before you add
   work.
3. **Verify behavior, not text presence.** For each finding, identify the entry
   point, every step on the path to the effect, and the test that drives that
   path. When a finding names several paths, recovery cases, or boundary values,
   confirm coverage for each item. Add tests for uncovered branches. Keep
   production code unchanged when it already meets the contract.
4. **Calculate the publication delta.** List the delivery steps that the
   handoff still requires: evidence replies, thread resolution, or pull-request
   body updates. Do not apply a merge-go label or merge when the handoff
   requests a fresh independent review.
5. **Commit only the remaining work.** Stage only the files that you edited.
   Sign the commit with exactly one DCO trailer and push it. If no code or test
   work remains, do not create an empty commit. Finish the publication steps at
   the existing head.
6. **Reply with concrete evidence at the new head.** Each reply must name the
   source locations, the test names, and the check results that verify the fix.
   Resolve only the intended threads. Update the pull-request body with the
   exact head and the commands that actually ran.
7. **Report the verification facts.** Give each command and its real outcome.
   State that a fresh review is still required when the handoff says so.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Redo all fixes from scratch | Re-implementing every finding before checking the pushed head | The prior attempt had already committed all fixes. Reimplementation could duplicate or discard valid commits and add regressions. | Read the working tree, log, remote head, and source at the exact head first. |
| Trust the prior report | Posting fixed replies from the prior commit message without source and test inspection | A commit message can claim a fix that the current code lacks or that no test exercises. | Map each finding to source lines and a passing behavior test at the exact head. |
| Treat a publication error as a code failure | Assuming that the whole attempt failed because the reply step raised an error | The push can complete before reply publication fails. The remaining work can be only replies and the pull-request body. | Separate commit state from publication state and finish only the missing delta. |
| Add a cosmetic commit | Creating an empty or duplicate commit to show progress | The fixes were already at the reviewed head. An extra commit changes the head without new behavior and forces a needless review cycle. | Commit only real remaining tests or fixes. Otherwise leave the head unchanged. |

## Results & Parameters

### Configuration

```yaml
review_response_resume:
  inspect:
    - working_tree_status
    - recent_commit_log
    - local_head_vs_remote_head
  preserve: existing_commits
  per_finding:
    source_location: required
    behavior_test: required
    focused_test_result: required
  publication_delta:
    - reply_with_evidence
    - resolve_thread
    - update_pr_body_with_exact_head
  stop_conditions:
    - do_not_reset_or_discard_commits
    - do_not_apply_merge_go_without_fresh_review
    - do_not_merge
```

### Expected Output

- The existing commits remain in the branch history.
- Each review finding maps to source code and a passing behavior test at the
  current head.
- Each thread reply cites concrete code, test, and command evidence.
- The pull-request body names the exact head and the real check outcomes.
- Any remaining work is only a missing publication step or a missing test.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private repository review response (privacy-generalized) | An open pull request had seven NOGO findings. The prior attempt pushed all fixes and failed during reply publication. The follow-up verified each fix, added two missing tests, pushed one new commit, and completed the replies, thread resolution, and pull-request body. | Single-session evidence. Source, tests, and Git history were inspected at the reviewed head. |

## References

- [verify-delegated-agent-claims-run-full-suite](verify-delegated-agent-claims-run-full-suite.md) - verify claims and "fixed" review reports against source and execution.
- [merged-delivery-resume-audit](merged-delivery-resume-audit.md) - resume a delivery that is already merged.
- [automation-review-loop-unpushed-fix-oscillates](automation-review-loop-unpushed-fix-oscillates.md) - distinguish an unpushed fix from a pushed fix.
- [shared-repo-interruption-yield-to-peer-pr](shared-repo-interruption-yield-to-peer-pr.md) - inventory interrupted work before you redo it.
