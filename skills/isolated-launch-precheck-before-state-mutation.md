---
name: isolated-launch-precheck-before-state-mutation
description: "Run isolation and precondition guards before an isolated launch or qualification path writes shared state, binds ports, or starts servers. Use when an isolated canary, e2e qualification, or readiness launch must prove that it cannot touch shared state."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [isolation, precheck, ordering, qualification, canary, side-effects, launch]
---

# Isolation Before Shared-State Mutation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep headings and table
columns below so the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prove that an isolated qualification or launch path cannot touch shared state before it writes any state or starts any process. |
| **Outcome** | Decision rule from a design review. Isolation guards run before the first write, the first port bind, and the first server start. Launch and preparation records carry proof of isolation, not just the caller's intent. |

An isolated launch must refuse before it touches shared state. A guard that
runs after the stack starts is not isolation; it is a late failure with
shared-state damage.

## When to Use

- An isolated launch or qualification path (a canary, an e2e qualification, a readiness stack) uses a dedicated root tree, identity, credentials, ports, and model set.
- A preparation phase writes state: shared-database rows, credential files, launch records, scheduler configuration, and server binds.
- A validation guard exists (identity, roots, ports, hostname, model, readiness) but is reachable only after the stack has started.
- A launch record or preparation artifact is issued for a real container or service, and it must not be mistaken for a proof of isolation.

Do not use this entry to replace the launch contract itself — the launch contract owns the required services, artifacts, and the overall readiness gate. Use this entry to decide where the guards go and what the preparation record proves.

## Verified Workflow

### Quick Reference

| Rule | Reason |
| ------ | -------- |
| No shared-state write, port bind, or server start before the guards pass | A late guard leaves orphaned rows, credentials, ports, or listeners |
| Every state-bearing artifact (credential files, launch records, ledgers) is written only after the guards pass | The artifact is isolation evidence of a protected boundary, not just a caller's intent |
| A prepare path re-checks isolation, not only the qualification driver | The prepare path runs before the caller is present and writes state |
| A guard failure stops the flow with one precise reason | A retry after a late refusal re-enters the same damaged state |

### Suggested Approach

1. Map the preparation path from the first line to the last. List every write and external effect in order: shared-database rows, credential files, launch records, scheduler configuration, listener binds, server starts, and any other state write. List every guard and what it proves: identity, roots, ports, hostname, model, readiness.
2. Emit the guards before the first write. The guards must cover the identity and roots that must stay inside the isolated base, the port set (base ports and blue-green offsets), the hostname, and the model. A refusal must emit one precise reason and abort before any state exists.
3. Do not write a launch or preparation record before the guards pass. A record that names roots, ports, or a hostname is an isolation claim. If the guards fail, the record must not exist. The launch record is not a way to smuggle a missing check behind a caller's hand-off.
4. Keep the canary defaults derived from the live policy and the registered registry — model settings, admission partitions, routing and scheduling policy — never copied by hand. A copy cannot drift symmetrically.
5. If a failure happens after writes, report one precise reason, record what was written, and clean up only the paths you own. Do not retry by weakening the guard or by bypassing the refusal. Do not silently re-write the same state on a second attempt.
6. Check the port set end to end at preparation time: base ports and blue-green offsets for every service whose ports can be bound. A collision that surfaces only at start time is a guard failure with side effects, not a clean refusal.

Verification: the prepare path aborts before any write on a bad target, writes the record only after the guards pass, and the qualification driver reuses the guard rather than re-implementing it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Isolation guard after the stack starts | Waited for the stack to build, wrote credentials and rows, started servers, and only then ran the isolation guard. | Shared state was written before the refusal could fire: teams/users/key rows, credential files, bound ports, and a listener. The refusal arrived after the damage, not before. | Move the identity, root, port, hostname, and model guards before the first write and into the prepare path itself. |
| Launch record issued with no isolation check | Issued a launch record that names roots, ports, and a hostname after preparing credentials, with no guard run anywhere in the prepare path. | The record claimed isolation without proof. The caller could not tell a verified launch from an unverified one. | The prepare path must emit the record only after the guards pass, and the record must not be used as proof of isolation. |

## Results & Parameters

### Configuration

```yaml
precheck_order:
  - guard: identity_and_roots
  - guard: ports_base_and_blue_green
  - guard: hostname_loopback
  - guard: model_not_registered
  - write: credentials_and_launch_record
  - start: servers_and_services
failure_handling:
  refusals_before_any_write: true
  retry_on_late_failure: do_not_weaken_or_bypass_guard
  repair_steps: cleanup_only_owned_paths
record_semantics:
  only_written_after_guards_pass: true
  not_a_proof_of_isolation: never
```

### Expected Output

- The prepare and launch flow aborts on a bad target with one precise reason, before any shared row, credential file, config file, or listener exists.
- The launch or preparation record exists only after the guards pass, and the record proves that the isolation contract held.
- The qualification driver reuses the same guard implementation; no parallel copy of the check exists.
- A later failure produces one precise reason plus an honest statement of what was written; nothing retries silently.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Review of an isolated qualification launch path | Read-only design review of the canary preparation and qualification flow | The review found the guard placed after writes and the prepare path free of any isolation check. No run was executed in this session; the lesson is review-derived. See [notes](isolated-launch-precheck-before-state-mutation.notes.md). |

## References

- [Machine-Local Container-Artifact Validation Lane](machine-local-container-artifact-validation-lane.md) — verify the bytes before any container create/start; analogous "no start before verification" rule.
- [Service Validation on a Fresh, Isolated Allocation](service-validation-fresh-isolated-allocation.md) — fresh-allocation validation discipline for launch and cleanup.
