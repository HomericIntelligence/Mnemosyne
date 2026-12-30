---
name: empty-model-output-must-fail-not-placeholder
description: "Reject empty or whitespace model or subprocess output before it becomes a contract-validated success. Use when: (1) an adapter converts raw agent or command output into a result type that rejects empty text, (2) a fallback such as `text or \"(empty)\"` or a default sentinel makes empty output pass validation, (3) a multi-slot review or validation step can count an empty slot as complete, or (4) tests do not exercise an empty provider result at the stage boundary."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [contract-validation, empty-output, placeholder, fail-open, agent-output, retryable-failure, adapter, review-panel]
---

# Empty Model Output Must Fail, Not Fill a Placeholder

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Stop an adapter from turning empty model or subprocess output into a completed, contract-valid result with a synthetic placeholder. |
| **Outcome** | Operational. A review-panel adapter replaced empty participant text with `(empty)`, and the result contract accepted the slot as complete. A stage probe with two empty participants published one review and applied the approval label. |

A result type that rejects empty text protects the caller only when the adapter does not supply placeholder text before validation. An agent or subprocess can exit with success and no output. Treat that case as a failure of the producing step.

## When to Use

- An adapter converts raw model, agent, or subprocess output into a typed result that has a non-empty text rule.
- The adapter uses a fallback before construction, for example `text or "(empty)"`, `"[no output]"`, `"unknown"`, or a default sentinel.
- A step needs two or more independent slots, and an empty slot must not count as a completed participant.
- A review or validation path can publish or approve after malformed agent output.
- Tests validate the result type directly or use only non-empty response fixtures, but no test sends empty output through the stage or adapter boundary.
- A provider can exit with status 0 and empty standard output.

## Verified Workflow

### Quick Reference

```python
raw = run_provider(prompt)

# WRONG: placeholder satisfies the non-empty contract rule.
result = Result(raw_text=raw or "(empty)", completion_state="completed")

# RIGHT: map empty or whitespace output to a retryable failure.
if not raw or not raw.strip():
    panel = panel.record_failure(slot_key=slot_key, failure_class="empty_output", retryable=True)
else:
    result = Result(raw_text=raw, completion_state="completed")
    panel = panel.accept(result)
```

### Suggested Approach

1. Find each adapter boundary that turns external output into a validated result. Search near the constructor for `or "`, `strip() or`, default strings, and placeholder labels.
2. Apply the contract rule to the raw value before you construct the result. Test `not raw.strip()`, not only `raw == ""`. Keep the non-empty rule in the result type.
3. Record empty or whitespace output as a failure of the producing slot or step. Use the existing retry path and retry budget for that slot. Do not mark the slot complete.
4. Do not change the contract to accept empty text to make the adapter pass. Do not add a placeholder that the contract treats as real content.
5. Test at the boundary that owns the failure decision. Send an empty response and a whitespace-only response through the stage or adapter loop. For a multi-slot step, make every required slot empty. Assert that no result is accepted, the retry or failure path runs, and no publication, approval label, or count advance occurs.
6. Probe the behavior at the reviewed head. Use a small scripted responder that returns empty strings and drives the real stage loop. A green unit test of the result constructor does not prove that the adapter rejects empty output.
7. If an outer retry restarts the whole panel after a terminal slot failure, confirm that the failed slot is not treated as completed in the restarted round. Report that behavior separately from the empty-output rule.

Supporting evidence and the probe shape are in [notes](./empty-model-output-must-fail-not-placeholder.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ---------- | ---------------- | --------------- | ---------------- |
| Fill the contract field with `(empty)` | Replaced empty model text with a placeholder label so the result constructor would accept it. | The constructor accepted the slot as completed, the next slot started, and the stage published and approved with no substantive participant review. | A placeholder defeats the non-empty contract rule and turns producer failure into success. |
| Rely on the result type tests | Unit tests checked that the result type rejects empty text and accepts normal text. | The tests called the result type directly and never sent empty output through the adapter. The adapter had already replaced the empty value. | Test the adapter or stage boundary with empty and whitespace output. |
| Trust a successful process exit | Treated exit status 0 as proof that the provider produced usable text. | A provider can exit 0 with empty standard output. | Check the output content, not only the process status. |

## Results & Parameters

### Decision Table

| Produced output | Correct result |
| --- | --- |
| Empty string | Retryable failure for that slot or step. Do not construct a completed result. |
| Whitespace only | Retryable failure for that slot or step. |
| Non-empty text | Construct the result and continue. |
| Placeholder injected by the adapter | Remove it. Map the underlying empty value to failure. |

### Expected Output

- The failed slot does not become a completed participant or result.
- The stage follows its bounded retry or failure path.
- No review, thread decision, approval label, or completed-round count occurs from empty output.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private automation pipeline | Review of a multi-participant PR-review stage | [notes.md](./empty-model-output-must-fail-not-placeholder.notes.md) |

## References

- [Acceptance check receipt requires explicit success](./acceptance-check-receipt-requires-explicit-success.md)
- [Derived artifact gate non-vacuity](./derived-artifact-gate-non-vacuity.md)
- [Empty string field means absent, not malformed](./empty-string-field-absence-not-malformed.md)
- [PR review evidence discipline](./agents-pr-review-evidence-discipline.md)
