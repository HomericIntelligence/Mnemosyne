---
name: review-exchange-visible-content-excludes-role-marker
license: BSD-3-Clause
description: "Pass role-marker-free visible content to a review-exchange carrier prepare or render helper that prepends the canonical artifact marker. Use when: (1) the helper rejects input with a diagnostic that visible content cannot contain an artifact marker, (2) you draft visible plan or review text by copying the opening line of an already published carrier, or (3) you must select the exact content span that the helper hashes as the visible-content digest."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - review-exchange
  - issue-plan
  - carrier
  - role-marker
  - visible-content
  - prepare-plan
  - input-rejection
  - digest-binding
---

# Review Exchange Visible Content Excludes the Role Marker

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Give a review-exchange prepare or render helper the marker-free visible content it accepts, so the first preparation returns a ready operation with the intended visible-content digest. |
| **Outcome** | Operational: the helper prepends the canonical role marker itself and rejects supplied content that already contains a role marker. |
| **Verification** | verified-local — one carrier preparation rejected with the marker diagnostic, then succeeded after the marker line was removed; the fresh-snapshot re-preparation returned the same precondition digest and a byte-identical operation. |

## When to Use

Use this skill when these conditions apply:

- A review-exchange helper prepares or renders a canonical issue plan or issue review carrier, and its request has a visible-content or content field.
- You drafted the visible text from the opening lines of an already published carrier. A published carrier starts with the canonical role marker line, so the copied draft carries it too.
- The helper exits with code 1 and a diagnostic such as "Visible content cannot contain an Athena artifact marker."
- You must bind the exact visible byte span that the exchange stores as the visible-content digest for exact-readback publication.

## Verified Workflow

### Quick Reference

```text
prepare content = visible body only
  no role marker line
  no review-exchange carrier marker or fence
helper renders: role marker line + blank line + content + carrier marker + JSON fence
```

### Suggested Approach

1. Build the `content` or `visible_content` input from the plan or review body only. Omit the canonical role marker line that the published comment starts with. Omit the trailing carrier marker and its fenced envelope. The helper prepends the role marker and appends the carrier when it renders the operation, and it computes the visible-content digest over that complete visible span.

2. If the helper returns exit code 1 with a marker diagnostic, remove only the marker line or block that the diagnostic names, then prepare again against the same snapshot. Do not rebuild the snapshot and do not retry a forge write: this rejection happens before an operation exists.

3. Gate the write on the prepared operation, not on the draft. Keep the content identical between the first preparation and the fresh-snapshot re-preparation. Require the same precondition digest, the same operation digest, and a byte-identical body before the single create or update call.

4. Verify the published comment with the exchange readback verification command against a complete readback snapshot. The receipt must bind the prepared operation digest and the comment identity. Do not use a raw length comparison as the identity evidence when the body contains non-ASCII characters; the forge reports length in characters and the digest covers UTF-8 bytes.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | --------------- |
| Attempt 1 | Put the complete published-style text into the prepare request content field, starting with the canonical plan-issue role marker line. | The helper returned exit code 1 with "Visible content cannot contain an Athena artifact marker." The prepare path builds the visible content by prepending the role marker, and its guard rejects supplied content that already contains a role marker. | Pass the visible body only. The helper owns the role marker placement and the visible-content digest. |

## Results & Parameters

### Configuration

```text
Prepare request content:
  first line = the document title or heading, not a marker
  last line  = the final prose line, not a carrier marker or fence

Rejection diagnostic:
  Visible content cannot contain an Athena artifact marker.
```

### Expected Output

- The prepare call exits 0 with status `ready` and a non-null operation for the expected action (`create` or `update`).
- The fresh-snapshot re-preparation returns the same precondition digest, the same operation digest, and a byte-identical body.
- The publication verification returns `verified` with a receipt that binds the comment identity and the prepared operation digest.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Athena review-exchange | Issue-plan carrier preparation with the installed issue exchange helper | Rejection diagnostic and successful re-preparation are recorded in [notes](review-exchange-visible-content-excludes-role-marker.notes.md). |

## References

- [Forge exact-byte comment publication](forge-exact-byte-comment-publication.md)
- [Review exchange plan-only requirements rebind](review-exchange-plan-only-requirements-rebind.md)
- [Review exchange head-refresh carrier repair](review-exchange-head-refresh-carrier-repair.md)
