---
name: serving-pool-replica-outage-diagnosis
license: BSD-3-Clause
description: "Classify serving-pool replica loss from scheduler and engine evidence before incident response, and audit recovery placement and startup validators. Use when: (1) replicas fail together, (2) replacement jobs do not register, (3) you are about to attribute outage to hardware, (4) a launch reports a rendezvous timeout or a validator hand-copies the production launch, (5) a startup failure names a flag the source already fixed, (6) an error names a diagnostic flag without a cause, (7) a running job returns to PENDING under the same job ID, (8) a replica stays RUNNING but the engine never serves, (9) a pool keeps losing replicas because its launches land on the preemptible tier instead of the protected tier, or (10) a model request returns HTTP 503 model_start_unavailable while other pools serve."
category: debugging
date: 2026-12-26
version: "1.10.0"
user-invocable: false
tags: [stale-deployed-recipe, serving, outage-diagnosis, replica, poison-request, preemption, slurm, sacct, recovery-placement, elastic-tier-persistence, floor-placement, gateway-registration, startup-failure, distributed-startup, rendezvous-timeout, canary-parity, container-mount, engine-arguments, failure-breaker, diagnostic-verbosity, component-version-skew, model-rename, no-job-created, hung-serving-replica, health-empty-body, daemon-auto-relaunch, log-cap-blindness, speculative-overlay-hang]
---

# Serving-Pool Simultaneous Replica Outage Diagnosis

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-26 |
| **Objective** | Classify a whole-pool replica loss from scheduler accounting and replica log tails before reporting a cause, and verify recovery runs on a placement that keeps the floor. |
| **Outcome** | Operational. One pool loss was one poison request class retried across replicas, not node failure. A two-hour recovery gap came from preemptible-tier replacements; a protected-tier submission restored capacity in minutes. A multi-node canary separated an earlier rank-local refusal from the rendezvous timeout, and hand-copied validator inputs were replaced with recipe-derived launch data. A hung engine was classified from scheduler state and GPU monitor evidence, not the health route. |

## When to Use

- Two or more replicas of one serving pool fail within minutes of each other.
- The same exception, traceback, or termination banner appears in more than one replica log.
- Replacement jobs show submission activity, but the pool does not return to registered and healthy.
- Final accounting for a replacement job shows no start time and no node list, yet job log files exist for it.
- A running replica returns to PENDING under the same job ID, and its current record resets submit time, run time, and preemption time.
- You must distinguish scheduler preemption from an explicit requeue, or name the jobs that displaced a replica.
- You are about to attribute the event to node hardware, or to open a hardware ticket.
- New replicas reach RUNNING, then end FAILED within seconds to about fifteen minutes, with no registration, and every resubmission ends the same way.
- A multi-node launch ends in a distributed rendezvous timeout, or its shared log does not preserve each node's initialization failure.
- A canary or reproduction script builds its own engine arguments from a hand-copied subset instead of reading the recipe production uses.
- A pool stays below its floor, its holders or control jobs are RUNNING, and no replica job was created after a release swap. Scheduler accounting shows no failed job to classify.
- A startup error names a diagnostic flag but not the underlying cause; an isolated development lane can accept one instrumented launch.
- A replica stays RUNNING, the engine never serves, and a control daemon keeps the allocation alive: health answers 200 with an empty body, compute is zero, memory is high.
- The engine log stops at the final capture pass and the tail names nothing actionable.
- A pool keeps losing replicas because its launches land on the elastic (preemptible) tier instead of the protected tier — for example one pool holds zero live replicas, a positive target, and only elastic-tier jobs queued for hours.
- A model request returns HTTP 503 `model_start_unavailable` ("no fresh start decision from the supervisor") while other pools serve.

## Verified Workflow

### Quick Reference

