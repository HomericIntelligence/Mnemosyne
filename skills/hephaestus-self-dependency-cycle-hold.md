---
name: hephaestus-self-dependency-cycle-hold
license: BSD-3-Clause
description: "Clear an automation-loop admission hold where one issue is its own dependency. Use when: (1) the queue log repeats `dependency_resolver: Cycle detected: [<n>, <n>]` and `dependency cycle among implementation-queue issues [<n>] — keeping input order`; (2) a `--dry-run` summary shows `would wait <delay>s: dependency #<n> is still open` for the same issue; (3) one item in an explicit wave never gets an implementation workspace or agent job while sibling items progress."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - hephaestus-automation
  - automation-loop
  - admission
  - issue-dependencies
  - self-dependency
  - dependency-cycle
  - implementation-hold
  - dependency-resolver
---

# Hephaestus Self-Dependency Cycle Hold

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-30 |
| **Objective** | Identify and clear an implementation-queue hold where one issue lists itself in its own dependency set. |
| **Outcome** | Operational. One item in a multi-item wave repeated the cycle warning on each admission tick and stayed out of implementation while sibling items got worktrees and implement jobs. |
| **Verification** | verified-live for the signature and the hold across one dry-run and two live runs; the self-edge removal is the repair implied by the observable cause and was not replayed in the same session. |

## When to Use

- The queue log repeats `dependency_resolver: Cycle detected: [<n>, <n>]` at tick rate, with `admission: dependency cycle among implementation-queue issues [<n>] — keeping input order`.
- A `--dry-run` summary shows `[dry-run] would wait <delay>s: dependency #<n> is still open` for item `<n>` itself, while sibling items get stage outcomes.
- One item in an explicit wave never gets an implementation workspace or agent job, and its state label and plan otherwise permit implementation.
- You must decide whether the cycle is a loop defect or an issue-data defect.

Do not use this entry for a cycle that names two or more different issues (`[<a>, <b>]`); trace the cross-issue dependency chain instead. Do not use it for a stall with no cycle line; other dependency holds, such as an issue-body dependency keyword clause that names a non-gating issue, have different signatures.

## Verified Workflow

### Quick Reference

Rule: a cycle pair with the same issue number on both sides is a self-edge. The loop cannot clear it, because issue `<n>` closes only after the implementation that the hold prevents. Remove the self-reference from the dependency source, then rerun.

```text
log:     dependency_resolver: Cycle detected: [<n>, <n>]
log:     admission: dependency cycle among implementation-queue issues [<n>] — keeping input order
dry-run: [dry-run] would wait <delay>s: dependency #<n> is still open
```

Find the self-reference in each source the admission gate reads:

```bash
# 1. Tracker blocked-by relation: does issue <n> list itself as a blocker?
gh api repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by \
  --jq '.[].number'
```

```python
# 2. Issue-body parse: does the body parser return <n> for issue <n>?
from hephaestus.automation.pipeline.admission import parse_issue_dependencies

body = ...  # the issue body text
print(parse_issue_dependencies(body))
```

If either source contains `<n>`, remove the self-reference: delete the self blocked-by edge in the tracker, or edit the body clause or list item so that no dependency keyword clause names the issue itself. Then rerun the same selection.

### Suggested Approach

1. Read the cycle pair first. `[<n>, <n>]` with the same number on both sides proves a self-edge; do not spend a run before you remove it.
2. Check both dependency sources. The admission gate can get the edge from the native tracker relation or from the issue-body dependency parse; either one is enough to hold the item.
3. Remove only the self-edge. Keep the item's other dependencies and its labels, plan, and durable records unchanged.
4. Do not patch loop code and do not close issue `<n>` to satisfy its own gate. The resolver reports the data defect correctly, and a closed issue hides the work with no PR.
5. Rerun the wave with the same selection; sibling items are unaffected.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Relaunch the wave unchanged | Restarted the same explicit selection while the item kept the self-edge | The cycle lines repeated every tick and the item stayed out of implementation | A self-dependency is durable issue data; a relaunch cannot clear it |
| Read the cycle as a loop defect | Treated `Cycle detected` as a resolver bug | The pair named the same issue twice, so the resolver reported the item's own edge | Check the pair first: `[<n>, <n>]` is a data defect, not a code defect |
| Close the issue to satisfy its gate | Closed issue `<n>` so its own dependency showed closed | No implementation ran, and the issue closed with no PR | Remove the self-edge; never close an issue to satisfy its own gate |

## Results & Parameters

### Configuration

```text
cycle signature:   Cycle detected: [<n>, <n>]
admission warning: dependency cycle among implementation-queue issues [<n>] — keeping input order
dry-run wait:      would wait <delay>s: dependency #<n> is still open
sources:           tracker blocked-by relation; issue-body dependency keyword clause or Dependencies list item
recovery:          remove the self-edge, rerun the same selection
```

### Expected Output

- The first admission tick after the fix has no `Cycle detected` line for the item.
- The item gets an implementation workspace and an implement job like its siblings.
- A dry-run summary no longer reports a self wait for the item.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Hephaestus automation loop + one target repository | Multi-item explicit wave; one item carried a self-dependency cycle `[<n>, <n>]` and stayed out of implementation while sibling items got worktrees and implement jobs | [notes](hephaestus-self-dependency-cycle-hold.notes.md) |

## References

- [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md) — recover a pre-PR implementation lane after an interrupted run.
- [github-issue-blockedby-bulk-linking](github-issue-blockedby-bulk-linking.md) — native blocked-by issue dependency API.
- [automation-loop-early-exit-zero-work-convergence](automation-loop-early-exit-zero-work-convergence.md) — bounded retries and stalls in the automation loop.
