---
name: model-family-prefix-dispatch-tables
description: "Keep a prefix-keyed dispatch table (model id -> driver, script, or flag set) scoped to the intended model family generation, and route out-of-scope model ids to an honest missing resolution instead of a same-prefix driver. Use when: (1) a CLI dispatch table maps a model id to a per-family driver, (2) a model family has first-gen and second-gen members under one bare shared name prefix, (3) the driver carries constants, flags, or parsers that are specific to one generation."
category: tooling
date: 2026-12-07
version: "1.0.0"
user-invocable: false
tags: [model-family, dispatch, routing, prefix-key, guard, cli]
---

# Model Family Prefix Dispatch Tables

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Prevent a prefix-keyed model dispatch table from silently routing a first-generation model id to a second-generation driver that carries incompatible constants, flags, or parsers. |
| **Outcome** | Operational. A bare family-name prefix that matched both generations of a two-generation family was keyed on the generation boundary instead. Out-of-scope first-generation ids now fall through to the honest missing resolution, and a guard test asserts both the positive and the negative cases. |

## When to Use

- You add, edit, or audit a table that resolves a model id to a driver, script, or flag set.
- A model family has first-gen and second-gen members that share one bare name prefix, with different checkpoints, different parsers, or a different flag contract.
- A dispatched driver carries campaign constants, engine flags, or parser contracts that are specific to one generation of the family.

## Verified Workflow

### Quick Reference

```bash
# The key must be the generation-scoped prefix, never the bare shared name.
FAMILY_DRIVERS = {
    "family-2-generation": "family_2_driver.py",
}
```

```python
# Guard test — both directions, kept with the existing driver-resolution tests.
assert resolve_driver("family-2-small", None).path.name == "family_2_driver.py"
assert resolve_driver("first-gen-member", None).status == "missing"
```

### Suggested Approach

1. **Inventory the family** before you touch the table: which ids exist, which driver each generation uses, and whether the drivers differ in flags, parsers, or constants. The bare shared name of a two-generation family is the risk surface.
2. **Key the table on the generation-scoped prefix** — the prefix that includes the generation boundary — never on the bare shared name that spans generations. A bare shared-name key makes every first-generation id match the second-generation driver, and the misroute is silent: no exception, just a driver with incompatible constants executing.
3. **Keep the fallback honest.** An id that matches nothing must resolve to the same explicit missing/unsupported state it already reports for unknown ids — not to a best-effort driver.
4. **Add a guard test in both directions**: one positive case that the intended generation routes to the intended driver, and negative cases that every other member of the family resolves to missing. Keep the test in the same file as the existing driver-resolution tests.
5. **Do not rename ids or parsers to force the misroute away.** The ids already distinguish the generations, and parsers encode a documented contract for one generation — each is correct as-is. The defect lives in the routing key. Only rename when the ids themselves are misnamed for a recorded or storage reason, see [logical-model-family-rename-with-storage-exceptions](logical-model-family-rename-with-storage-exceptions.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Bare family-name prefix as the table key | Keyed the dispatch table on the bare shared name (e.g. `"family-name"`) so every generation of the family resolved to a single driver. | The first-generation ids matched the second-generation driver and silently used its constants and flags. No exception raised; the routing was not observable until the run could not complete. | Key the table on the generation-scoped prefix. Assert the positive and the negative cases in one guard test. Only family-scoped drivers should ever receive the intended generation's ids. |

## Results & Parameters

### Configuration

```yaml
table_key: family-<generation>   # generation boundary included in the key
fallback: honest-missing          # unmatched id -> status "missing"
guard_test: both-directions       # positive route + negative missing assertions
```

### Expected Output

- The intended generation resolves to its intended driver (file exists).
- Every other member of the family resolves to status `missing` — never to a same-prefix driver.
- The guard test passes for both directions; the fallback case is covered by the same test file that covers the table.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Benchmark wrapper (generic inference-serving CLI) | A prefix-keyed driver table for a two-generation model family | Bare family-name prefix key silently routed first-gen ids to the second-gen sweep driver; keying on the generation boundary and adding the negative assertions resolved the routing. See [model-family-prefix-dispatch-tables.notes.md](model-family-prefix-dispatch-tables.notes.md) for the mechanism detail. |

## References

- [Logical Model Family Rename With Storage Exceptions](logical-model-family-rename-with-storage-exceptions.md) — keep recorded names and physical paths separate from live references when a family is renamed.
