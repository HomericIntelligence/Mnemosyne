---
name: state-enforced-reconcile
license: BSD-3-Clause
description: "Keep an enabled-state field enforceable across every reconcile path. Use when a system stores rows with a state field (e.g. enabled versus parked) and a repair loop, an ensure pass, or an installer reconciles those rows — so a parked row is never silently re-armed and its configuration is kept."
category: architecture
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - state-field
  - reconcile
  - repair
  - config-projection
  - restart-verification
  - false-positive
---

# State-Enforced Reconcile

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-15 |
| **Objective** | Keep the documented enabled state of a resource enforceable in every reconcile path, so a parked resource stays parked and its configuration is retained. |
| **Outcome** | Operational decision procedure. |
| **Verification** | verified-local — a 12-row / 4-enabled fixture was checked against every path in the source session; no CI run of the lesson itself. |

## When to Use

- A registry of rows carries a state field that enables or disables the row.
- One or more reconcile paths read the same registry: a repair loop, an ensure/repair pass, an installer, or an ssh-block projection.
- A restart of one user's resource shares a listener port with another user's live instance.

## Verified Workflow

### Quick Reference

```bash
# The enabled predicate, applied identically in every path that reads the registry
[ "$row_state" = "enabled" ] || continue

# A projection that keeps parked rows and their config
for row in retained_rows_including_parked; do
    emit_config_for($row)
done
```

### Suggested Approach

1. Define the enabled predicate once (e.g. `state == "enabled"`).
2. Apply the same predicate in every path that reads or reconciles the registry: the repair loop, the ensure/repair pass, the config projection, and any installer or plugin that picks a row.
3. Keep a separate view of all retained rows for projections and port reuse. Do not drop parked rows from a config the user still needs.
4. Verify a per-user restart as the owner of the resource, not by a probe of a shared endpoint. A shared-port probe can hit another owner's live listener and report success for a restart that failed.
5. Check both sides of the contract: every enabled-filtered path skips a parked row, and a re-enable path merges the row back to the enabled state without losing its port or alias.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | --------------- | --------------- | ---------------- |
| 1 | Park a row by setting a non-enabled state, then let the repair loop honor the state | The repair loop ignored the field and probed and re-armed the parked row on the next pass | The reconcile loop must filter; the field alone does not disable anything |
| 2 | Probe a shared endpoint to confirm a restart of one user's resource | The probe hit another owner's live listener; the restart failed but the probe reported success | Verify a per-user restart as the owner of that resource |
| 3 | Rebuild the config block from enabled rows only | A parked row's alias disappeared from the block | Build projections from retained rows so parked aliases survive |

## Results & Parameters

### Configuration

```yaml
# In the registry, per row
state: enabled   # the only value that enables a row
state: parked    # any other value is the parked value
```

### Expected Output

- Every reconcile path skips a parked row and reports no work for it.
- A re-enable run re-arms the row, keeps its port, and rebuilds its config.
- Config projections keep parked rows so their aliases survive.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| One private tooling project | A 4-enabled / 8-parked fixture against the repair loop, the ensure pass, and the config projection; a shared-endpoint restart probe false-positive reproduced. | [notes](./state-enforced-reconcile.notes.md) |

## References

- [Related-skill notes](./state-enforced-reconcile.notes.md)
