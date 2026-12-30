---
name: lazy-default-scope-materialization
description: "Create per-key scopes lazily from one default policy while keeping an explicit override map, a reload equality check, and a started-state guard. Use when a service replaces a per-key configured map with a default plus optional overrides, when a lazily created scope hangs or looks like an added key on reload, or when a legacy document omits the new default field."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [default-policy, lazy-materialization, override-map, reload-equality, idempotency-guard, worker-startup, config-migration, legacy-document]
---

# Lazy Default Scope Materialization

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Replace a per-key configured map with one default policy and create each key's scope on first use, without breaking worker startup, reload checks, or readers. |
| **Outcome** | Successful. The explicit override map stayed the reload authority, the default scope started its worker on first use, and a legacy document read the context default without a rewrite. |

## When to Use

- A configuration no longer lists every key. It holds one default policy and optional per-key overrides.
- A service creates a key's scope (policy, statistics, worker task, event) when the first request names that key.
- A reload guard compares the configured key set with the running explicit key set.
- A legacy document omits the new default field and a registered context must supply it.
- A key's scope is created after the service already started, and the request waits with no grant.

## Verified Workflow

### Quick Reference

```text
1. Keep two maps: explicit overrides and default-derived scopes.
2. Start workers from a started flag, not from "the task list is nonempty".
3. Resolve both maps through one lookup; never index the explicit map alone.
4. Reload compares only the explicit map.
5. A default-derived scope enters no reload comparison and no durable file.
6. A legacy document gets the context default in memory only.
```

### Suggested Approach

1. Keep the explicit override map as the only configurable authority. Store scopes built from the default in a separate map, for example `materialized`. A reader that indexed the explicit map (`policies[key]`) then needs one helper or a union (`explicit.get(key) or materialized[key]`) because a default scope is not in the explicit map. Include both maps in the key list and in each status snapshot.
2. Compare only explicit keys in the reload equality check. When the reload guard compares `set(policies) != set(explicit_policies)`, one lazily created default scope looks like a newly added protected key and the guard refuses the update. Do not insert the default scope into the explicit map to make the check pass.
3. Track a started state separately from the worker list. A service that starts one worker task per key and accepts an empty initial set cannot test `if self._workers:` for either the `start()` idempotency guard or the late-start branch. With zero explicit keys the list stays empty after `start()`, so a key created on first use gets no worker task and its request waits without a grant. Set `self._started = True` in `start()`, reset it in `close()`, and create the worker for the new key only when `_started` is true.
4. Fill the new key's state before the first request waits. Create the policy, apply it to the allocator, insert the statistics record and the event, then create the worker task. Keep the wake signal that the waiting request raised, and yield to the event loop when you await the request future so the new task can run.
5. Apply the same first-use rule in each observer that consumes the same document (a shadow or replay process, a metrics snapshot, a preflight). Each observation path must admit the default key before it rejects or drops the event.
6. Read the policy document in both forms. The current form has a `default` object and a `models` map. The legacy form has only `models`. For a missing `default`, use the registered context default and pass it to the loader; do not repeat a built-in literal in each caller. A legacy durable file keeps its bytes: supply the default in memory and do not rewrite the file on read.
7. When a key list or flag set becomes empty-meaning-default, change every presence test at once. An empty tuple or map can mean "every canonical key", so remove the 404 or membership rejection for an unlisted key and suppress the finite-set mismatch warning in that mode. Keep the existing validity check for the key name and access.
8. Do not re-create the removed per-key list in tests. A test that read per-key weights from the checked-in configuration must hold its own explicit test weights. A test that asserted a second key stayed unused changes when the default covers every key; assert the new default behavior for that key instead.
9. Run the focused tests for the service, the observer, the render or launch path, the dashboard, and the loaders. Compare each failing socket or temporary-path test against the base commit before you attribute it to the change.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Guard the late worker start with the existing task list | `if self._dispatchers:` in the lazy creation path | The initial explicit map was empty, so `start()` created zero dispatcher tasks and the list stayed falsy; the default scope got no worker and the request waited until timeout | Track an explicit started flag; an empty task list is the normal startup state when the default replaces the list |
| Index the explicit map in a snapshot reader | `policy = self._policies[model]` in the snapshot loop | A default-derived key is in a separate map, so the reader raised an attribute or key error on first use | Resolve explicit and default maps through one helper in every reader |
| Insert the default scope into the explicit map | Added the created policy to the explicit override map | The reload equality check saw a new key and refused the update as an added protected key | Keep the explicit map as the reload authority; use a second map for default scopes |
| Re-create a listed key in a behavior test | Kept the old per-key weight entries in test data after the configuration field was removed | The removed field is rejected at load, and the test no longer guarded the new default path | Give the test explicit weights directly and assert the default path separately |
| Rewrite a legacy policy file on read | Wrote the context default into the stored policy during load | Launch or a read-only command changed durable state without an authorized write | Supply the default in memory; keep the stored bytes until a real write replaces the file |

## Results & Parameters

### Configuration

```text
explicit_map:    runtime overrides only; reload equality compares this map
default_map:     scopes built from the default on first use; excluded from reload checks
started_state:   boolean set by start(), reset by close()
policy_document: {"default": {...}, "models": {...}}; legacy {"models": {...}}
legacy_default:  registered context default, supplied in memory only
empty_flag_set:  default mode; every canonical key is covered
```

### Expected Output

- An unlisted canonical key gets a scope from the default on its first request and receives a grant, with no not-found error.
- An explicit override takes precedence over a different default.
- A reload compares only explicit overrides and reports no error for a default-derived scope.
- A legacy document loads with the context default and its file bytes stay unchanged.
- A render or launch step emits one default seed and no per-key list.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A model-serving control plane | Removed a per-model policy list from a deployment context and replaced it with one default policy | Generalized; the lazy scope, reload check, and legacy-file behavior passed focused tests. See [notes](lazy-default-scope-materialization.notes.md). |

## References

- [Shared default fallback as a single source of truth](shared-default-fallback-single-source.md) — one default value with explicit override precedence
- [Retire a delegated policy field and its enforcement paths](delegated-policy-field-removal.md) — remove a configuration field, regenerate the schema, and keep rejection tests
- [Derive default maps from canonical keys](derived-default-map-canonical-keys.md) — derive per-key maps from one identity record
- [Git rebase skip for duplicate merged commits](git-rebase-skip-duplicate-merged-commits.md) — exclude a squash-merged base commit with `--onto`
