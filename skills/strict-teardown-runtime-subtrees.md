---
name: strict-teardown-runtime-subtrees
license: BSD-3-Clause
description: "Enumerate every runtime creator of a validated tree before writing a strict teardown. Use when a cleanup helper refuses unexpected subdirectories inside a tree that a long-running component creates at runtime."
category: architecture
date: 2026-12-14
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [architecture, teardown, cleanup, strict-validation, ownership, lifecycle, runtime-state, filesystem, design]
---

# Strict Teardown Must Enumerate Runtime-Created Subtrees

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-14 |
| **Objective** | Keep a strict teardown helper from refusing legitimate runtime-owned state inside the tree it validates. |
| **Outcome** | Operational. The teardown now removes the validated runtime-owned subtree with the run's other owner-scoped state, and green CI confirms the change. |

## When to Use

- A bounded one-shot validation run creates control state in a prepared tree: a run-specific directory, an isolated scratch tree, or a short-lived lease tree.
- A long-running runtime component writes subdirectories inside the same tree during the run: caches, lease metadata, slot files, history, events, plans, or enrolled work items.
- A strict teardown helper validates the tree (owner-only, real directory, not group/world-writable, not a symlink) and removes only the entries it knows about. The strict helper raises an "unexpected directory" refusal on any other entry.
- The refusal fires after the run's useful work completed, losing the run's outcome and the evidence the run produced.

## Verified Workflow

### Quick Reference

```text
Before writing a strict teardown for tree T:
  enumerate every creator of a subdirectory inside T;
  for each creator, either remove the validated subtree with T's other entries
  or relocate the runtime's writes outside T;
  keep the ownership, symlink, and writability checks on every entry.
```

### Suggested Approach

1. **Map the tree contract.** List the allowed root entries, who creates each one, and which runtime components write beneath the tree. Read the runtime's path helpers and store modules before you write any removal code.
2. **Enumerate creators of subdirectories.** Grep the runtime for writes into the tree (pool/state/cache paths, store directories, slot files). A single supervisor-style component can create several subtrees during one pass even when its feature is disabled elsewhere.
3. **Remove the validated runtime subtree with the run's other owner-scoped state**, or relocate the runtime's writes outside T. Both are valid; the second is right when the runtime state is not owned by the bounded run. Removal means: validate the subtree entry (real directory, service-owned, not group/world-writable, symlink refused) and then remove its contents, deepest first.
4. **Keep the privacy checks on every entry.** Do not widen the removal to cover entries outside the run's owner-scoped tree. Keep the symlink refusal and the service-owned check; the validation is what makes the removal safe.
5. **Verify both arms.** One arm proves the teardown crashes before the fix (the two red tests, for example). The other arm proves the teardown completes and removes the subtree without removing foreign state. Re-run the full module suite hermetically; report any lifecycle tests that cannot run on the local host honestly.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Refuse the subtree as unexpected (keep the current strict behavior) | The strict teardown crashes after the useful work is done, at teardown, and the run loses its outcome | Strict removal policy is correct for foreign state; it is wrong for state the runtime legitimately owns inside the tree |
| 2 | Disable the runtime feature that creates the subtree (for example, switch off the automatic rolling-renewal feature) | A separate code path in the same runtime still creates the subtree (lease caching and a one-wide slot file run on every pass, independent of the flag) | Lifecycle paths are not trivial to disable; the teardown must handle the tree regardless of the feature flag |
| 3 | Remove the tree with no validation | Deletes unvalidated state and loses the privacy checks the helper exists to keep | Validate the subtree entry first, then remove it; the validation is what makes the removal safe |

## Results & Parameters

- **Change shape**: one removal helper plus the teardown branch that calls it; no public API change; no new files required.
- **Expected output**: the teardown removes the runtime-owned subtree and the run's other owner-scoped state, and the run's manifest and result are written.
- **Verification**: red tests fail before the fix; green arm passes after; the full module suite passes hermetically. Report which arms were verified on which host, and which could not run locally.
- **No configuration parameters.** There is no knob to flip; the rule is structural.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An isolated one-shot run lifecycle | A merged PR with green CI | Hermetic tests only; no live evidence claimed |

## References

- The runtime's path helpers and store modules are the source of truth for the creators of the subdirectories.
- [directory-repair-leaf-only](directory-repair-leaf-only.md) — the ensure-style repair sibling: repair on the owned leaf, validate ancestors; the same ownership-line thinking applies here in the removal direction.
- [shared-storage-cleanup-candidate-triage](shared-storage-cleanup-candidate-triage.md) — the cleanup-candidate triage: which data is removable before any deletion; this entry is the inverse: what the runtime created inside a bounded tree that a teardown owns.
