---
name: controller-allocation-is-not-serving-capacity
description: "Prove whether a controller-held allocation executes or serves work and adds capacity, instead of treating the allocation or a class-scoped status count as proof. Use when: (1) a scheduler job named as a controller, holder, or donor owns nodes and you must decide whether it serves work, (2) a pool status count covers one replica class while another class also serves, or (3) a controller job runs without a child execution step, or a replica step runs without a route or current serving metrics."
category: debugging
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - serving-capacity
  - controller-job
  - scheduler-allocation
  - donation-holder
  - replica-class
  - serving-metrics
  - status-scope
  - evidence
---

# Controller Allocation Is Not Serving Capacity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Decide whether a controller-held allocation executes work or adds serving capacity, using payload, routing, and per-instance activity evidence. |
| **Outcome** | Operational. A running controller job held a full node but ran no payload step. A separate donor replica served real traffic while the aggregate pool status counted only one replica class. |
| **Verification** | verified-live: scheduler step records, route records, and per-instance request and token counters were read during a live serving audit. |

A scheduler job that holds resources proves allocation, not execution. A pool status count proves the state of one recorded replica class, not always the full serving pool. Treat each layer as a separate claim.

## When to Use

- A scheduler job for a controller, holder, or donor owns one or more nodes, and someone asks whether work is running there or whether the pool gained capacity.
- A controller job is `RUNNING` or completed with exit code `0`, but you have not checked its child workload steps.
- A pool status reports live replicas, and you need to know whether the count includes every serving class, such as directly submitted and donor-held replicas.
- A replica or engine step is running, and you must decide whether it is routed and serving traffic.
- A scheduler endpoint or status projection gives a positive capacity count, and you must attribute it to current serving endpoints.

Do not use this entry for these intents:

- Decide whether an accepted submit reached the scheduler and started capacity at all: see [Submit success is not capacity started](submit-success-is-not-capacity-started.md).
- Verify a batch payload result or artifacts after a scheduler terminal state: see [Slurm batch job result verification](slurm-batch-job-result-verification.md).
- Identify the process tree or submit command of a live scheduler job: see [Slurm running-job content attribution](slurm-job-content-attribution.md).
- Prove that one specific request reached one named backend replica: use a per-replica before-and-after counter delta.
- Classify a real replica outage or avoid a false outage from a zero counter: see [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md).

## Verified Workflow

### Quick Reference

```text
1. Read the controller allocation.
   State, node list, and resources are control-plane evidence only.

2. Read the child execution steps for the job.
   Batch and extern entries only  -> no payload step; do not claim work.
   Payload or engine step present -> continue and read its own state.

3. Read the serving path for each candidate endpoint.
   Registration or route record -> is the endpoint in the router?
   Per-instance metrics        -> are request and token counters current or moving?
   Health and model identity   -> does the endpoint answer for the expected model?

4. Read the pool status and record what class it counts.
   Compare the class count with the routed instance list.
   A serving endpoint outside the counted class still adds capacity.

5. Count only endpoints that are routed and show current serving activity.
   Report controller-only, starting, failed, and unregistered endpoints separately.
```

### Suggested Approach

1. **Separate allocation from execution.** A running controller job proves that a
   process holds a scheduler allocation. It does not prove that the process
   launched a replica or served a request. Read scheduler accounting and the
   job step list before you make a work claim.

2. **Look for a workload step, not only the job row.** For a live job, read the
   step list. For a completed job, read the accounting rows for the job and
   its children. Entries such as `.batch` and `.extern` belong to the job
   wrapper and its external step. An allocation with only those entries has no
   payload workload. A controller process can exit cleanly before any child
   step starts.

3. **Check each child step on its own.** A payload or engine step can be
   `RUNNING` and still fail to start, run out of memory, or never become
   healthy. Do not count a failed or exiting step as capacity. Do not count a
   controller helper step as an engine. Follow the step to the actual worker or
   serving process.

4. **Read the serving data plane for every candidate endpoint.** A process can
   run without a route, and a route can point to a worker that does not serve.
   Read the router or worker registration record and the per-instance metrics.
   Current request and token counters, or a measured counter increase over a
   bounded window, show serving work. A health answer alone shows only that a
   health route answers. A successful shared pool request does not prove that a
   named donor endpoint served it.

