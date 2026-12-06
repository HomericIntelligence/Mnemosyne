---
name: producer-ordered-capped-list-for-consumer
license: BSD-3-Clause
description: "Fix a consumer that truncates a producer's list with a fixed cap and silently drops later rows. Use when: (1) a producer emits rows of different kinds in one capped list, (2) a dashboard cell goes empty gradually as one kind of row grows, (3) the consumer is an older release that cannot be redeployed, or (4) you suspect the transport before you checked row counts."
category: debugging
date: 2026-12-02
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [truncation, fixed-cap, producer-consumer, ordering, dashboard, compatibility]
---

# Order and Bound the Producer's List for a Capping Consumer

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Keep the rows that a consumer needs when the consumer keeps only the first N rows. |
| **Outcome** | Operational. A dashboard cell went empty over several days while a low-value row kind grew. Ordering the needed rows first and bounding the low-value kind restored the cell. |

## When to Use

- One list holds rows of different kinds, and the consumer applies a fixed cap.
- A view loses data slowly, not at once, as one kind of row increases.
- The consumer is an older release that you cannot redeploy now.

## Verified Workflow

### Quick Reference

```text
1. Count rows per kind per day. Look for decayed daily row counts and growth in distinct values.
2. Compare total rows with the consumer cap. Total > cap means truncation.
3. Fix the producer, not the consumer:
   - order rows so the kind the consumer needs most comes first
   - bound the low-value kind (keep the newest N, or aggregate)
4. Check the consumer view after the next producer cycle.
```

### Suggested Approach

1. Do the row-count check before you blame the transport. Dropped transport data looks like a flat gap; truncation looks like a slow decay.
2. Find the consumer cap from its code or from the largest list that it ever shows.
3. Change the producer so the needed rows always fit under the cap.
4. Do not rely on a consumer change. An older release keeps the old cap.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Debug the transport | Looked for lost messages. | The messages arrived. The consumer cut them. | Count rows first. |
| Raise the consumer cap | Planned a consumer change. | The old release stays in service. | Fix the producer. |

## Results & Parameters

```yaml
producer_list:
  order: [needed_kind_first, low_value_kind_last]
  low_value_bound: newest_N_or_aggregate
consumer_cap: unchangeable_in_this_release
```

## References

- [Bounded listing cap in a control loop](bounded-listing-cap-control-loop-degrade.md)