```bash
# Accounting for every dead job beats any node or hardware guess.
sacct -j <job-id-1>[,<job-id-2>,...] \
  -o JobID,Partition,QOS,Account,State,ExitCode,Submit,Start,End,Elapsed,NodeList

# A job that returns to PENDING hides the prior incarnation; read each one first.
sacct --duplicates -j <job-id> \
  -o JobID,State,Submit,Start,End,Elapsed,NodeList,Restarts
# Prior state PREEMPTED -> scheduler preemption. Find the wave that started
# at the prior end time, across all partitions.
sacct -a --duplicates -S <prior-end-minus-1m> -E <prior-end-plus-2m> \
  -o JobID,Partition,State,Start,End,NodeList
# A preemptor can be in another partition. Compare tier and node set:
scontrol show partition <name> | grep -E 'PriorityTier|PreemptMode|Nodes'

# FAILED + nonzero exit + the identical traceback in each replica log
#   -> engine crash from one poison request class, retried across replicas.
# PREEMPTED, or a "CANCELLED ... DUE TO PREEMPTION" banner in the job log
#   -> scheduler reclamation of a preemptible placement. Not a defect.
# NODE_FAIL, or a node reason on the job
#   -> start hardware diagnosis.
# FAILED within minutes, never registered, same first error on each submission
#   -> deterministic startup failure: read the earliest init error across
#      per-node or per-rank logs, not only the supervisor summary.
# A follower rendezvous timeout is secondary until those logs exclude an
# earlier failure on another rank. Derive canary arguments, environment, and
# topology from the production recipe.
# An error that names a flag the source repository already fixed
#   -> compare the engine's own logged effective arguments with the source
#      recipe, then read the recipe copy inside the deployed release.

# No job was created and the pool is below its floor
#   -> read the supervisor log, not job logs: a refusal such as "not issued",
#      "no registered runtime", or "cookbook not readable" names the cause.
#      Compare the supervisor's start time with the release it reads.

# The launch spec of a waiting job shows the rendered flags and mounts.
scontrol write batch_script <job-id> -

# A replica that stays RUNNING never serves: health 200 with an empty body,
# compute zero, memory high. Read the GPU monitor and the engine log head
# (the log is capped at the head). Do not restart: the daemon relaunches the
# same recipe and reproduces the hang. Fix the recipe, then relaunch.

# A pool that keeps losing replicas on the elastic tier is a placement
# problem, not a resubmission problem. Resolve the floor, then launch
# the protected floor replica in the protected tier.

# HTTP 503 model_start_unavailable on one model while other pools serve
#   -> the pool holders block reports degraded and floor_shortfall. Read the
#      supervisor floor-holder lines; the supervisor submits the replacement
#      holder itself. Do not submit a replica by hand.
```

### Suggested Approach

1. Treat the simultaneous loss of one pool as one incident with one cause until the evidence disagrees. N independent hardware failures within minutes on one pool is the least likely explanation.
2. Pull scheduler accounting for every dead job first. Do not open service logs first.
3. Engine-crash branch: compare the tails of every dead replica log. An identical application exception, minutes apart, means one poison request class: the first crash moves the traffic, and the retry kills the surviving replica. The correction is request validation or error containment in the engine, not node repair. Record the request class, then check the sibling pools that load the same engine model code — they share the exposure.
4. Reclamation branch: a job on a preemptible partition or QoS that ends PREEMPTED, or whose log shows a preemption banner close to its start, was reclaimed by higher-priority work — the placement contract, not a defect.
   - A requeued job returns to PENDING under the same job ID. The current record resets `SubmitTime`, `RunTime`, and `PreemptTime`; `scontrol show job` and `sacct` without `--duplicates` show only that record. Read each prior incarnation with `sacct --duplicates -j <job-id>` before you classify the cause. A prior `PREEMPTED` is direct evidence of scheduler preemption; a prior `REQUEUED` shows an explicit requeue; when the state does not name the actor, read the controller log.
   - Do not exclude preemption because the victim and its neighbors share one partition. A preemptor in another partition can preempt the job when both partitions cover the same nodes. Compare every partition's `PriorityTier` and node set, then find jobs whose start equals the victim's prior end time.
   - The jobs that start on the freed nodes later are occupants. They are not the preemptors. When the scheduler frees more resources than one job needs, report a preemption wave and do not invent a one-to-one victim-to-preemptor mapping.
   - A requeued job also resets its summary row: final accounting can show no start and no node list while the job log artifacts show several brief earlier runs. Read the job log files and the full step records, not only the final summary row.
   - A preempted floor-holder control job marks the pool degraded: the status `holders` block reports `floor_shortfall`, the supervisor logs the gone holder and submits the replacement holder itself, and clients get HTTP 503 `model_start_unavailable`. Do not submit a replica by hand; it takes the same preemptible tier and queues behind the same priority order. Recovery waits for the replacement holder to serve.
