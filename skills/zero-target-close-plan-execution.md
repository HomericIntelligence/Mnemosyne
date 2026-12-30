---
name: zero-target-close-plan-execution
license: BSD-3-Clause
description: "Execute a reviewed close-out plan that has no source targets from an implementation dispatch, and prove that the prepared branch has zero authored delta. Use when a merged change already discharged the issue, the reviewed plan closes the issue with evidence instead of code, the dispatch prompt still asks for a commit, push, pull request, and auto-merge, or the prepared branch carries a commit that duplicates merged work."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - approved-plan
  - zero-target
  - close-out
  - forge-disposition
  - no-source-change
  - no-pull-request
  - stale-duplicate-commit
  - authored-delta
  - moving-base
  - evidence-only-validation
  - note-only-siblings
  - implementation-lane
---

# Execute a Zero-Target Close Plan Without Branch Artifacts

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Deliver a reviewed close-out plan whose target set is empty, and show that the prepared branch holds no authored change. |
| **Outcome** | Operational. The session verified the plan's evidence commands, closed the issue with the evidence table, posted the sibling notes, and pushed no branch artifact. |

An implementation dispatch usually gives one delivery path: edit files, commit, push the branch, open a pull request, and arm auto-merge. That path is a default, not evidence that a source change exists. Read the reviewed plan's target list first. When the plan declares an empty target set and a forge disposition, the disposition is the deliverable. Generic delivery steps do not authorize an empty commit, an empty pull request, or a push with no authored change.

## When to Use

- An issue's reviewed plan declares no source targets because a merged change already discharged the issue.
- The plan's implementation order names a forge transition, for example closing the issue as subsumed with an evidence table and posting a note on sibling issues.
- The review verdict accepts the close-out plan, and the dispatch still gives the standard commit, push, pull-request, and auto-merge instructions.
- The prepared worktree branch is not empty at intake, or one of its commits may duplicate already-merged work.
- The plan replaces the original test suites with evidence commands, and the original test module no longer exists.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the reviewed plan's target set before any branch action.
#    Empty target set + a forge close step means: no commit, no push, no pull request.

# 2. Verify each evidence command in the plan against the live tree and forge.
git log -1 --format='%H %s' -- <removed-path>
git show <removal-commit>^:<removed-path> | grep -c '<removed-symbol>'
grep -rn '<removed-test-name>\|<fixture-name>' tests/ src/ | wc -l
gh issue view <tracker> --json state

# 3. Measure the branch authored delta against the merge base.
git log --oneline origin/<default>..HEAD
git diff --stat "$(git merge-base origin/<default> HEAD)"..HEAD

