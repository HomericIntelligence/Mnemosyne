---
name: previous-release-phase-gate-xfail-rebind
description: "Retire a strict-xfail older-reader compatibility test when its plan phase gate is satisfied: the previous release now contains the new value, so the test must be re-pointed, not silenced. Use when (1) a plan section gates a shipment or a change on the N-1 release containing a value or field, (2) the behavior test for that gate is marked xfail because the old reader rejects the new value, and (3) the N-1 release now contains the value."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - previous-release
  - cross-release
  - strict-reader
  - xfail
  - phase-gate
  - compatibility
license: BSD-3-Clause
---

# Previous-release phase-gate xfail rebind

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Keep an older-reader compatibility test honest when the phase gate that quarantined it is satisfied |
| **Outcome** | Operational. A strict xfail test that gated a shipment on the N-1 release now runs strict and proves the N-1 reader loads the production context with the new value |

## When to Use

- A plan or a review section gates a change on the previous release (N-1) containing a value or field, and the behavior test for that gate is marked xfail (or raises an expected error) because the old reader rejects the value.
- The N-1 release now contains the value and the shipment gate is ready to retire.

Do not use this skill for:

- A compatibility test whose old reader rejects input that the old release would never receive; that is a synthesized-input question. Use [previous-release-test-synthesized-input](previous-release-test-synthesized-input.md).
- An xfail that is unrelated to a plan gate, or that tracks an old release that does not contain the value in the shipped context.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the gate text in the plan for the change: the N-1 release must contain the feature.
# 2. Confirm the N-1 release actually contains the feature (grep its source).
# 3. Confirm the shipped file keeps the new value (do not delete it).
# 4. For the peer reader, find its strictest unrelated shape requirement on the shipped file.
# 5. Write the test: keep the value, sanitize only to the reader's strictest shape, drop the xfail.
# 6. Run the test strict. Expected: PASSED. Any other outcome is a fail-closed result, not a pass.
```

### Suggested Approach

1. **Read the gate text.** A plan gate for a newer value says that the change ships only when the N-1 release contains that value or no N-1 reader can run. Record the gate in the commit and the PR.
2. **Check the N-1 release, not the tag label.** Grep the N-1 release's source for the value or field. A release date alone proves nothing; a feature can land in a later promotion of the same tag.
3. **Confirm the shipped context keeps the value.** The gate test must prove that the N-1 reader loads the production context including the new value. Deleting the value is the old behavior, not a passing gate.
4. **Find the strictest unrelated requirement of the N-1 strict reader.** The old release keeps its own installed tree and its strict reader requires its own shape. The shipped file may fail for an unrelated reason (for example, a required bound that the current writer no longer emits). Apply the same sanitization pattern the repo's sibling compatibility tests already use: write a copy of the shipped file with the missing bounds set together, and keep the new value.
5. **Rebind the test.** Point the test at the N-1 release (or the release that contains the value), write the sanitized copy, keep the value, run the strict reader, and assert the loaded context is ok. Remove the xfail mark and its expected-error helper class with the change.
6. **Run the test strict and check the evidence.** The expected outcome is `passed`. A pass recorded without dropping the xfail is not a gate result; `strict=True` xfails report XPASS as a failure. An unexpected fail is evidence of a real regression or a wrong sanitization, never a reason to restore the mark.
7. **Keep the test honest.** Add one line that names the peer release in the docstring if the peer changes, and record in the commit that the gate is retired, so a future reader can tell that the change was deliberate.

When the gate is not yet satisfied (the N-1 release still rejects the value), leave the xfail in place, record the gate, and do not edit the test. When the shipped context no longer carries the value (for example, the layout moved), update the test to the new shipped shape and rerun; do not keep the value and the xfail together.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Swap the peer release in place and leave the xfail mark in place | The expected-error helper requires the old error shape; the test then XPASSES (fails the suite) or passes for the wrong reason without proving the new value loads | Remove the xfail with the peer swap, and assert ok-not-rejected |
| 2 | Swap the peer and the value, deleting the new value from the shipped copy to make the test pass | The test proves the old behavior, not the gate; the gate becomes silently vacuous | Keep the new value; sanitize only the strictest unrelated shape |
| 3 | Swap the peer only, without a sanitized copy | The N-1 strict reader fails the shipped file for an unrelated reason (for example, both bounds are required), so the gate test fails with a wrong error or passes for the wrong reason | Find the peer's strictest unrelated requirement; sanitize the copy to that shape |

## Results & Parameters

### Configuration

```yaml
phase_gate_rebind:
  gate: plan section that names the N-1 release requirement
  peer: the release that contains the value (confirm by grep, not by tag)
  sanitize: copy the shipped file; set the strictest unrelated bound together with its partner
  verify: run the strict reader; expected passed; unexpected fail is a defect
  record: retire the gate in the commit and the PR; do not keep the xfail
```

### Expected Output

- A passing strict-reader test that proves the N-1 release loads the production context including the new value.
- No xfail mark and no expected-error helper class for the retired gate.
- A commit that names the retired gate, the peer release, and the sanitization rule.
- Any unrelated peer requirement is recorded as part of the sanitization.

## Verified On

| Project | Context | Details |
| ------- | --------- | --------- |
| An internal multi-model deployment context | A layout gate shipped with a shared-node placement value; the older strict reader quarantined the gate with a strict xfail; the N-1 release later contained the value | The gate was re-pointed at the N-1 release with a sanitized copy and the old xfail retired. See [notes](previous-release-phase-gate-xfail-rebind.notes.md). |

## References

- [previous-release-test-synthesized-input](previous-release-test-synthesized-input.md) — what a failing older-reader test means before you report a break
- [ci-label-gated-pull-request-start-fail-closed](ci-label-gated-pull-request-start-fail-closed.md) — gates and their fail-closed behavior
