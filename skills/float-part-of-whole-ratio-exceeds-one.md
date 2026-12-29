---
name: float-part-of-whole-ratio-exceeds-one
description: "Keep a part-of-whole float ratio at or below 1 when the part and the whole are summed in different ways. Use when: (1) a database check rejects a utilization or coverage ratio such as 1.0000000000000002, (2) one total uses Python sum() and the other uses a += loop, (3) an idle or remainder value is slightly negative, or (4) you write a check constraint or assertion with an upper bound of 1 on a computed ratio."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [floating-point, compensated-summation, python, ratio, utilization, check-constraint, rounding, clamp]
---

# Float Part-of-Whole Ratio Exceeds One

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make a computed part-of-whole ratio obey its bound of 1. |
| **Outcome** | Successful. A behavior test failed with `1.0000000000000002` before the fix and passed after it, and production accepted the data. |

## When to Use

- The part is a subset of the whole, so the true ratio cannot exceed 1, but the computed ratio does by one float step.
- The two totals are accumulated by different code: `sum()` for one, a `+=` loop for the other.
- A fully busy, fully covered, or all-selected case fails, and partial cases pass.

## Verified Workflow

### Quick Reference

```python
v = [0.1, 0.2, 0.3]
loop = 0.0
for x in v:
    loop += x
loop / sum(v)          # 1.0000000000000002 on Python 3.12+

part = min(part, whole)  # clamp at the point where the part is final
```

### Suggested Approach

1. Python 3.12 and later use compensated summation in `sum()` for floats. A `+=` loop does not. Equal inputs can give different totals.
2. Fix it in one of these ways:
   - accumulate both totals in one loop with plain `+=`, so that adding non-negative terms cannot put the subset total above the whole;
   - use `math.fsum` for both;
   - clamp the part to the whole before you derive the ratio and the remainder.
3. Clamp the part, not only the ratio, so that `whole - part` cannot be negative.
4. In the test, use inputs that round apart, such as `0.1, 0.2, 0.3`. Whole numbers or equal halves pass before the fix.
5. Expect the failure in batches: one bad row can reject the whole transaction. If the sender retries that batch for ever, later data stops too.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trust the subset argument | Assumed `busy <= allocated` because busy time was a subset of allocated time | The argument holds for exact numbers, not for two different float summations | Sum both the same way or clamp |

## Results & Parameters

### Configuration

```text
invariant: 0 <= part <= whole
apply:     part = min(part, whole)   # before ratio and remainder
```

### Expected Output

- The fully used case gives exactly `1.0` and a remainder of exactly `0.0`.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production telemetry service | GPU utilization rollup, Python 3.12 | A check constraint rejected `1.0000000000000002` |

## References

- [Python 3.12 `sum()` change](https://docs.python.org/3/whatsnew/3.12.html)
