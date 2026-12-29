---
name: review-exchange-nonblocking-finding-keeps-go
description: "Record non-required findings (nit, suggestion, FYI) in an issue-plan review-exchange reviewer assessment without blocking the same-round GO, and confirm the prepared state before publishing. Use when: (1) an issue-plan review finds only cosmetic defects such as small file:line citation drift or evidence-prose slips and you must decide how to record them, (2) a review procedure says to publish with empty new_findings when there are no material findings, but minor findings still deserve a trace, (3) a cosmetic finding could be escalated to a required finding and force an extra author round, or (4) prepare-review returns a reduced state whose phase, verdict, and next action must be checked before the review comment is published."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - review-exchange
  - issue-plan
  - issue-review
  - reviewer-assessment
  - nonblocking
  - nit
  - finding-disposition
  - verdict
  - go-gate
  - prepare-review
  - round-completion
  - prepublication
---

# Review Exchange: Nonblocking Findings Keep the GO Round

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Record small non-material review findings in an issue-plan reviewer assessment without starting an author round, and confirm the reduced state before the review comment is published. |
| **Outcome** | Successful. In three round-1 issue-plan reviewer assessments, one non-required finding per review (two citation drifts and one imprecise range) was recorded in `new_findings`. Each prepared result reduced to `phase: complete`, `verdict: GO`, `next_action: finalize` in the same round, with the finding stored in state `nonblocking`. The review publications verified, and the exchange stopped at the finalize boundary. |
| **Verification** | verified-live in three round-1 issue-plan review exchanges in one bounded batch. |

## When to Use

- You are the reviewer on an issue surface and `prepare-review` takes a `reviewer_assessment` event with `new_findings`.
- The plan maps every requirement to a concrete step and behavior-first validation, but you found a small non-material defect, such as a `file:line` citation that shifted by one to three lines or a small evidence-prose slip.
- A review procedure says to publish an empty `new_findings` list when there are no material findings, and you must choose between suppressing a cosmetic finding and escalating it to a required finding.
- You must decide whether the prepared review state completes the exchange or sends it back to the author, before you publish the review comment.

## Verified Workflow

### Quick Reference

```text
finding disposition by severity:
  critical | major | material_architecture=true -> required (closure_condition nonempty)
  minor                                         -> required or suggestion
  nit | FYI                                     -> matching non-required disposition, closure_condition null

non-required finding in the round-1 reviewer_assessment event:
  new_findings: one entry per finding, consecutive ids F-001, F-002, ...
  introduction: initial   responses: []   stop_reason: null   legacy_import: false
  scope: []               # empty selects the versioned plan targets

prepared state check before publish:
  state.phase == complete AND state.verdict == GO AND state.next_action == finalize
  stored finding state == nonblocking (needs no author response)
```

### Suggested Approach