5. Recovery-placement audit: compare the partition, QoS, and account of each replacement job with the placement the protected floor uses. Replacement jobs on the preemptible tier can start, be preempted repeatedly, then sit pending for hours while status views show only that replacements were submitted. Resubmit the floor replicas to the protected placement. Do not resubmit to the same tier and wait again.
   - A pool with an effective floor of zero receives only elastic-tier replicas. If the pool keeps losing replicas the launches should serve, resolve the effective floor first (deployment policy, cluster recipe override, model-config record, launch projection) and check it matches the intended value. A model-config record that declares a positive floor while a cluster recipe override pins the floor to zero never launches a floor replica, and every status view can still look healthy. If the floor should be positive, launch the floor replica in the protected tier; do not raise the elastic count or resubmit the elastic jobs. If the floor is deliberately zero, record the accepted elastic exposure.
6. Recovery is registration, not submission. A large checkpoint can need tens of minutes of engine startup after the job state becomes RUNNING. Declare the pool recovered only when the replacements register with the gateway or control plane and answer health checks.
7. Startup-failure branch: use it when new replicas end FAILED before they register and every submission fails the same way. Preserve one engine log per node or rank. Read the earliest initialization error across those logs, not only the supervisor summary or the lowest-numbered rank. A line that reports rank 0 exiting first hides the cause above it. A rendezvous timeout is secondary until you exclude an earlier rank-local failure: a rank can exit during model initialization while its peers wait for the endpoint. Then classify the earliest error:
   - A container start failure that names a bind-mount source ("mount source ... No such file or directory"). It appears within seconds to minutes and repeats on every submission. Check each mount source on the compute-node view of the filesystem. A directory a new root never created, or an older release kept elsewhere, is the usual cause. Restore the files from the older release copy, verify them by checksum, and check that the launch spec names the restored path.
   - A model-initialization configuration refusal, such as a checkpoint that declares custom loader code without the required explicit opt-in. Compare the failing recipe with a working recipe for the same loader and with the checkpoint's declared loading requirements. Apply the required recipe field and engine argument to every maintained variant that needs them. Do not infer a distributed-topology defect from the later rendezvous timeout.
   - An engine argument conflict: a `ValueError` or `NotImplementedError` from backend setup that names two flags, such as a cache data type that the attention backend does not accept. The engine checks flags after checkpoint verification, so each trial costs minutes, and one fix can expose the next. Collect every constraint, write the allowed combinations, and choose one measured combination before the next submission.
   - A stale deployed recipe: the error names a flag or value fixed in source, yet each new job fails the same way. Compare the engine's logged effective arguments with the source recipe. A difference means the launcher read the deployed copy, not the source. The durable fix is a release with the source fix. An owner-approved local patch: back up the deployed file, change only the named values, prove it from the next job's logged arguments, and reload a running supervisor that holds old code in memory.
   - A stale runtime artifact: the recipe names an engine image, yet the failing frame or fix matches another build. Read the image digest from the running job's replica record and compare it with the recipe. Take the source and any patch from the image the replica record names. A patch matches one digest only — check it again before each reuse.
   - An error that names a diagnostic flag: copy the exact flag from the error text into one isolated development launch, and keep the flag out of the production recipe. Capture the verbose log and read the first underlying cause. For a missing dynamic library, copy it into a read-only location under an approved artifact root and mount that copy; a direct host path is usually refused. Build the fix without the flag and re-stage the lane from clean fixed source before using it as proof.
   - The same first error on every replica means configuration, not hardware. Stop resubmitting. The failure breaker can trip after a few identical failures and stop all relaunches; reset it after the fix.
