---
name: documentation-plan-status-marker-verification
description: "Verify a documentation plan's status-marker grading (Active, Partial, Planned) against the delivered code at the declared base and the live implementing issues. Use when: (1) an architecture or component-page plan marks each part Active, Partial, or Planned with an implementing-issue link, (2) a plan states that a capability exists only as a typed vocabulary or as delivered typed foundations at base, (3) a required marker is fixed while an optional finer grading is deferred to implementation time, or (4) a planned marker links an open implementing issue and the marker depends on that issue's live state."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - documentation
  - plan-review
  - architecture-docs
  - status-marker
  - planned-marker
  - partial-marker
  - typed-vocabulary
  - delivered-behavior
  - base-commit
  - issue-plan-review
---

# Documentation Plan Status Marker Verification

## Overview

| Field | Value |
| -------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Confirm that each Active, Partial, or Planned status marker in an architecture documentation plan matches the delivered code at the declared base commit and the live state of the implementing issue. |
| **Outcome** | Successful. An independent round-1 plan review re-derived the marker evidence at the base commit: a required Planned marker held because the named operation kinds existed only as typed vocabulary with no production consumer, delivered typed foundations supported an optional Partial grading, and the review kept its verdict with nonblocking notes only. |
| **Verification** | verified-local — the base anchor reads, the consumer-existence sweep, and the live issue-state reads were executed during one review session. |

## When to Use

- An architecture or component-page plan marks each part **Active**, **Partial**, or **Planned** and links an implementing issue for each marker.
- A plan states that at base a named capability or operation kind exists only as typed vocabulary (enum member, contract literal, schema constraint) with no delivered behavior.
- A plan states that typed foundations for a part are delivered and asks whether they earn a **Partial** marker.
- A plan fixes a required marker while it defers an optional finer grading to implementation time.
- A required marker links an issue, and the marker depends on that issue's live state or plan label.

## Verified Workflow

### Quick Reference

```text
marker claim       -> status (Active | Partial | Planned) + linked implementing issue
vocabulary sweep   -> at the base commit, grep every spelling of the named kind:
                      constant member name, string literal, and typed contract literal,
                      across production source, tests, and schema or migrations
definition sites   -> enum, contract class, schema CHECK constraint = vocabulary, not delivery
delivery evidence  -> production handler, dispatch branch, or executor consumer of the kind
live issue check   -> issue state and plan label; tracker child-status rows
required marker    -> unconditional; an optional finer grading may defer to implementation time
```

### Suggested Approach

1. **Bind the base commit before you read an anchor.** Confirm that the declared base is on the default-branch lineage. Read the cited files at that commit instead of in the working tree, because a checkout can sit on another branch or carry untracked files. Check each cited line range contains the stated members at both boundaries. A moved member or an off-by-one range is an evidence finding, not a wording issue.
2. **Sweep every definition spelling before you decide between vocabulary and delivery.** Search the base tree for the constant member name, the string literal (hyphenated form), and the typed contract literal for each named kind. Repeat the sweep over production source, tests, and schema or migration files.
3. **Treat definition sites as vocabulary, not behavior.** An enum member, a contract class literal, and a schema CHECK constraint accept or describe the value, but perform no behavior. A kind that appears only in these sites is a typed vocabulary: the **Planned** marker is correct even when the plan's summary names only some of the definition sites.
4. **Grade delivered behavior from a consumer.** Read production source for a handler, dispatch branch, or executor that consumes the kind. When no consumer exists, keep **Planned**. When delivered modules exist and bind to the capability (a decision or coordination module, an evidence or completion contract, an authority role enforced by the storage adapter), the foundations support a **Partial** marker.
5. **Confirm the live implementing-issue state.** Read the implementing issue's state and labels and the tracker's child-status rows. A Planned marker that links an open, plan-blocked issue agrees with the code evidence; a closed or delivered issue contradicts the marker and needs a finding.
6. **Accept a deferred optional grading only with an unconditional required marker.** A plan may fix the required marker and defer whether delivered foundations also earn a Partial marker to implementation time. Accept that deferral when the required marker does not depend on the deferred choice and the foundations are verified at base. Do not demand an optional marker be fixed in the plan; the issue named only its required marker.
7. **Record location imprecision as a nonblocking note.** When the plan says the vocabulary exists "only" in one definition site but another site (contract class, schema constraint) also defines it and no marker changes, raise one nonblocking FYI finding with both locations. Do not raise a required finding.
8. **State the marker evidence in the review.** Record each marker with the base anchors that prove definition or delivery, the consumer sweep result, and the live issue state.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | -------------- | --------------- |
| Grep only the declared constant member name | Searched the base tree for the enum member identifier to decide whether the operation kinds had delivered behavior | Found only the enum definition and missed the contract literal classes and the schema CHECK constraint that also accept the value | Search every spelling of the kind — member name, string literal, contract literal — across source, tests, and schema before you classify the surface |
| Count schema acceptance as delivered behavior | Treated a schema CHECK constraint that accepts the operation kind as proof the capability was delivered | The constraint accepts a stored value and no production handler or executor consumes the kind; counting it as delivery overstates the marker as Active or Partial | Grade delivered behavior from a production consumer, not from a type declaration, contract class, or schema constraint |
| Demand the optional marker be fixed in the plan | Weighed a required finding because the plan left the Partial grading of delivered foundations to implementation time | The required marker was unconditional and the foundations were verified at base; the issue named only the required marker, so the demand would invent an acceptance criterion | Accept a deferred optional grading when the required marker is unconditional and the foundations are verified |
| Treat a narrow definition-site parenthetical as a plan defect | The plan stated the kinds exist only as typed vocabulary "outside the scalar definitions" while contract literals and a schema constraint also defined them | The operative claim held and no marker changed; a required finding would block a correct plan on wording | Record a location imprecision that changes no marker as one nonblocking FYI finding with both locations |

## Results & Parameters

### Configuration

```yaml
marker_claims:
  status: "Active | Partial | Planned"
  implementing_issue_link: "<issue>"
base_checks:
  lineage: "git merge-base --is-ancestor <base> origin/<default-branch>"
  anchor_read: "git show <base>:<path> | sed -n '<start>,<end>p'"
  spellings: ["<CONSTANT_MEMBER>", "<string-literal>", "<contract-literal>"]
  sweep: "git grep -n <spelling> <base> -- <source> <tests> <schema>"
delivery_check:
  consumer: "production handler, dispatch branch, or executor consumer in source"
live_check:
  issue_state: "open | closed"
  plan_label: "for example plan-blocked or plan-go"
  tracker_rows: "child-status inventory"
```

### Expected Output

- One disposition per marker: confirmed, contradicted, or optional-and-deferred.
- The exact base anchors that prove definition versus delivered behavior.
- The consumer sweep result for each kind that the plan calls typed vocabulary.
- The live state and plan label of each linked implementing issue.
- One nonblocking FYI finding for a non-impacting location imprecision, if present.
- No invented requirement to grade an optional marker in the plan.

## Verified On

| Project | Context | Details |
| -------- | --------- | ------- |
| One documentation-wave review session | Independent round-1 issue-plan review of one component architecture page | [notes](documentation-plan-status-marker-verification.notes.md) |

## References

- Related skills: [documentation-state-machine-consistency-review](documentation-state-machine-consistency-review.md), [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md), [identifier-citations-source-lookup](identifier-citations-source-lookup.md)
