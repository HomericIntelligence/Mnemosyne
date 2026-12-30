---
name: review-exchange-visible-content-excludes-marker
description: "Prepare visible content for the review-exchange issue adapter so the helper owns the artifact marker. Use when: (1) prepare-plan or prepare-review rejects content with 'Visible content cannot contain an Athena artifact marker.', (2) an author reuses prose from a published sibling plan or review comment whose rendered body starts with an artifact marker, (3) visible content would otherwise include a plan-issue, issue-review, reviewed-plan, finalize-plan, or state-carrier marker."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - review-exchange
  - issue-plan
  - visible-content
  - artifact-marker
  - protocol-rejection
  - prepare-plan
  - carrier-prepare
---

# Review Exchange Visible Content Excludes the Artifact Marker

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Pass the visible content for an issue-plan carrier to the review-exchange issue adapter without a helper-owned artifact marker, so the preparation returns a ready operation. |
| **Outcome** | Successful. The helper rejected marker-bearing visible content with exit code 1. After removal of the leading artifact marker line, the same content prepared as a ready create operation and the publication verified. |
| **Verification** | verified-live in one plan-exchange publication: marker-bearing content was rejected at prepare-plan, the stripped content re-prepared byte-identically on a fresh snapshot, and verify-publication returned verified. |

## When to Use

- `prepare-plan` or `prepare-review` exits 1 with `Visible content cannot contain an Athena artifact marker.`
- The author copies visible prose from a published sibling plan or review comment as the content input. The published comment is rendered output and starts with the helper-owned marker line.
- The proposed visible content contains any artifact marker line: the plan-issue marker, the issue-review marker, the reviewed-plan source-token line, the finalize-plan marker, or the review-exchange state-carrier marker.

## Verified Workflow

### Quick Reference

```text
content input = visible document only, starting at the level-1 heading
marker lines  = zero; the helper adds the artifact marker to the prepared body itself
rejection     = exit 1, protocol error, no operation and no forge write; remove the marker line(s) and prepare again
```

### Suggested Approach

1. Treat a published plan or review comment as rendered output, not as the content input. The published body starts with the helper-owned marker line. Copy the visible prose from the first Markdown heading down.
2. Remove every artifact marker line from the proposed content. The adapter scans the complete visible content, so a marker line anywhere in the text triggers the same rejection, not only a marker at the beginning.
3. Keep the helper's placement and identity rules. On rejection, remove the marker line(s) and call the same prepare command again. Do not alter the marker text to bypass the guard; the helper owns the single top-level marker in the prepared body.
4. Confirm the prepared result reports `ready` and the prepared body begins with the marker line exactly once before the create or update POST.
5. Continue the normal prepare flow after the correction: a fresh snapshot, a byte-identical re-prepare, the single forge operation, readback, and publication verification. The rejection occurs before the helper prepares an operation, so no precondition is consumed and no forge write can leak.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Copy the published sibling plan comment as content | Reused the rendered body of a published sibling plan comment, which begins with the helper-owned artifact marker line, as the prepare-plan content input | The helper rejected the request with exit code 1 and the diagnostic `Visible content cannot contain an Athena artifact marker.` It adds the top-level marker itself | Start the content input at the first Markdown heading. Leave marker placement to the helper |

## Results & Parameters

### Configuration

```text
prepare-plan request fields:
  snapshot -> current issue snapshot from the canonical snapshot producer
  content  -> visible prose only; zero artifact marker lines
  event    -> scope targets plus empty responses for an initial plan
```

### Expected Output

- Rejected input: exit code 1, one diagnostic on standard error: `Visible content cannot contain an Athena artifact marker.` No prepared operation is returned.
- Accepted input: exit code 0, canonical JSON with `status: ready`, one `create` or `update` operation, and a generated body that starts with the artifact marker line exactly once.
- Applies to plan and review carriers on the issue surface: each helper inserts its own top-level marker and rejects visible content that already carries one.

## Verified On

- An issue-plan review-exchange publication in a documentation-architecture workflow: the first prepare-plan call rejected marker-containing content, the stripped content re-prepared byte-identically on a fresh snapshot, and the create operation's readback verified.

## References

- [Review exchange plan-only requirements rebind](review-exchange-plan-only-requirements-rebind.md)
- [Review exchange terminal carrier sole publisher](review-exchange-terminal-carrier-sole-publisher.md)