7a. No-job-created branch: the pool is below its floor, its holders run, and accounting shows no failed replica job. The cause is a refusal in the control plane. Group supervisor log lines for the pool by message; a refusal that repeats on every pass ("not issued", "no registered runtime", "no config entry") names the check that blocks the pool. Test version skew: a long-running supervisor keeps the code and pool list it started with while a hot swap changes the release tree; a model or pool rename is the usual trigger. Confirm three ways: administrative status for the retired name reports "not configured", status for the new name reports a release pin, and the pool directory and holders use the old name. Check the source branch first; if its context, recipes, and alias table use the new name, no source change is needed. Correct with a release or blue/green reload onto the renamed configuration, cancel holders under the retired name, remove the stale pool directory after cutover, and keep a reversible symlink until then. Record those steps in the release plan.
8. Keep a canary or reproduction harness equivalent to production. Generate global and per-cluster arguments, environment, served name, port, and topology from the same declarative recipe and cluster block that production uses. A hand-copied subset omits the fields required at init. Include every maintained recipe variant that selects the changed engine image, including inactive qualification artifacts.
9. Prove a startup fix with one replica: it stays RUNNING past the earlier failure time, registers with the gateway, and a real request returns a completion. Then scale the pool. When capacity prevents this proof, record static or render checks separately from pending live validation.
10. Running-but-idle branch: a replica stays RUNNING while the daemon keeps the allocation alive and the engine never serves. Read scheduler accounting, the GPU monitor, and the engine log head together; a health route answering 200 with an empty body is not a serving engine. The daemon auto-relaunches failed replicas with the same recipe, so a restart reproduces the hang. Do not resubmit. Remove the offending overlay family (for example speculative-decoding or linear-attention-verify), check the engine log for the last capture stage, get fresh review of the recipe change, merge, and relaunch. Verify serving with a real completion, not the health route. A live deploy reads the recipe from its release venv; the fix is not live until relaunch.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Attributed the outage to node hardware because every replica of the pool went down within two minutes. | Accounting showed FAILED with a nonzero exit, each replica log ended with the identical exception minutes apart, and replacements later started on the same hardware class. | Classify from scheduler state and log tails first. Simultaneous loss of one pool is usually one software cause plus retries against the remaining replicas. |
| Attempt 2 | Read the final summary row of the replacement jobs, which showed no start time and an empty node list, as "the replacements never ran". | Job logs showed brief earlier runs with preemption banners; requeue resets the summary row. | Final accounting hides earlier incarnations. Read job logs and step records before concluding a job never ran. |
| Attempt 3 | Treated submitted replacement jobs as recovery in progress and waited. | The replacements ran on the preemptible tier, were preempted three times within their first minutes, and then sat pending for about two hours. New jobs on the protected tier restored capacity in minutes. | Audit the recovery placement against the protected floor. Verify gateway registration and health before you declare recovery. |
| Attempt 4 | Changed one engine flag at a time and resubmitted after each failure. | The engine checks flags after checkpoint verification; three conflicts appeared in turn, each trial costing minutes. | Read every constraint, tabulate allowed combinations, and pick one measured combination before the next run. Check the rendered launch spec of a waiting job first. |
| Attempt 5 | Diagnosed a multi-node canary from its final distributed rendezvous timeout. | Per-node logs showed another rank refused the checkpoint's custom loader code and exited; surviving ranks only reported the wait timeout. | Collect per-node or per-rank logs and diagnose the earliest initialization error. Treat the rendezvous timeout as secondary until that search excludes an earlier failure. |
| Attempt 6 | Built canary launch commands from a hand-copied subset of the active recipe. | The canary omitted required model-initialization inputs, and maintained inactive variants did not receive the same repair as the active recipe. | Derive the launch contract from each production recipe variant and apply loader repairs to every variant sharing the requirement. |
| Attempt 7 | Treated a startup crash as an open defect because the source recipe already had the fix. | The launcher read the recipe copy in an older deployed release. The engine log showed the old argument values, and every new job repeated the crash. | Compare the engine's logged arguments with the source recipe; when they differ, the deployed copy is the defect. |
| Attempt 8 | Read the source of the image that the recipe named to find a memory-peak cause. | The running replica used another image build with another code path. | Take the artifact from the running job's replica record, not from the recipe. |
| Attempt 9 | Resubmitted the unchanged launch because the error only reported an unhandled system error. | The message named a diagnostic flag but did not contain the underlying cause. Repeated launches wasted allocation time. | Add the named flag to one isolated development launch. Read the verbose trace, then build the fix without the flag and re-stage the lane from clean source. |
| Attempt 10 | Classified three replicas returned to PENDING as an explicit requeue from their current records and the candidate occupant's partition. | `sacct --duplicates` showed each prior incarnation ended `PREEMPTED` at the same second that jobs in a higher-tier partition started. The later occupants started about one minute after the victims and were not the preemptors. | Read the prior incarnation and compare every partition on the node set. The next occupant is not the preemptor. |
| Attempt 11 | Restarted a hung engine replica whose health route answered 200. The daemon relaunched the same recipe and reproduced the same hang. | Health 200 with an empty body, zero compute, high memory, and a log stopping at the final capture pass is a deterministic startup hang; the health route is not a serving engine. | Classify from scheduler state, GPU monitor, and log head. Do not restart-loop. Fix the recipe, get fresh review, merge, relaunch, prove one completion. |
| Attempt 12 | Kept resubmitting the same elastic-tier jobs while replacements sat pending for hours. | The launches landed on the preemptible tier and never registered; status views showed only that replacements were being submitted. | Resolve the effective floor first (policy, cluster recipe override, model-config record, launch projection), then launch the floor replica in the protected tier, or record the accepted elastic exposure. Never resubmit on the elastic tier and wait. |
| Attempt 13 | Submitted a replica by hand for a model whose floor-holder control job was preempted. | The supervisor had already submitted the replacement holder; the manual job took the same preemptible tier and queued behind the same priority order. | Read the holders block and floor-holder lines. Do not bypass the holder path; recover when the replacement holder serves. |

