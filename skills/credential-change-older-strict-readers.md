---
name: credential-change-older-strict-readers
license: BSD-3-Clause
description: "Stage a change to a credential model (a new permission level, a second credential class, or a new field) so that older running components keep authenticating. Use when: (1) you add a field, class, or level to a key record, key snapshot, or request model that an older reader parses with exact key sets or forbid-extra rules, (2) you replace a two-credential scheme with one credential, (3) a new client must discover whether the server supports the new scheme, (4) a new test file inherits a slow shared fixture and fails a per-test time budget, or (5) a live-server test suite fails after a capability flag was announced to every caller."
category: architecture
date: 2026-12-14
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [credentials, release-boundary, older-reader, strict-parser, silent-revocation, capability-negotiation, staged-rollout, test-budget, integration-marker, access-level]
---

# Credential Change Across Older Strict Readers

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-14 |
| **Objective** | Replace a two-credential administrator scheme with one credential that carries a permission level, with no change that an older running component can reject. |
| **Outcome** | Merged as release N of a two-release change. Plan reviews, pull-request reviews, and CI found the defects that this entry now prevents. |

An older component that reads a credential record with a strict parser does not
fail loudly. It drops the row, or it refuses the request. A dropped key row is a
silent revocation: the user gets "unauthorized" from the older component while
the new component accepts the same key.

## When to Use

- You add a field, a class, or a level to a key record, a key snapshot, a wire row, or a request model, and an older release still runs.
- An older reader checks an exact set of keys, a forbid-extra model, or a hash or class scope.
- You remove a second credential, such as a separate administrator key, and one credential must carry the permission.
- A new client must learn whether the server supports the new request shape.
- You add tests on top of a shared fixture that is already slow, and a per-test time budget fails them.

## Verified Workflow

### Quick Reference

```text
1. List every older reader of the record. Mark each strict or tolerant.
2. Put the new attribute only in the authoritative store that the NEW service
   reads. Leave the snapshot, the wire rows, and the hash or class scope unchanged.
3. Accept the old scheme and the new scheme in release N. Remove the old one in N+1.
4. Discover the capability with a request in the OLD shape. Announce it only
   when the new shape works for that caller.
5. The server decides rank. The client may only present a lower level.
```

### Suggested Approach

1. **Inventory the readers.** For each older component, find the parser of the
   record. Look for an exact key-set check, a forbid-extra model, a row
   projection that skips unknown fields, and a hash or class scope check.
   A row that fails a projection is skipped, so the user loses access.
2. **Keep the new attribute away from them.** Store the level in a new column or
   a new separately registered file. Only the new service reads it, at request
   time. The older proxy then sees every user as before, and a level change
   takes effect at once because no snapshot must refresh. Do not add a field to
   an existing file that an older reader parses with exact key sets.
3. **Keep the old scheme in release N.** Accept the old pair and the new single
   credential. Honor an old grant while the new attribute is absent. An explicit
   new value must win over the old grant: apply the fallback only when the
   attribute is null or the entry is absent. Otherwise you cannot demote a user
   who still has an old grant.
4. **Inherit on rotation.** A re-issued or rotated key takes the attribute of the
   key that it replaces. Count only live keys in a "last holder" guard.
5. **Negotiate with the old shape first.** Every action is authenticated, and an
   older server refuses a new-shape request as plain "unauthorized". So the
   first discovery request must use the old shape. The server returns the
   capability in the open result field. If there is no old-shape credential and
   no capability, stop with one message that names the older server as a cause.
6. **Announce a capability only if it works.** A server that announces the new
   scheme to every caller breaks callers whose credential has no bound level:
   the client drops the second credential and the server then refuses the
   request. Probe read-only with the same checks on the same credential, and
   announce the capability only when the probe passes. The probe grants nothing
   and writes nothing. A probe failure returns an empty capability list.
7. **Bind rank on the server.** A level string in a client file must never raise
   rank. The server uses the lower of the bound level and the presented level,
   and refuses a higher presented level on every transport.
8. **Write the older-generation tests first.** Name behavior tests for the
   older reader that reads the new state, and for the older server that gets
   the new client. A test fixture that asserts the exact request shape on
   every request goes stale when the client changes shape after the handshake.
   Assert that the action ran and its result instead.
9. **Check the time budget on new tests.** A new test that uses a shared slow
   fixture can exceed a per-test budget although its own work is small. Read
   the older tests' durations in the CI test manifest. If older tests with the
   same fixture are as slow, the cost belongs to real storage I/O. Mark the new
   tests as integration with a stated reason. Do not raise the threshold.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Put the level in the key class segment of the hash scope | An older row projection accepts one class only and skips other rows | Keep the hash scope and the snapshot rows unchanged |
| 2 | Add a level field to the enrollment file | An older parser checks exact key sets and denies every request | Use a new separately registered file |
| 3 | Apply the old-grant fallback whenever the stored level was the lowest level | An explicit demotion was overridden by the old grant | Fall back only when the value is absent |
| 4 | Announce the single-credential capability on every successful context request | Administrators with a pair and no bound level lost access after the client dropped the second key | Announce only when a read-only probe of the same credential passes |
| 5 | Raise the per-test time threshold | The budget exists to catch slow tests | Mark integration with a reason when real storage I/O is the cost |

## Results & Parameters

```text
Release N : accepts old pair and new single credential; level stored only in a
            new column / new file; hash scope, snapshot, wire rows unchanged.
Release N+1: remove the pair, the second-credential field, and the old tables.
Discovery : first context request in the old shape; capability in the result.
Guard     : count live holders only; refuse to lower the last one.
```

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An inference platform | Replace a separate administrator key with a level on the ordinary key | Plan review found the strict older readers in four rounds. CI found the blanket capability defect and the budget failure. |

## References

- [Wire-capability probe before config registration](wire-capability-probe-before-config-registration.md) — probe a deployed service before a client depends on a new wire form
- [Warden hot-upgrade API wire compatibility](warden-hot-upgrade-api-wire-compatibility.md) — keep the predecessor wire contract valid during a hot upgrade
- [Generated config helper cross-generation compatibility](generated-config-helper-cross-generation-compatibility.md) — keep generated configuration and helpers compatible across generations
