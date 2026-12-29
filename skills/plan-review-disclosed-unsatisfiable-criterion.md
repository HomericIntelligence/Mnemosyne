---
name: plan-review-disclosed-unsatisfiable-criterion
license: BSD-3-Clause
description: "Raise a required exchange finding when an issue plan discloses that an acceptance criterion cannot be satisfied literally, and bind its closure to explicit adjudication in the exchange ledger. Use when: (1) a plan maps a criterion to an earlier merged change and states that no restore target remains, (2) the plan offers substitute evidence and names a requirements-reframe exit, (3) a reviewer must choose between a silent GO on the disclosure and a required finding, or (4) a later round must resolve the adjudication finding from ledger evidence."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - review-exchange
  - issue-plan
  - plan-review
  - acceptance-criterion
  - requirements-deviation
  - required-finding
  - adjudication
  - closure-condition
  - requirements-reframe
  - substitute-evidence
  - round-one
---

# Plan Review: Disclosed Unsatisfiable Acceptance Criterion

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent an issue-plan review from sealing a GO over an acceptance criterion that the plan itself says cannot be satisfied literally. |
| **Outcome** | Operational. In the source exchange, the plan disclosed that an earlier merged change deleted the criterion's restore targets, so the criterion could not be satisfied as written. The round-1 review raised one required finding for explicit adjudication. The author added an adjudication section and answered the finding; the round-2 review resolved it, and the exchange reached a complete GO with three accepted events. |

A plan cannot rewrite its own requirements. When a plan states that an acceptance criterion of the
current requirements identity cannot be satisfied as written, the disclosure is a gap, not a
closure. The bounded review exchange is the ledger that seals the epoch: an accepted author answer
or an authoritative requirements reframe must record the decision before finalization.

## When to Use

- An issue-plan review sees a plan that states an acceptance criterion "cannot be satisfied
  literally", "was completed by an earlier merged change", or "no restore target remains".
- The plan maps one criterion to substitute evidence and names a requirements-reframe exit if the
  literal criterion must hold.
- A reviewer must decide between a silent GO with the disclosure recorded in plan text and a
  required finding.
- A later round must resolve an adjudication finding from ledger evidence.

## Verified Workflow

### Quick Reference

```text
The disclosure is not adjudication.
Raise one required finding whose closure condition names the adjudication arms:
  - the author answers the finding and the reviewer records a disposition on re-derived evidence, OR
  - an authoritative requirements reframe supersedes the criterion.
Do not demand literal restoration; the author and the authority select the arm.
Resolve only when the ledger holds the accepted answer or the verified reframe receipt.
```

### Suggested Approach

1. **Separate the requirements from the plan.** Recompute the requirements identity from the
   canonical snapshot. The acceptance criteria in that identity stay binding until an authoritative
   reframe replaces them. A plan section can describe a substitute path; it cannot satisfy or
   supersede a criterion.

2. **Verify the disclosure at the pinned base with read-only evidence.** Prove the restore target
   or artifact is absent by object reads, not by plan prose. Prove the removing or replacing change
   is an ancestor of the base. Check the substitute hosted evidence for success claims it does not
   have. Confirm that the plan does not present a red substitute as success. Exact evidence keeps
   the finding on the requirements gap, not on a planner mistake.

3. **Raise one required finding with an observable closure condition.** Name both adjudication arms
   and select neither: the author answer accepted on re-derived evidence, or an authoritative
   requirements reframe. A required finding routes the exchange to the author response. The closure
   condition states an observable ledger result, not an implementation remedy.

4. **Keep the finding scope narrow.** Separate red states in substitute coverage, pre-existing
   drift, and factual evidence slips go into non-blocking findings with exact evidence. Do not turn
   them into the required finding and do not drop them.

5. **Do not demand literal restoration.** The reviewer cannot require an impossible action or author
   a reframe. The arm selection belongs to the author and the authority. Ask for the adjudication,
   not for one remedy.

6. **Resolve only on ledger evidence.** Resolve the finding in the next round only when the ledger
   records the accepted author answer or a verified authority reframe receipt. Plan prose alone
   does not close the finding.

### If a step is unavailable

- No authority record for a reframe: keep the required finding open. The author can still answer
  with the substitute evidence.
- No read-only proof of absence: state the evidence limit in the finding. Base the finding on the
  plan's own disclosure and on the evidence that is available.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Silent GO on the disclosure | Issued GO because the plan had disclosed the gap and named a reframe exit | The disclosure lives in plan text, not in the exchange ledger; finalization would seal the epoch against a requirements identity whose criterion stayed unsatisfied | Raise a required finding whose closure condition makes the exchange record the adjudication |
| Demand literal restoration | Required the deleted restore targets to be restored | The restore target no longer exists, and a reframe needs live authority from a person, not the reviewer | Ask for adjudication of the criterion; leave the arm choice to the author and the authority |
| Trust the disclosure's evidence | Accepted "completed by an earlier merged change" and "hosted checks green" from the plan text | Verification found one non-required check had failed at merge and one validation command output was invariant under the planned fix | Re-derive the disclosure's premises at the pinned base before you write the finding; record factual slips separately |
| Block the subtraction scope on the red substitute | Treated red hosted results in the replacement coverage as a blocker for the residue-cleanup scope | The red results were separate scope and did not change the required subtraction change | Keep the finding on the requirements deviation; disclose the red state and route a follow-up |

## Results & Parameters

### Configuration

```text
Required finding closure condition:
  "The exchange records an explicit adjudication of acceptance criterion N before
   finalization: either the author answers this finding and the reviewer records a
   disposition on the evidence, or an authoritative requirements reframe supersedes
   the criterion. The substitute path is not silently accepted."

Round 1 transition:   required finding open -> awaiting author -> next action author response
Adjudicated round:    accepted author answer (or verified reframe receipt) -> reviewer resolves
Terminal transition:  no active required finding -> complete, GO
Non-blocking records: factual imprecision, invariant validation step -> suggestion / informational finding
```

### Expected Output

- Round 1: one required finding that names both closure arms, plus non-blocking findings for
  factual slips.
- Author round: a plan update with an explicit adjudication section and an author answer that
  binds the finding.
- Next round: the finding resolved only after the answer or the reframe receipt is in the ledger;
  the exchange completes with GO.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Issue-plan review exchange (generalized) | Subtraction-only cleanup plan for an issue overtaken by an earlier merged change | Round 1 raised the required adjudication finding; the author added the resolution section and answered; round 2 resolved it; the exchange reached a complete GO with three accepted events. Read-only review context; see [notes](plan-review-disclosed-unsatisfiable-criterion.notes.md). |

## References

- [Author response provable authority binding](author-response-provable-authority-binding.md)
- [Planning: check if already shipped before writing a plan](planning-check-already-shipped-before-planning.md)
- [Planning: verify issue premise before implementing](planning-verify-issue-premise-before-implementing.md)
- [Review exchange role independence](review-exchange-role-independence.md)
- [Acceptance check receipt requires explicit success](acceptance-check-receipt-requires-explicit-success.md)
- [Validate both sides of a before/after comparison](before-after-comparison-baseline-validation.md)