## Results & Parameters

### Configuration

```yaml
outage_diagnosis:
  accounting_fields: [JobID, Partition, QOS, Account, State, ExitCode, Submit, Start, End, Elapsed, NodeList]
  crash_signature: identical application traceback in two or more dead replica logs, minutes apart
  reclamation_signature: [PREEMPTED state, preemption banner in job log, start-to-cancel in seconds-to-minutes]
  floor_shortfall:
    client: HTTP 503 model_start_unavailable on one model while sibling pools serve
    status: pool holders block degraded true with floor_shortfall above zero
    cause: floor-holder control job ended PREEMPTED; supervisor submits the replacement holder
    recovery: the replacement holder serves; do not submit a replica by hand
  requeue_vs_preemption:
    current_record: [PENDING, SubmitTime reset, RunTime 00:00:00, PreemptTime None]
    prior_incarnation: sacct --duplicates -j <job-id>
    terminal_state: {PREEMPTED: scheduler preemption, REQUEUED: explicit requeue, NODE_FAIL: node failure}
    preemptor_search: [all partition PriorityTier values, shared node set, jobs with Start equal to the prior End]
    occupant_rule: jobs that start on freed nodes later are not the preemptors
  hardware_signature: [NODE_FAIL state, node Reason set, different failure modes per replica]
  startup_failure:
    signature: [FAILED within seconds to ~15 minutes, no registration, same first error on each submission]
    read: earliest initialization error across per-node or per-rank logs, not the supervisor kill summary
    rendezvous_timeout: secondary until an earlier rank-local failure has been excluded
    container_mount: mount source must exist on the compute-node view; restore from the older release copy and verify checksums
    model_initialization: compare recipe and checkpoint loading requirements; apply required opt-ins to every maintained variant
    engine_arguments: collect all flag constraints, choose one measured combination, one trial per combination
    stale_deployed_recipe: compare logged arguments with the source recipe; owner-approved deployed patch with backup; prove it from the next job's logs
    diagnostic_verbosity:
      trigger: the error names a diagnostic flag and the current logs lack the underlying cause
      scope: one isolated development launch; production recipe and fix stay unchanged
      artifact_rule: stage a read-only host copy under an approved artifact root when a direct host mount is refused
      cleanup: re-stage the lane from clean fixed source before using it as proof
    validator_contract: derive full arguments, environment, served name, port, and topology from the production recipe
    breaker: reset after the fix; proof is registration plus one real completion
  running_idle:
    signature: [RUNNING, health 200 with empty body, compute zero, memory high, log stops at the final capture pass]
    not_serving: health 200 is a live HTTP server, not a serving engine
    restart_loop: daemon auto-relaunches with the same recipe; do not resubmit; fix the recipe
    log_rule: read the log head; the log is capped at the head
    fix_path: remove the hanging overlay family; review; merge; relaunch; prove one completion
    older_generations: live deploy reads the recipe from its release venv until relaunch
  recovery_audit:
    compare: [replacement partition, qos, account]
    against: protected floor placement
    complete_when: gateway registration plus health endpoint, not job submission or RUNNING state
```

