---
name: serving-pool-zero-counters-not-outage
description: "Do not call a serving-pool outage from zero replica counters when the pool can serve through a second replica class. Use when live, ready, or registered counters read zero and you are about to report the pool down or start disruptive recovery, because those counters can track only one submission class while holder-managed or shared replicas serve the pool."
category: debugging
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - serving-pool
  - replica-counter
  - holder-managed
  - false-outage
  - end-to-end-probe
  - read-only-status-check
---

# Serving-Pool Zero Counters Are Not an Outage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a false serving-pool outage conclusion when usage counters read zero. |
| **Outcome** | Operational. A pool read zero in its live, ready, and registered counters while it served through holder-managed replicas. One end-to-end completion proved it up. |

## When to Use

- Live, ready, or registered replica counters for a pool read zero, and you are about to report the pool down.
- A platform serves one pool through more than one replica-submission class, for example directly submitted replicas and holder-managed or shared replicas.
- You are about to start disruptive recovery, such as a pool down, a restart, or a floor change, and the only evidence is a zero counter.
- A status report shows zero serving replicas, but a client request to the same pool succeeds.
- A read-only status check shows zero counters and you cannot send a completion request.

Do not use this entry to classify real replica loss. That intent has its own
entry, `serving-pool-replica-outage-diagnosis`. This entry covers the
false-positive case: a zero counter is not an outage.

## Verified Workflow

### Quick Reference

```text
Zero live/ready/registered counters do NOT prove a serving-pool outage.
Those counters can track one replica-submission class. A second class
(holder-managed or shared replicas) can serve while they read zero.

Before you declare an outage:
  1. Send one end-to-end completion request to the pool.
  2. Read the serving count of the class that actually serves
     (for example the holder serving count), not only the classic counters.
  3. Declare an outage only when the completion fails AND the serving
     count of every class is zero.
```

### Suggested Approach

A serving pool can run on replicas that the pool record does not count. The
pool record and its live, ready, and registered counters can follow only one
submission class, such as directly submitted replicas. A second class, such as
holder-managed or shared replicas, serves the pool without appearing in those
counters.

Treat a zero counter as one signal, not a verdict. Confirm the serving state
with a request that exercises the full path, and read the serving count of the
class that serves. Only a failed completion together with a zero serving count
across every class is an outage.

Hold disruptive recovery for a confirmed outage. A pool down, a restart, or a
floor change against a pool that is actually serving destroys working capacity
and reproduces the outage you tried to fix.

### When You Cannot Send a Completion

A read-only check can lack a client key or permission to send inference
traffic. Then read the request router's healthy backend count for the pool,
next to the serving count of each replica class.

- If both counts are above zero, report the pool as routable and not
  request-tested. Do not report a completed end-to-end check.
- If the router has no healthy count for the pool, state that the serving
  state is unconfirmed. Do not upgrade a zero counter to an outage.
- A router can name only some pools and put the others in a shared default
  group. Compare that group with the sum of the serving counts of the unnamed
  pools. A match supports the group total. It does not test one pool.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Read live, ready, and registered as zero for every pool and concluded that no model was serving. | The pools served through holder-managed replicas, which do not appear in the classic counters. An end-to-end completion returned a normal reply. | A zero counter tracks one submission class. Confirm with a completion and the serving count of the serving class before you declare an outage. |

## Results & Parameters

### Configuration

```yaml
# No configuration. This is a diagnostic rule.
confirm_before_outage:
  end_to_end_completion: required_to_declare_outage
  read_only_fallback: router_healthy_count_reported_as_not_request_tested
  serving_count_of_serving_class: required
  declare_outage_only_when:
    completion_failed: true
    serving_count_all_classes: 0
```

### Expected Output

- A serving decision backed by a completion request and the serving count of
  the class that serves, not by a zero counter alone.
- In a read-only check, a report that says the pool is routable and names the
  missing request test.
- No disruptive recovery started against a pool that is actually serving.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A serving fleet with holder-managed replicas | Read-only audit | Zero counters read while an end-to-end completion succeeded. The serving class was confirmed from its holder count. Internal identifiers are omitted. |
| A serving fleet with holder-managed replicas | Read-only status check, no completion sent | Zero live and ready counters; holder serving counts and router healthy counts were above zero. [notes.md](serving-pool-zero-counters-not-outage.notes.md) |

## References

- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md): classifies real replica loss. This entry covers the false-positive case where a zero counter is not an outage.
- [Pool down drains donation holders](pool-down-drains-donation-holders.md): why disruptive pool recovery can destroy holder-managed capacity.
