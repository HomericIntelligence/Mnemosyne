---
name: release-same-content-new-version-activate-noop
description: "Re-release an unchanged candidate under a new version label when the release identifier excludes the version. Use when a cutover passes but the recorded stack version stays old and the publish check expects the new one."
category: tooling
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags:
  - release
  - cutover
  - version-label
  - release-identifier
  - activation
  - idempotent
---

# A Version-Only Re-Release Is a No-Op for Activation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Publish a second version label for a candidate that is already live, without a new build. |
| **Outcome** | Operational. The cutover ran, the live record kept the old version, and the publish check refused until the record was rewritten once with a backup. |

## When to Use

- A published release exists on an older candidate, and a later candidate is already live. The owner wants the next version label on the live candidate.
- The release identifier is derived from content and does not include the version string.
- The cutover step ends with "not confirmed" and reports the old stack version against the expected new one, but health, the active pointer, and the gateway record already name the candidate.
- The publish command refuses because the live stack version differs from the expected one.

## Verified Workflow

### Quick Reference

```text
1. Compare the live record version with the new manifest version. If both
   carry the same identifier, activation treats the change as "unchanged".
2. Check the serving facts (health, pointer, gateway record, front worker).
   If they match the candidate, the swap itself is complete.
3. Copy the live record to the evidence directory. Then write the new
   manifest's canonical bytes with the system's own atomic write function.
   Check that the identifiers are equal before the write.
4. Resume the driver from the cutover step. Done steps are skipped.
```

### Suggested Approach

- Reuse the system's own serializer and atomic writer. Do not edit the record by hand.
- A hand write to a production record needs the owner's explicit approval. Ask once, with the exact change and the backup path. An automated permission check can block the write; do not retry it in another form.
- A fresh release run needs a new plan and new evidence directories. The prior-release inputs must name the published release asset, not the earlier draft.
- File a tracking issue: activation should write the record when only the version differs, or the checks should compare identifiers and log the version difference.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Re-run the cutover | Resume the step after the observation wait ended. | Activation skipped the record, so the version stayed old. | A re-run cannot fix a no-op; change the cause. |
| Typed activate with the new manifest | Rely on the activate command to refresh the version. | It returns early when the identifiers are equal. | Only a direct canonical write changes a version-only record. |

## Results & Parameters

### Configuration

- Precondition for the write: the live record and the new manifest have the same identifier.
- Mode of the written file: owner read and write only (0600).
- Evidence: the backup copy of the old record and the cutover output that reports the version mismatch.
