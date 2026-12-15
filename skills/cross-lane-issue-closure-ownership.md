---
name: cross-lane-issue-closure-ownership
description: "Coordinator-owned issue closure for multi-lane delivery. Use when two or more agent lanes or sessions contribute work to one tracked issue and a lane is about to merge a pull request, enable auto-merge, or close the issue."
category: tooling
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [coordination, multi-agent, issue-tracking, github, automerge, delivery, cross-lane]
---

# Cross-Lane Issue Closure Ownership

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Keep one tracked issue open until every contributing lane finishes, so no merge auto-closes it early. |
| **Outcome** | Successful. |

## When to Use

- Two or more agent lanes, sessions, or workers contribute work to the same tracked issue.
- A lane is about to merge a pull request whose body can carry a closing keyword (`Closes #N`, `Fixes #N`, `Resolves #N`).
- A lane is about to enable auto-merge on such a pull request.
- An issue is already closed, but a sibling lane still has in-flight work under it.

## Verified Workflow

### Quick Reference

```text
Before any lane merges a PR with a closing keyword:
1. Coordinator lists every contributing lane and its completion state.
2. Closing keyword allowed only when all contributions are complete
   or explicitly moved to a follow-up issue.
3. Otherwise the PR uses a reference-only link (Refs #N) and the issue stays open.
```

### Suggested Approach

1. At lane kickoff, the coordinator registers each lane's contribution to the
   shared issue and owns the closure state. Lanes do not infer it from their own
   progress.
2. Lane pull requests use reference-only issue links unless the coordinator has
   confirmed that all contributions are complete.
3. Before auto-merge or merge of a PR with a closing keyword, the coordinator
   confirms: every lane is complete, or its remainder is tracked in a follow-up
   issue that is linked from the issue.
4. Broadcast closure-state changes to all lanes. A lane that believes the issue
   is open may post contradictory status when another lane already closed it.
5. If an issue closed early (a merge fired while sibling work was in flight),
   the owner decides the remedy: reopen the issue, or move the remaining work to
   a follow-up issue. Record the decision where the lanes can read it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | One lane merged a documentation PR that carried a closing keyword while a sibling lane's campaign was still running. | The merge auto-closed the shared issue mid-flight. Bookkeeping had to be repaired after the fact, and the owner had to adjudicate the issue state. | The coordinator owns closure state. A closing keyword is allowed only after all contributions are complete or explicitly moved to a follow-up. |
| 2 | Lanes inferred the issue state from their own progress instead of reading a shared record. | One lane posted "no closure yet" while another lane's pending PR still carried the closing keyword. Both positions became true at different times, and neither lane could see the other's intent. | Closure state is shared state. Publish it, and let lanes read it before they merge or comment. |

## Results & Parameters

### Configuration

No copyable configuration. This is a coordination rule: closure state has one
owner (the coordinator), and closing keywords follow that owner's confirmation.

### Expected Output

- The shared issue closes exactly when all contributing lanes are complete.
- No post-merge bookkeeping repair and no owner adjudication of a closed-early issue.
- Every lane works from the same published closure state.

## Verified On

- One multi-lane agent delivery session (observed 2026-12-15): a documentation
  lane's merged PR carried a closing keyword for the shared issue while a
  benchmark-campaign lane still had in-flight work under it. No other projects
  tested.