# 4. After the plan's evidence checks pass, execute the forge disposition.
gh issue close <N> --comment "<evidence table and per-ask disposition>"
gh issue comment <sibling> --body "<one-line note; do not change its state>"
```

### Suggested Approach

1. **Read the target set before you act on the delivery prompt.** Open the issue's current published plan and locate its target list, file list, and implementation order. When the plan says that no target exists and assigns a forge transition, do not stage a file, create a commit, push a branch, open a pull request, or arm auto-merge. A review verdict that accepts the plan triggers the plan's post-review step. The zero target set still overrules the generic delivery default.

2. **Verify the plan's evidence commands before the irreversible transition.** Re-run each command in the plan's validation table against the current tree and forge state. Confirm the removing commit, the removed-symbol count at the removal parent, the zero residual matches, and the state of the owning tracker and dependency records. Expect the default branch to advance during the session. Record the base that you verified and the observed state.

3. **Use the plan's evidence commands as the validation.** When the plan replaced the acceptance suites with evidence commands, do not search for or try to run the deleted suites. Record each evidence command and its output. Do not claim a test run that did not occur.

4. **Execute the plan's forge disposition, not a second block report.** A reviewed close-out plan already answered whether the issue is actionable. Post the evidence table and the per-ask disposition on the issue, then close it as the plan directs. If the plan assigns one-line notes to sibling issues and says "note only", post those notes and leave the sibling states unchanged. Do not close, label, or reopen a sibling issue without separate authority.

5. **Prove that the branch has zero authored delta.** A prepared implementation worktree can contain commits before your session starts. Check each commit against merged work:

   - When the branch's only commit has the same subject and patch as a merged pull request, the commit is a stale duplicate and your authored delta is zero.
   - At intake, `git diff <default>..HEAD` can be empty while `git log <default>..HEAD` shows a commit. Those two facts together indicate a duplicate of merged content, not authored work.
   - After the default branch advances during the session, a two-dot `git diff <default>..HEAD` shows the trunk's newer changes as reverse differences. Do not read that output as branch work. Measure authored delta with `git diff "$(git merge-base origin/<default> HEAD)"..HEAD` or with commit provenance (patch identity, subject, and merged pull-request reference).
   - When the authored delta is zero, push nothing and open no pull request. Report the head identifier and the stale duplicate so that the reader can confirm that no authored commit was lost.

6. **Report the disposition with its limits.** State the verified base, the evidence results, the issue close result, the sibling-note result, the branch authored delta, and each check that was replaced or not run. Report a missing capability or an unverified check plainly. Do not convert it into a completed validation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Follow the generic delivery prompt | Prepared to stage, commit, push, open a pull request, and arm auto-merge although the plan listed no targets | No file changed, so there was nothing to commit. An empty commit or pull request moves the head without content | Read the reviewed target list first; a zero-target plan overrides the default delivery path |
| Report another block on an accepted close plan | Repeated the premise analysis and stopped for owner direction | The plan review had already accepted the close disposition; a second block report leaves the reviewed transition undone | Execute the plan's post-review forge step with the verified evidence |
| Treat a non-empty two-dot diff after base movement as branch work | Ran `git diff origin/<default>..HEAD` after the default branch advanced and saw many changed paths | The output was the default branch's own progress in reverse; the branch had no authored change | Compute authored delta from the merge base or from commit provenance, not from a moved remote reference |
| Push the prepared branch to complete the delivery | Kept the branch head that held a commit duplicating a merged pull request | A push publishes zero authored change and invites a duplicate review | Compare the branch commit with merged work; when the authored delta is zero, push nothing |
| Run the deleted test suites | Searched for the removed module to satisfy the original validation section | The plan removed the module and replaced the suites with evidence commands | Treat the plan's evidence commands as the validation and record them |
| Close the sibling issues with the parent | Applied the same close transition to every sibling named in the plan | The plan marked the sibling updates as notes only, with separate authority | Post the note as directed and leave the sibling state unchanged |

## Results & Parameters

### Configuration

```yaml
delivery_disposition:
  plan_targets: 0
  source_change: none
  branch_artifact: none
  forge_actions:
    - verify_plan_evidence_commands
    - close_issue_with_evidence_table
    - comment_sibling_note_only
  validation:
    - evidence command from plan
    - no replaced suite execution
```

### Expected Output

- The reviewed plan's evidence commands and their observed results.
- The issue closed with the evidence table and per-ask disposition, or a recorded blocker.
- One note on each sibling that the plan marks note-only, with no state change.
- The branch authored-delta result, computed against the merge base or commit provenance.
- An explicit statement that no commit, push, pull request, or auto-merge occurred.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Unnamed repository | Implementation dispatch of a reviewed zero-target close-out plan with a stale duplicate branch | Evidence commands verified, issue closed with the evidence table, sibling notes posted, no branch artifact. See [notes](zero-target-close-plan-execution.notes.md). |

## References

- [Verify issue and plan premises before implementing](planning-verify-issue-premise-before-implementing.md)
- [Check if already shipped before writing a plan](planning-check-already-shipped-before-planning.md)
- [Stop before a PR when a plan's preconditions are unmet](plan-precondition-unmet-stop-before-pr.md)
- [Check whether current source already satisfies a stale plan](stale-plan-already-resolved.md)
- [Post-merge closeout steps for a PR drive](pr-drive-post-merge-closeout-steps.md)
- [Git branch state triage and recovery](git-branch-state-triage-and-recovery.md)
- [PR review two-dot and three-dot diffs](pr-review-two-dot-vs-three-dot-diff.md)
