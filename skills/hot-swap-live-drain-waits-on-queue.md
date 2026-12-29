---
name: hot-swap-live-drain-waits-on-queue
license: BSD-3-Clause
description: "Wait through a live old-generation drain during a release hot swap and tell a long drain from a stuck cutover. Use when: (1) a hot-swap release run stays at the cutover step while the previous gateway generation keeps serving accepted requests, (2) the old generation's admission active count stays above zero for tens of minutes, (3) the status command reports a complete swap before the run reaches pre-gate, or (4) pre-gate warns of CLOSE_WAIT sockets or a lingering old-release supervisor process after the swap."
category: debugging
date: 2026-12-27
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [hot-swap, cutover, drain, blue-green, gateway, pre-gate, close-wait, supervisor, release]
---

# Wait Through a Live Drain During a Hot Swap

**Supporting evidence:** [notes](./hot-swap-live-drain-waits-on-queue.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-27 |
| **Objective** | Tell a live old-generation drain from a stuck hot-swap cutover, and reach pre-gate without dropping accepted requests. |
| **Outcome** | Operational. A busy serving gateway hot-swapped to a new release. The candidate served at once; the old generation kept serving accepted requests for about 105 minutes and then stopped with an empty queue. The status command showed a complete swap at activation, but the run reached pre-gate only after the old generation stopped. Pre-gate applied with warn-only CLOSE_WAIT socket and old-supervisor warnings. |

A hot swap activates the new generation before the old generation stops. The
old generation keeps serving the requests that it already accepted. The cutover
step waits for the old generation stop event, and the status command can show
the new release as complete while this wait continues.

## When to Use

- A release hot-swap run stays at the cutover step while the new generation serves.
- The old generation reports active admitted requests or its workers use CPU for a long time.
- The status command shows the new release active, but the run ledger still shows the cutover step running.
- Pre-gate warns of a CLOSE_WAIT socket count or a lingering process from an old release tree after a hot swap.

## Verified Workflow

### Quick Reference

```text
1. Prove the new generation serves: health 200 and one real request.
2. Classify the old drain:
   live = active admissions change toward zero, bytes move, old workers use CPU
   dead = zero movement and no live worker (use the dead-drain procedure)
3. For a live drain: do not signal, kill, cancel the job, or repeat the swap.
   Wait for the old generation stop event with an empty drain outcome.
4. Read the run ledger, not only the status command, before you report pre-gate.
5. Treat post-swap CLOSE_WAIT and old-release supervisor warnings as warnings
   unless a real request fails. Find the socket owner before any signal.
```

### Suggested Approach

1. **Separate activation from completion.** The status command reports the active
   pointer, gateway identity, and stack version. These change at activation. The
   cutover step also waits for the old generation stop event. A complete status
   with a running cutover step is normal during a live drain. Report pre-gate
   only when the run ledger shows the pre-gate step complete.
2. **Prove the drain is live.** The active admission count decreases toward zero,
   old workers continue to use CPU, and the front stops new connections to the
   old generation. The old workers own the accepted requests, so the drain ends
   when the queue empties. The drain bound only logs an overdue warning and does
   not stop a serving generation. The release observer waits up to
   `drain_timeout_s + term_timeout_s + reap_timeout_s + 60` seconds and warns when
   that bound passes. Do not force a stop or resubmit the swap.
3. **Wait for the stop event.** Read the gateway lifecycle log for the old
   generation stop line with an empty drain outcome and zero active and queued
   counts. Then confirm that the run ledger advances through the later steps to
   pre-gate. On a busy lane with long requests, this wait can take hours.
4. **Use the dead-drain path only for a dead drain.** When no byte moves and no
   old worker is live, use the dead-drain procedure. Do not send that stop signal
   to a live draining generation.
5. **Check the post-swap warnings.** A lingering old-release supervisor process
   is the supervisor of the long-lived gateway allocation. It starts the active
   front worker from the current release and stays after an in-place hot swap.
   The retired-generation check is warn-only. Do not kill it. A cold restart of
   the gateway job replaces it. A large CLOSE_WAIT count is a warning when
   requests succeed.
6. **Group the CLOSE_WAIT sockets.** Group them by peer address and port, and by
   process. If the process column is empty, the owner can be in another user or
   process namespace. Do not guess or signal. Compare the count with the
   ephemeral port range. Use the outbound-port-exhaustion procedure only when
   outbound connects fail.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read only the status command | Took the complete swap status as proof that the run was at pre-gate. | The run still waited at the cutover step for the old generation stop event. | Read the status command and the run ledger together. |
| Map CLOSE_WAIT sockets to local process file descriptors | Scanned local process file descriptors for the socket inodes. | The scan found no owner, so the owner is not visible in the local namespace or user. | Group sockets by peer and port; do not infer a leak cause or signal a process without an owner. |

## Results & Parameters

### Configuration

```yaml
observer_bound_s: drain_timeout_s + term_timeout_s + reap_timeout_s + 60
live_drain_signs:
  admission_active: decreases toward 0
  old_worker_cpu: above idle
  new_connections_to_old_front: 0
stop_evidence: old generation stop event with drain outcome empty and active and queued at 0
post_swap_warnings:
  retired_generation_check: warn-only for the allocation supervisor process
  socket_state: warn-only CLOSE_WAIT count; failure only on connect error
```

### Expected Output

- The new generation serves while the old generation drains.
- The old generation stops with an empty drain outcome when the queue reaches zero.
- The run ledger shows the cutover step complete and reaches pre-gate with only documented warnings.
- The status command and stack version name the new release.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Generalized | Busy multi-generation gateway hot swap, 2026-12 | The candidate served at once; the old generation drained for 6323 s and stopped with an empty queue; pre-gate applied with warn-only CLOSE_WAIT and old-supervisor warnings. See [notes](hot-swap-live-drain-waits-on-queue.notes.md). |

## References

- [Dead draining generation blocks handoff](bluegreen-dead-draining-generation-blocks-handoff.md)
- [Blue/green reload with live workers](bluegreen-reload-candidate-worker-replay.md)
- [Outbound port exhaustion from leaked CLOSE-WAIT sockets](outbound-port-exhaustion-close-wait-leak.md)
- [Validate a cold cutover beyond serving health](validate-cold-cutover-lifecycle-state.md)
