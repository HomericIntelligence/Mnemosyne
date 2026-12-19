---
name: validate-cold-cutover-lifecycle-state
license: BSD-3-Clause
description: "Validate a completed cold cutover by proving lifecycle postconditions beyond serving health. Use when: (1) a cold cutover or restart reports success and a health check returns 200, (2) a serving process reads a last-good snapshot while its authority remains a follower or waits for explicit handover, (3) a declared floor workload has a running allocation but no registered replica, or (4) a retired generation has no stop record and you must decide whether the cutover is complete."
category: debugging
date: 2026-12-18
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [cutover, cold-start, validation, handover, authority, follower, last-good-snapshot, floor, registration, stop-evidence]
---

# Validate a Cold Cutover Beyond Serving Health

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Decide whether a cold cutover is complete from serving, lifecycle, and evidence checks that do not depend on one another. |
| **Outcome** | Operational. A cold restart restored serving, but two lifecycle postconditions stayed unmet: an authority remained a follower waiting for explicit handover while a last-good snapshot served, and a declared floor workload held an allocation without a registered replica. Health checks and a real request passed. |

Serving health proves only that the request path can use the state it has. A
cold path can omit a step that the live handover performs. Check each transfer
or ownership effect directly. Do not infer it from a green health check.

## When to Use

- A cold cutover or restart reports success and the health route returns 200.
- A service serves from a cached or last-good snapshot while the new authority
  has not taken over.
- A required floor workload has a running allocation, but no replica is
  registered.
- A retired generation has no stop record and you must decide whether the
  cutover is complete.
- You must distinguish a first install from a cold restart of an existing
  deployment.

Use [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md)
to diagnose why a running replica does not serve. Use this entry to decide
whether the cutover claim is complete.

## Verified Workflow

### Quick Reference

```text
Claim 1: serving      health 200 plus one real authenticated request
Claim 2: lifecycle    new writer active; required floors registered;
                      old generation stopped
Claim 3: repeatable   separate rehearsed run, not one successful start
```

```text
A cold path can skip a handover that the live path sends.
Read the active authority role and result. "Follower, waiting for handover"
with a serving last-good snapshot is serving, but not complete.

A running job is not a registered replica. "Floor breach" can coexist with a
running allocation that holds the required resources.

A missing stop record is not proof that the old generation still runs.
Compare live scheduler or process state with the record.
```

### Suggested Approach

1. **Name the mode and the claims.** Separate a first install, a cold restart
   of an existing deployment, and a source-to-release conversion. A first
   install has no prior writer or snapshot and can legitimately start as the
   first publisher. A restart with an existing snapshot must complete the
   handover rule. State which claims you are testing: serving, full floor
   readiness, authority lifecycle, or repeatability.

2. **List the effects that the live path performs.** For each component, name
   the state that proves the replacement took ownership: the active writer
   record, a successful publish, required floor registrations, and the end of
   the previous generation. Mark any effect that only the live path invokes.
   Do not assume that a cold path calls the same handover steps.

3. **Read the effective authority state, not the aggregate health.** Record
   the role, the last result, the writer record, and the snapshot age. When
   the active authority is a follower that waits for handover, and the service
   still answers with a last-good snapshot, report serving as passed and
   lifecycle as incomplete. New keys, revocations, or other control changes
   can wait. Complete the supported explicit handover, then recheck the writer
   and a real publish. Do not edit the writer record or restart the service to
   force the state.

4. **Check registration for every required floor.** Compare the declared floor
   with the registered and serving count. A job that holds the resources but
   has no registration is not serving. Read allocation state, resource use,
   the last progress line of the start log, and the registration record
   together. Follow the diagnosis skill for the cause; do not resubmit the same
   start as validation.

5. **Reconcile stop evidence from two sources.** Read the live scheduler or
   process inventory and the retired-generation stop record. If the old job
   ended but the record has no stop event, report an evidence gap, not a live
   overlap. If the old job still runs, the cutover is incomplete. Do not send
   a signal during a read-only audit.

6. **Use a request as one proof only.** One authenticated request proves the
   current route and the loaded state. It does not prove that new authority
   changes publish, that every floor is ready, or that the start is
   repeatable. Record the request result separately from those claims.

7. **Give a scoped verdict and stop before mutation.** Use pass, pass with
   gaps, or fail. Name each unmet postcondition with its evidence. During a
   read-only validation, report the exact supported handover or recovery
   command and wait for owner approval. After an approved fix, repeat only the
   failed checks. Do not run another cold cutover to validate the first one;
   that destroys evidence and adds risk.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Validate from health and one request | Treated HTTP 200, a correct reply, and matching release identity as a complete result. | The authority stayed a follower waiting for explicit handover, and a floor pool had no registered replica. | Serving, lifecycle, and readiness are separate claims. Check each one. |
| Expect the live handover in the cold path | Assumed the replacement start would take over the writer role as the live handover does. | The cold path restored service on the last-good snapshot and did not send the handover. | A cold path can omit a live-path effect. Check the writer state directly. |
| Treat a running job as a ready replica | Read the running allocation as proof that the floor recovered. | The job held the required resources but never registered a replica. | A resource-holding job is not a serving replica. Read registration and progress together. |
| Treat a missing stop record as a live overlap | Inferred that the old generation still served because its stop event was absent. | The scheduler showed the old job had ended. | Reconcile the record with live state. Report the missing record as an evidence gap. |
| Repeat the cutover to prove the result | Planned another cold start after the first one looked healthy. | A second start removes state and cannot prove the first start's lifecycle. | Validate the current postconditions with read-only checks first. |

## Results & Parameters

### Configuration

```yaml
claims:
  serving: health route returns success and one real authenticated request succeeds
  lifecycle: active writer publishes; required floors register; old generation stops
  readiness: every declared floor is registered and serving
  repeatability: demonstrated by a separate rehearsed run, not one start
cold_path_check: inspect every handover or ownership effect directly
authority_state:
  complete: active writer record exists and a real publish succeeds
  serving_but_incomplete: follower or waiting-for-handover state with a last-good snapshot
  action: run the supported explicit handover, then recheck; do not edit state
registration_check: compare declared floor with registered and serving replicas
stop_evidence: compare live scheduler or process state with the stop record
```

### Expected Output

- Separate results for serving, lifecycle, floor readiness, and repeatability.
- A named list of unmet postconditions with direct evidence.
- A clear statement that serving passes while lifecycle or readiness is incomplete.
- Exact supported remediation commands, with no mutation during the audit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Scheduler-backed multi-model serving deployment | Production cold restart, 2026-12 | Serving passed while an authority waited for explicit handover and a floor workload held a running allocation without registration. Supporting evidence is in [notes](validate-cold-cutover-lifecycle-state.notes.md). |

## References

- [Service-down report triage](service-down-report-triage.md) — separate a degraded-but-serving component from an outage
- [Serving-pool simultaneous replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) — diagnose a running replica that does not serve
- [Release activation while the old release is live](release-activation-with-live-old-release-outage.md) — cold-path recovery and registration proof
- [Stop the previous release daemon before repair and new start](cutover-stop-previous-release-daemon.md) — prove the previous generation stopped
