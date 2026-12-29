---
name: forge-published-body-digest-binding
description: "Bind publication digests to the exact body form that the forge stores. Use when: (1) a helper prepares an issue body and computes marker, body, or operation digests that an exact readback must match, (2) every authorized issue-body update returns unknown_outcome with a readback mismatch although the visible body is correct, (3) the live body differs from the prepared body by one final line feed, or (4) one provider stores a normalized body form and you must select the correct normalization boundary."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [forge, issue-body, final-line-feed, provider-normalization, digest-binding, exact-readback, preparation-boundary, finalization, unknown-outcome]
---

# Forge Published-Body Digest Binding

## Overview

| Field | Value |
| ------- | --------- |
| **Date** | 2026-12-29 |
| **Objective** | Prepare an issue body and its digests in the exact form that the forge stores, so that an unchanged readback verifies and every other body change remains a mismatch. |
| **Outcome** | Successful. The helper computes the marker digest, the body digest, and the operation digest over the provider-published body form. The readback comparison stays byte-exact. |

## When to Use

Use this skill when one or more of these conditions apply:

- A helper prepares an issue body and calculates marker, body, or operation digests. An exact readback compares the stored body with the prepared body.
- Every authorized issue-body update returns `unknown_outcome` with a readback mismatch, although the visible body is correct.
- The stored body equals the prepared body without its final line feed. The live digest and the prepared digest differ by one byte.
- You must decide where a provider-specific normalization belongs. The readback comparison is a safety control and must not change.

## Verified Workflow

### Quick Reference

```python
def publication_form(value: str, provider: str) -> str:
    """Return the exact body form that the provider stores."""
    if provider == "github":
        return value.removesuffix("\n")
    return value
```

Apply `publication_form()` to every body input before you calculate a digest. Keep the readback comparison exact.

### Suggested Approach

1. Diagnose a one-byte readback mismatch before you change any code. Compare the prepared body and the live body by length, common prefix, and tail bytes. If the live body equals the prepared body without one final line feed, the provider normalized the stored form. Do not use a general whitespace comparison.

2. Add one provider-aware publication-form function at the preparation boundary. Remove only one generated final line feed for the provider that has evidence of this behavior. Use a suffix-only operation such as `removesuffix("\n")`. Do not use `rstrip()`, a regular expression, or general whitespace normalization. Return the input unchanged for every other provider.

3. Apply the function to the canonical marker template and to the rendered body before every digest calculation. The marker-template digest (`F`), the body digest, and the operation digest must bind the same publication form. Do not calculate a digest over the pre-normalized form.

4. Confirm that the marker self-check is valid for both forms. The check rebuilds the template from the body with the placeholder `F` value. For an unterminated final line, the marker is at the body end. For a terminated final line, the body keeps the final line feed in the rebuilt template. Test both cases.

5. Leave the readback comparison, the source derivation, the marker validation, and the size-limit check unchanged. The readback comparison must continue to reject every other body change. The source derivation must continue to split the prepared body at the marker separator.

6. Keep every provider without evidence unchanged. Select the provider from the validated target field. Do not add a normalization branch for a provider that has no observed stored-body difference.

7. Update each contract document that states which body form the digests bind. Add the provider-specific form to each document. Do not change pinned literals such as the marker template.

8. Prove the behavior with focused tests. Use exact test names, or confirm that the collected set includes each new test. Prove these items:
   - The prepared body for the normalizing provider has no final line feed and ends with the marker.
   - The marker digest validates the exact live body.
   - The prepared body digest equals the digest of the simulated stored body.
   - An unchanged readback returns `verified` and permits deletion of only the sealed source comments.
   - A different content byte, one added final line feed, two added final line feeds, and a removed non-terminal blank line each return `unknown_outcome` with the readback-mismatch diagnostic, no operation, and an empty deletion allowlist.
   - A provider without the normalization keeps its final line feed and returns `verified` on an exact readback.
   - The new provider-form test fails when you remove the fix.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Attempt 1 | Remove the final line feed from the live readback, or compare both bodies after whitespace trimming. | The readback comparison is the safety control. A relaxed comparison accepts other body drift and removes the detection of a changed body. | Normalize only at the preparation boundary. Keep the readback comparison byte-exact. |
| Attempt 2 | Calculate `F`, the body digest, and the operation digest from the body with the generated final line feed. | The provider stores the body without that line feed. Every authorized update returns `unknown_outcome` with a readback mismatch, and the prepared and live digests differ by one byte. | Calculate every digest from the exact provider-published body form. |
| Attempt 3 | Use the existing happy-path fixture that assigns the prepared body directly to the live snapshot. | The fixture simulates the prepared form, not the provider form. It passes before and after the fix and cannot detect the defect. | Simulate the provider-stored body in a new test. Confirm that the test fails before the fix. |
| Attempt 4 | Select the new tests with a short `-k` substring such as `finalize`. | The filter matched only existing tests. The run reported success although it did not collect the new `finalization` tests. | Use exact test names, or check that the collected set includes each new test. |

## Results & Parameters

### Configuration

- Provider with observed normalization: GitHub issue bodies lose one final line feed when the provider stores them.
- Operation: suffix-only removal of one `"\n"`. No other byte changes.
- Digest inputs: the marker template and the rendered body, both after the publication-form function.
- Other providers: unchanged input bytes.

### Expected Output

- The prepared body for the normalizing provider has no final line feed.
- `F`, the body digest, and the operation digest match the stored body.
- An unchanged readback returns `verified`. The deletion allowlist contains only the sealed source comments.
- Each body mutation returns `unknown_outcome` with the readback-mismatch diagnostic, no operation, and an empty deletion allowlist. Do not retry.
- A provider without the normalization keeps the generated final line feed.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private issue-planning helper (privacy-generalized) | Finalization body preparation and exact readback with a simulated GitHub stored body; focused unit tests and a regression-before-repair run | See [forge-published-body-digest-binding.notes.md](forge-published-body-digest-binding.notes.md). |

## References

- [GitHub REST API: Issues](https://docs.github.com/en/rest/issues/issues) — update an issue body.
- Related skill: [forge-exact-byte-comment-publication](forge-exact-byte-comment-publication.md) — write-path byte discipline when local tooling adds or removes a final line feed.
- Related skill: [documentation-github-issue-final-report-live-body](documentation-github-issue-final-report-live-body.md) — live issue-body rewrite workflow with provider normalization.
- Related skill: [review-exchange-head-refresh-carrier-repair](review-exchange-head-refresh-carrier-repair.md) — parse-side removal of one extra final line feed from a forge-read carrier.