### Expected Output

- One classification per dead job: engine crash, scheduler reclamation, or hardware, with its accounting and log evidence.
- The poison request class, when one exists, and the sibling pools that load the same engine model code and share the exposure.
- A recovery-placement verdict: replacement tier compared with the protected floor, plus the correction when they disagree, and the resolved floor compared with the declared one.
- A recovery declaration bound to gateway registration and health answers, not to job submission.
- For a startup failure: the earliest per-node or per-rank error, its class, allowed flag combinations, the proving replica, and whether arguments came from the source recipe or an older deployed copy.
- For distributed validation: per-node logs, a validator derived from each maintained recipe variant, and a separate record of pending live proof when capacity is unavailable.
- For a job that returned to PENDING: the prior incarnation's terminal state, the preemption wave's start time, and the partition tier and node-set comparison.
- For a hung replica: scheduler record, GPU monitor evidence, the engine log head, the recipe-side defect, and the relaunch proof (one real completion).

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Production GPU model-serving fleet on a Slurm-style scheduler | Two-replica pool loss within two minutes; identical exception in each replica log; three preempted replacements; a two-hour recovery gap closed in minutes by protected-tier submission | Generalized coordinates. See [notes](serving-pool-replica-outage-diagnosis.notes.md). |
| Private multi-node model-serving validation | Several maintained recipe variants sharing one engine image | Per-node logs separated a custom-code initialization refusal from the downstream rendezvous timeout. Validators were changed to consume the full production recipe; static and rendering checks passed and live revalidation was still queued. See [notes](serving-pool-replica-outage-diagnosis.notes.md). |
| Shared GPU cluster with overlapping partitions | Three multi-node serving replicas returned to PENDING at the same second; prior incarnations were PREEMPTED when higher-tier jobs started; the later occupants were unrelated | The current record and default accounting hid the preemption. See [notes](serving-pool-replica-outage-diagnosis.notes.md). |
| Production serving fleet on a donated allocation with a lease-holding control daemon | A replica stayed RUNNING for hours with zero compute, high memory, and a health route answering 200 with an empty body while the daemon renewed the lease | Read the log head, not the tail; do not restart; fix the recipe overlay; relaunch; prove a real completion. See [notes](serving-pool-replica-outage-diagnosis.notes.md). |
| Donated-floor gateway fleet on a saturated cluster | Floor-holder control job preempted at peak; replacement holder pending for days; sibling pools served | 503 model_start_unavailable is the client symptom of a floor shortfall. See [notes](serving-pool-replica-outage-diagnosis.notes.md). |

## References

- [Slurm walltime expiry outage diagnosis](slurm-walltime-expiry-outage-diagnosis.md): the single-job disappearance branch, planned drain versus crash.
- [Slurm cluster drain release vs completion](slurm-cluster-drain-release-vs-completion.md): the drain-versus-preemption wave branch.
- [Serving-lane zero-floor demotion](serving-lane-zero-floor-demotion.md): replica floor and ceiling policy that defines the protected placement.
- [serving-pool-replica-outage-diagnosis.notes.md](serving-pool-replica-outage-diagnosis.notes.md): privacy-safe source evidence.