5. **Record the scope of each status count.** An aggregate pool status can
   count only one replica class or one owner's holders. Another class, such as
   an external donor endpoint, can be routed and serve real traffic without
   appearing in that count. Compare the counted classes with the routed
   instance list before you call a status count the total pool capacity. Also
   check the reverse case: a positive count can include stale registrations or
   failed workers, so verify each endpoint.

6. **Use current evidence for the current endpoint identity.** Replicas rotate
   and can reuse an address or port. A log entry from an earlier process at the
   same URL is historical evidence. Capture the current endpoint list, route
   state, and per-instance metrics together and include the observation time.
   Re-read the topology before a final capacity claim.

7. **Classify each candidate endpoint explicitly.** Use these states:

   - `allocated only`: a controller or wrapper allocation exists with no payload step.
   - `starting or unverified`: a payload step runs, but no route or current serving metric exists yet.
   - `failed or withdrawn`: the step failed, ended, or left the router.
   - `routed, activity unseen`: the endpoint is registered or routed, but no serving metric or request is observed in the window.
   - `serving with traffic`: the endpoint is routed and shows current request and token counters or a measured increase.

   Count only `serving with traffic` endpoints as proven added capacity. Report
   the other states separately, with the evidence limit for each.

8. **State the conclusion with its layer and scope.** Name the controller job,
   the child step evidence, the endpoint route, the serving metric window, and
   the class that the pool status counts. If the controller job has no payload
   step, say that it sent no work. If the only unconfirmed endpoint is
   starting, say that capacity is not yet proven rather than down or serving.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Treated a running controller job on a node as proof that serving work ran there. | The controller held the whole node but had only batch and extern entries and no payload step. It exited cleanly and released the node. | An allocation proves held resources only. Read the child execution steps before you claim work. |
| Attempt 2 | Used a clean controller exit as proof that its workload succeeded. | The scheduler exit code belongs to the controller wrapper. No replica step started, so no serving work existed to succeed. | Separate the controller exit from payload execution and serving evidence. |
| Attempt 3 | Read an aggregate pool live count as total serving capacity. | The count covered service-held holder replicas only. An external donor endpoint was routed and served requests outside that class count. | Record the class a status counts, and add routed per-instance evidence for every other class. |
| Attempt 4 | Counted every running engine step as added capacity. | Some steps failed with out-of-memory exits. Another engine step stayed running without a router entry or current serving metric. | Classify each endpoint from its own route and current activity. Do not aggregate running steps as serving replicas. |
| Attempt 5 | Reused request logs from an earlier process at the same worker address as proof of current serving. | The endpoint had restarted, and the log lines came from the prior replica. The new replacement was not yet routed or serving. | Bind evidence to the current endpoint identity and time. Re-read topology before the final claim. |

## Results & Parameters

### Configuration

```yaml
capacity_claim:
  controller_allocation: not_serving_proof
  require_for_serving_capacity:
    - payload_or_engine_step_present
    - step_not_failed_or_ending
    - router_registration_or_route_present
    - current_per_instance_request_and_token_activity
  endpoint_states:
    - allocated_only
    - starting_or_unverified
    - failed_or_withdrawn
    - routed_activity_unseen
    - serving_with_traffic
  status_scope:
    record_counted_class: true
    compare_with_routed_instances: true
    add_serving_classes_outside_status: true
  evidence_freshness:
    capture_current_endpoints: true
    include_observation_time: true
    recheck_before_final_claim: true
```

### Expected Output

- A controller job with no payload step is reported as allocation only and not as serving work.
- Failed, starting, unregistered, and activity-unseen endpoints are excluded from proven serving capacity and reported as separate states.
- The report names the replica class that each status count covers and identifies any serving endpoint outside that class.
- A serving capacity claim cites current routed instance evidence with an observation time, not only a job name, job state, or status count.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A shared-cluster serving deployment | Controller-held donor allocation and mixed-class capacity audit | A running controller job with no payload step, failed and unregistered engine steps, and an external donor endpoint serving traffic outside the aggregate status count. See [notes](controller-allocation-is-not-serving-capacity.notes.md). |

## References

- [Submit success is not capacity started](submit-success-is-not-capacity-started.md)
- [Slurm batch job result verification](slurm-batch-job-result-verification.md)
- [Slurm running-job content attribution](slurm-job-content-attribution.md)
- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md)
- [Pool down drains donation holders](pool-down-drains-donation-holders.md)
- [Report metric: consume the number before trusting it](report-metric-consume-before-trusting.md)
