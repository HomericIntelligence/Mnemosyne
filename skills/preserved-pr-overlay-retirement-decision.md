---
name: preserved-pr-overlay-retirement-decision
description: "Decide the disposition of code and tests preserved from a closed or draft pull request after a rebase. Use when a follow-up issue asks if the behavior is still necessary, if it duplicates current code, or what tests and review make integration safe, especially when a merged change delivered the behavior or an architecture change retired the standalone path."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - preserved-overlay
  - draft-pull-request
  - non-integration
  - architecture-decision-record
  - retirement
  - duplicate-implementation
  - stale-premise
---

# Preserved PR Overlay: Integrate or Retire

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide the disposition of a preserved code-and-test overlay when its source pull request is closed or draft and a follow-up issue asks whether to integrate it. |
| **Outcome** | Operational. The decision uses current code, delivery history, retirement history, and the overlay contract. A duplicate or retired path gets a non-integration decision record, not restored code. |

## When to Use

- A closed or draft preservation pull request leaves code and test files that did not integrate after a rebase.
- A follow-up issue asks whether the preserved behavior is still necessary, whether it duplicates current code, or what tests and review make integration safe.
- A preserved module does not import on the current default branch because a helper module moved or no longer exists.
- A merged change already delivered the same behavior with a stronger contract.
- An architecture change retired the standalone path and gave its capability to another owner.
- The same integrate-or-retire decision has recurred and needs an enumerable record.

## Verified Workflow

### Quick Reference

```bash
# Bind the current default branch first.
git fetch origin <default-branch>
git rev-parse origin/<default-branch>

# Check that the preserved path is absent and find its retirement commit.
test ! -f <preserved-path> || echo "preserved path exists"
git log --diff-filter=D --oneline -- <preserved-path> | head -1

# Check that the original capability reached the default branch.
git log --oneline --grep="#<original-issue>" -1

# Find stale imports and registered entry points.
grep -rn "<retired-module>" <package>/ tests/ --include='*.py'
grep -n "<command-name>" <manifest>
```

| Evidence on the current default branch | Disposition |
| --- | --- |
| Current code provides the behavior with the same or a stronger contract | Do not integrate. Record the non-integration decision. |
| A later architecture change deleted the standalone module and moved ownership | Do not integrate. Record the non-integration decision. |
| The overlay omits a guard or limit that current code enforces (for example pagination, uniqueness, or fail-closed handling) | Do not integrate. Record the regression risk. |
| The preserved module has unresolved imports or no registered entry point | Do not integrate. Record the stale dependency. |
| The behavior is absent from current code and no architecture record retires the path | Integration can be valid. Design tests for the current contract. |

### Suggested Approach

1. Bind the current default branch before any comparison. Do not use the preservation pull-request body, its old test results, or its old head as current evidence.
2. Check that the preserved path is absent. Use `git log --diff-filter=D` to find the commit that deleted it. Read that commit and the architecture record it cites.
3. Check whether the original capability is already delivered. Search the tracker and history for the original issue or change. Read the current code paths that implement the behavior and list each coverage point with its file and symbol.
4. Compare the two contracts. Look for regressions in the overlay: removed pagination or uniqueness checks, removed fail-closed handling, stale imports, and missing entry points. Read the preservation pull-request review for required findings. A weaker overlay is not a candidate for integration, even if its old tests pass.
5. Select one disposition from the quick-reference table. If the behavior is delivered and the standalone path is retired, select non-integration. Do not add the overlay or its tests. More tests cannot make a duplicate or retired path safe.
6. Record the decision when it constrains future work or has recurred. Add one decision record (ADR) at the next number read from the ADR index. Use the ADR authoring and indexing skill for the format and bidirectional index check. Record the preservation source, the delivery commit, the retirement commit, the architecture record, the stale or regressive evidence, the current owner paths, rejected alternatives, and the consequence that the preservation branch can be deleted after merge in a separate authorized operation.
7. Keep the branch cleanup out of the decision change. Treat deletion of the preservation branch as a separate authorized operation after the decision record merges. The closed pull request stays available in the tracker.
8. Validate the decision-record and documentation guards. Commit with a documentation subject, push the branch, and open a pull request that closes the issue.

If the repository has no ADR store, use its documented decision-record location. If the issue authorizes a direct close and no durable record is warranted, close it with the delivery and retirement evidence. If the behavior is missing and the path is not retired, integrate the overlay only after the tests prove the current contract.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Restore the preserved module and its tests | Re-added the standalone module because the issue said "implement remaining changes" | A merged change had already delivered the behavior, and an architecture cutover had deleted the standalone module. The restored path duplicated behavior and violated ownership | Check delivery history and the deletion commit before you restore preserved code |
| Trust the preservation pull-request tests | Treated the old tests as proof that the overlay is safe to integrate | The overlay did not import on the current default branch, and it omitted a guard that current code enforced | Run or inspect the overlay against the current branch. Stale imports and contract regressions decide non-integration |
| Ask for more tests to make integration safe | Proposed a test plan for a duplicate retired path | No test set removes architectural duplication or makes a retired path safe | Tests are a remedy only when the behavior is missing and the path is current |
| Record the decision only in issue comments | Added a comment each time the question returned | The decision recurred. Comments are not enumerable and do not constrain later work | Use one decision record at the next available number for a recurring integration decision |
| Choose the next record number from memory | Reused a remembered number or the latest title | Concurrent changes can allocate the same number, and the index check fails | Read the decision-record index immediately before you create the file |

## Results & Parameters

### Configuration

```yaml
preserved_overlay_decision:
  bind: current default branch
  required_evidence:
    - delivery_commit
    - retirement_commit
    - architecture_record
    - stale_import_check
    - entry_point_check
    - contract_regression_check
  non_integration_record: one decision record at the next available number
  branch_cleanup: separate authorized operation after merge
```

### Expected Output

- The overlay files are not added to the current default branch.
- One decision record states the non-integration decision, the evidence, the current owner paths, the alternatives, and the consequences.
- The decision-record index lists the new record in numeric order.
- The decision-record structural checks and documentation checks pass.
- The preservation branch remains until a separate authorized cleanup after the decision change merges.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An internal Python automation repository | A follow-up issue asked to decide a preserved merge-readiness overlay after a rebase. The non-integration record and index update passed the focused decision-record and documentation checks | [notes](./preserved-pr-overlay-retirement-decision.notes.md) |

## References

- [ADR Authoring, Indexing, and Maintenance](adr-authoring-indexing-and-maintenance.md) — record format, next-number allocation, and index equality.
- [Stale Plan Already Resolved](stale-plan-already-resolved.md) — verify that current source already satisfies a captured premise.
- [Dead Abstraction: Investigate Before Removing](dead-abstraction-investigate-before-removing.md) — compare competing mechanisms before removal or restoration.
- [Verify Issue Premise Against Code Before Planning](verify-issue-premise-against-code-before-planning.md) — verify premise tokens, mechanisms, and derived behavior.
