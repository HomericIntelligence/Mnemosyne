---
name: parity-mirror-sibling-arm-residual
description: "Classify a sibling-path residual found while closing a parity-mirror review finding: resolve the finding when every closure clause is delivered, and raise the retained sibling residual as a new nonblocking finding when its behavior is unchanged from the review base; reopen the finding when the residual changed in the correction or contradicts a closure clause. Use when: (1) a required review finding asks for a status mapping, retry marker, and tests to be mirrored from one request path to another, (2) a later review round confirms the named arms are fixed while another arm keeps the old mapping, (3) you must choose between resolving a satisfied finding and reopening it for an unrequested sibling path, or (4) the later-finding rules classify pre-existing base behavior as nonblocking and correction-introduced regressions as blocking."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - finding-closure
  - parity-gap
  - base-comparison
  - nonblocking
  - later-finding
  - sibling-arm
---

# Parity-Mirror Finding Closure With a Sibling-Arm Residual

## Overview

| Field | Value |
| -------- | -------- |
| **Date** | 2026-12-29 |
| **Objective** | Choose the correct reviewer disposition when a parity-mirror correction satisfies every closure clause on the named paths, but a sibling path keeps the pre-correction behavior. |
| **Outcome** | Operational. A parity finding was resolved with clause evidence, and the retained sibling gap was registered as a new nonblocking finding; the review round closed with a GO verdict. |

## When to Use

- A blocking review finding requires a behavior distinction (for example two distinct failure statuses plus a retry-budget marker) to be mirrored from one request path or protocol to another.
- The later-round verification confirms that the named arms use the shared helper and tests, but a sibling arm still maps the same input to the old response.
- You must decide whether to resolve the answered finding or reopen it for the sibling arm.
- The later-finding rules treat behavior that is unchanged from the review base as nonblocking and correction-introduced behavior changes as blocking.
- Every literal closure clause is delivered, and the sibling arm is outside the closure text.

## Verified Workflow

### Quick Reference

```text
Verify each closure clause at the exact head -> list the arms that can reach the new helper
Check the residual arm at the review base commit -> changed by this correction? -> reopen the finding
Unchanged from base and outside the delivered clauses -> resolve the finding, add a nonblocking finding
```

### Suggested Approach

1. Read the finding's closure text as a list of clauses. Check each clause at the exact head: the requested status or mapping, the marker or predicate that the other component consumes, and each requested test or document change. A missing clause keeps the finding blocking.
2. Enumerate every arm that can receive the same input class. A correction usually routes the named arms through one shared helper; check whether a third arm branches before the helper and keeps a local response.
3. When a residual arm exists, compare that arm at the head with the review base commit. Use the exact base commit recorded for the review, not the current default-branch tip: `git show <base>:<path>` and read the same branch or function at both revisions.
4. Select one disposition:
   - Reopen the finding when the residual arm changed in this correction, when the residual contradicts a delivered closure clause, or when the residual makes the delivered behavior disagree with the new tests or documents.
   - Resolve the finding and raise a new finding when every closure clause is met and the residual arm behaves as it did at the review base. Mark the new finding nonblocking when the later-finding rules treat retained base behavior as nonblocking. Give the new finding its own anchor at the residual line, and state the expected behavior and the base-comparison proof in its body.
   - Keep the new finding separate from the answered finding. Do not add the new scope to the resolved finding, because the exchange state binds each finding to its own closure and response records.
5. Record the evidence for the selected branch: the shared helper location, the residual line anchor, the state that selects the old mapping (for example an empty pool versus a pool with registered members), and the base commit expression at which the old mapping existed. The round report and the new finding must cite the same anchor.
6. Keep the residual visible after the verdict. A nonblocking finding travels in the round report and remains open for a later round or a follow-up item.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | --------------- |
| Reopen the answered finding for the sibling arm | Returned the finding to the author because one arm still used the old mapping | Every closure clause covered the named arms, marker, and tests. The sibling mapping already existed at the review base, and the correction did not touch it. Reopening would block the head for retained behavior that the finding did not ask to change | Resolve on clause coverage, and classify the retained sibling gap as a new finding |
| Resolve the finding without a base check | Treated any residual arm as pre-existing | An arm edited by the correction would be a correction-introduced regression. Resolving it silently would ship an inconsistency between sibling paths | Compare the residual arm at the review base before you select the nonblocking class |
| Leave the observation out of the round report | Deferred the sibling gap to a later round or follow-up without a finding record | The observation has a line anchor and evidence at the current head. An unrecorded gap cannot be tracked after the exchange closes | Register the residual as a new finding in the round that observes it |

## Results & Parameters

### Configuration

```yaml
closure_check:
  clauses:
    - requested_status_mapping
    - retry_marker_or_predicate
    - requested_tests
    - requested_documents
  exact_head: true
  arms:
    - named_paths
    - sibling_paths_that_reach_same_input
residual_classification:
  compare_at: review_base_commit
  changed_in_correction: reopen_blocking_finding
  contradicts_delivered_clause: reopen_blocking_finding
  unchanged_from_base_and_outside_clauses: resolve_finding_and_add_nonblocking_finding
evidence_to_record:
  - shared_helper_location
  - residual_line_anchor
  - input_state_that_selects_old_mapping
  - base_commit_expression_with_old_mapping
```

### Expected Output

- One matched head line, marker, or test for each closure clause.
- One explicit disposition: resolve the answered finding, or reopen it.
- A new nonblocking finding anchored at the residual line with its base-comparison proof, when the residual is retained from the base commit.
- A verdict that agrees with the finding dispositions and the exchange state.

## Verified On

| Project | Context | Details |
| -------- | -------- | -------- |
| A multi-round pull-request review exchange | Round-3 verification of a parity-mirror finding over a request router with three routing arms | Privacy-safe decision trace in [notes](../skills/parity-mirror-sibling-arm-residual.notes.md) |

## References

- [PR Review Evidence Discipline](agents-pr-review-evidence-discipline.md)
- [PR CI Failure Triage: Pre-existing vs Introduced](pr-ci-failure-triage-preexisting-vs-introduced.md)
- [Review Exchange Epoch Token Classification](review-exchange-epoch-token-classification.md)