1. Classify each finding by its effect, before you write the event. A defect that changes behavior, an acceptance claim, or the safety of a step is a required finding: use `critical`, `major`, or `material_architecture: true` with `disposition: required` and a nonempty `closure_condition`. A defect that does not change executability is a non-required finding: a `nit` or `FYI` severity must use its matching disposition, and a `minor` severity uses `suggestion`. Non-required findings carry `closure_condition: null`.
2. Record the non-required findings in the same `new_findings` list. Do not suppress them to keep an empty list, and do not escalate them to required. The reducer stores each non-required initial finding with state `nonblocking`; a nonblocking finding needs no author response and keeps its state.
3. Keep `coverage_complete: true` when every requirement has a mapped step, an architecture boundary, and behavior-first validation. With `coverage_complete: true` and zero required findings, the same assessment produces `phase: complete`, `verdict: GO`, `next_action: finalize`. A required finding instead yields the `awaiting_author` phase with a `NO-GO` verdict and `next_action: author_response`, and requires an author response round.
4. Read the prepared result before the forge write: confirm `status: ready`, one prepared operation, `state.phase == complete`, `state.verdict == GO`, `state.next_action == finalize`, and each non-required finding in state `nonblocking`. If the prepared state shows `awaiting_author` or `awaiting_evidence`, the event still carries a required finding or incomplete coverage; correct the event, do not publish it as a GO review.
5. Keep the visible review content consistent with the event: state the architecture decision, the requirement coverage, the findings summary, the not-applicable sections with reasons, the residual risks, and a verdict text that matches the GO verdict. The visible content must contain no artifact marker; the helper inserts its own top-level marker and source token.
6. Publish the one prepared review comment, build a fresh snapshot, run the publication verifier, and stop at the finalize boundary. Finalization replaces the issue body and belongs to its own skill and authorized actor.
7. Do not send an author-response event for a nonblocking finding, and do not let a later reviewer round reopen it unless new evidence makes it required.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Attempt 1 | Escalated a cosmetic `file:line` citation drift to a required finding. | A required finding stores state `open`, moves the round to `awaiting_author` with verdict `NO-GO`, and consumes an author response round for a defect that does not change the plan's executability. | Choose the disposition from the effect on behavior and acceptance evidence, not from the presence of any imperfection. |
| Attempt 2 | Omitted cosmetic findings to publish an empty `new_findings` list, because the procedure said to publish empty findings when there are no material findings. | The trace of the observed drift was lost, and the reviewer left no record that the cited evidence needed a correction. | The reducer accepts non-required findings in the same GO round; record them as `nit` or another non-required disposition instead of suppressing them. |
| Attempt 3 | Treated `status: ready` from the prepare step as sufficient and prepared to publish without reading the reduced state. | A prepared review can still reduce to `NO-GO` with `awaiting_author` when a finding is required or coverage is incomplete; publishing then records the wrong verdict for the round. | Check `state.phase`, `state.verdict`, and `state.next_action` in the prepared result before the forge write. |

## Results & Parameters

### Configuration

```yaml
reviewer_assessment:
  event_type: reviewer_assessment
  coverage_complete: true
  responses: []
  new_findings:
    - id: F-001
      severity: nit
      disposition: nit
      category: null
      material_architecture: false
      location: "<plan section or text span>"
      impact: "<why the small defect matters>"
      evidence: ["<file:line at the reviewed base>"]
      closure_condition: null
      introduction: initial
  stop_reason: null
  legacy_import: false
  scope: []   # empty selects the versioned plan targets

prepared_state_expectation:
  status: ready
  state.phase: complete
  state.verdict: GO
  state.next_action: finalize
  stored_finding_state: nonblocking
```

### Expected Output

- `prepare-review` exits 0 and returns `status: ready` with one `create` or `update` operation for the canonical review comment.
- On round 1 with no required finding, the prepared state reports `phase: complete`, `verdict: GO`, and `next_action: finalize`.
- Each non-required finding has the matching non-required disposition and state `nonblocking`.
- The publication verifier returns `verified` with a receipt on a fresh readback snapshot, and the next inspection reports the finalize action.
- No author response round starts for a non-required finding.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private issue tracker exchange (privacy-generalized) | Three round-1 issue-plan reviewer assessments in one bounded batch; each recorded one non-required finding (two citation drifts and one imprecise range) and reduced directly to `complete`, `GO`, `finalize` | See [notes](review-exchange-nonblocking-finding-keeps-go.notes.md). |

## References

- [review-exchange-visible-content-excludes-marker](review-exchange-visible-content-excludes-marker.md) — the visible-content marker rule that the helper enforces on plan and review content
- [review-exchange-plan-only-requirements-rebind](review-exchange-plan-only-requirements-rebind.md) — requirements digest and snapshot producer rules for the issue-plan exchange
- [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — exact-byte publication and readback of the prepared review comment
- [reconcile-before-retry-mutation-status-loss](reconcile-before-retry-mutation-status-loss.md) — outcome classification when a publication result is not observed
