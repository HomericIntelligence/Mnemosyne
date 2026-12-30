---
name: service-validation-fresh-isolated-allocation
license: BSD-3-Clause
description: "Validate service launch, readiness, and cleanup in a fresh allocation or, when no fresh allocation can start, in a temporarily borrowed long-running allocation with baseline restoration. Use when: (1) a launch defect, environment-sensitive regression, or matched A/B experiment needs an isolated launch, (2) no fresh allocation can start because capacity is full, (3) a long-running allocation must stay running while temporary validation capacity is added and removed, or (4) shared configuration and service state must be restored and verified after the test."
category: debugging
date: 2026-07-18
version: "1.2.0"
user-invocable: false
tags: [validation, reproduction, isolation, fresh-allocation, borrowed-allocation, temporary-capacity, teardown, cleanup-evidence, baseline-restore, control-plane, artifact-validation, ablation, scheduler, gpu, service-lifecycle]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/service-validation-fresh-isolated-allocation.history"
history-cleanup-date: "2026-09-20"
---

# Service Validation on a Fresh or Temporarily Borrowed Allocation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-07-18 |
| **Objective** | Validate, debug, or reproduce a service's behavior on a clean, independently allocated environment, or temporarily in a long-running allocation when no fresh allocation can start, and prove cleanup and baseline restoration as part of the evidence. |
| **Outcome** | Reusable workflow: fresh-allocation-by-default with a controlled temporary-borrow branch, layered failure isolation (control-plane vs artifact vs probe), single-variable ablation discipline, and cleanup-as-validation that restores shared state. |
| **Verification** | verified-ci (fresh-allocation runbook and single-variable forward-path ablation from an earlier generalized run); verified-local (three cold boots in a borrowed long-running allocation, each with a passing bounded smoke, a clean temporary-holder drain, restored configuration digest, and unchanged unrelated service state). Concrete cluster, scheduler, model, and path details are withheld. |

## When to Use

- You must prove a service or endpoint works end-to-end, but instances are already running, and reuse is not authorized or does not fit the test.
- No fresh allocation can start because the required capacity is busy, and an authorized long-running allocation can host temporary validation steps without a restart.
- You must add temporary validation capacity through a private registration and a staged configuration copy, then remove only that temporary state and restore the baseline.
- The completion claim includes proof that the pre-existing allocation stayed running, the shared configuration and pool state returned to baseline, and unrelated service state did not change.
- A readiness gate depends on step logs that must stay readable after the test steps stop.
- You are reproducing a corruption, non-determinism, or regression that a dirty/shared environment could mask or contaminate.
- A manifest-, config-, or checkpoint-driven launch fails and you need to tell apart a control-plane failure, a missing/renamed artifact, and a probe/parameter failure.
- You are running an A/B ablation and must guarantee baseline and treatment differ in exactly one variable.
- Your completion claim needs evidence that the run allocated its own resources and released them, not just that a probe returned 200.

## Verified Workflow

### Quick Reference

```text
Prefer a fresh allocation when testing launch or cleanup behavior. Reuse an
endpoint when existing authority covers the probe and reuse fits the test.
Ask only when resource ownership, disruption, or authority remains unclear.

Fresh-allocation path:
1. Read the surface's own contract/docs before acting.
2. Enumerate resources already in use and EXCLUDE them from the new allocation.
3. Allocate a fresh, isolated, labeled unit of compute for this test only.
4. If control-plane bring-up fails, confirm it did not leave a partial
   allocation before falling back to a simpler control path — then release it.
5. Validate every artifact path/digest the launch references BEFORE relaunch.
6. Probe with realistic parameters (e.g. enough output budget); tiny defaults
   can return empty/blank results that look like failures.
7. For ablations, hold everything constant except the one variable and confirm
   from logs that the intended variant actually bound.
8. Tear down: stop the service, release the allocation, stop control, and VERIFY
   the allocation left the scheduler/queue. Cleanup is evidence, not a footnote.

No fresh allocation can start, and an authorized running allocation can host steps:
1. Capture the baseline: config digest, pool counts, holder list, related
   service state, and allocation steps.
2. Stage a temporary config copy with a unique identity. Keep the original unchanged.
3. Add one temporary private registration. Start test replicas only as steps in
   the running allocation.
4. Pass the live health route and one bounded smoke, then stop only that test
   replica. Repeat for each cold boot.
5. Remove only your temporary registration. Wait for its holder to drain and exit.
6. Restore the original config and target pool state. Verify the config digest
   and baseline values.
7. Verify the running allocation and unrelated service state are unchanged.
8. Re-read retained step logs after teardown; record size and digest.
```

### Detailed Steps

1. **Read the contract first.** Read the service's README/AGENTS/product-contract/runbook docs for the exact surface under test before allocating anything — the launch contract (manifest schema, required artifacts, control API) is where most failures originate.
2. **Prefer a fresh allocation for launch and cleanup tests.** A warm allocation cannot prove those behaviors. Reuse an endpoint when existing authorization covers the probe and reuse fits the test; request input only when ownership, disruption, or resource authority is unclear. If no fresh allocation can start, use step 3 instead of cancelling or restarting an unrelated allocation.
3. **Temporarily borrow a running allocation when a fresh allocation cannot start.** Use this branch only when the existing allocation is authorized to host the extra steps and its owner has not prohibited them. If ownership, disruption, or authority is unclear, ask before you add steps. Do not cancel, restart, or drain the existing allocation to make a fresh job start.
   - Capture the baseline before any write: original shared config digest, target pool state and counts, holder or registration list, unrelated service state (state, desired and served counts, config digest, supervisor health, and gateway job), and the running allocation step list. Record each value for the final report.
   - Stage a temporary configuration copy with a unique temporary identity. Leave the baseline configuration file unchanged.
   - Add one temporary private registration for the validation. Do not alter or remove a production or unrelated registration. Do not use a pool down to create or clean up validation capacity; a pool down drains holders.
   - Start each test replica as an overlapping scheduler step inside the running allocation, with explicit CPU and memory sizing and a bounded timeout. Run client and administration commands the same way. Do not launch from a login node. See [Host-bound admin CLI: overlap step and release tree](host-bound-admin-cli-overlap-step-release-tree.md) and [Nested scheduler step GPU overlap](slurm-nested-step-gpu-overlap.md).
   - Let the live service health route and one bounded smoke decide readiness. After the smoke passes, stop only that test replica. For multiple cold boots, start a new replica step and repeat. Do not hold old test replicas.
   - Remove only the temporary registration. Wait for its holder daemon to drain and exit cleanly. Keep the pre-existing allocation running, and verify that only its original wrapper steps remain.
   - Restore the original configuration and the baseline target pool state. Verify that the restored file digest equals the captured baseline digest. Verify the target pool state fields against the baseline, for example out of service with desired and served counts at zero. Verify unrelated service state against the baseline and report each before and after value. A desired count of zero alone is not proof that capacity drained.
   - Re-read the retained step logs after the test steps stop. Record each byte size and digest, and confirm that the readiness and teardown tail remain. Do not rely only on a log read taken during the run.
   - If a restore or drain check fails, stop and repair before you report the validation as complete. Do not report success while temporary configuration, registration, or test steps remain.
4. **Isolate failure layers.** When a launch fails, classify the failure before retrying:
   - **Control-plane**: bring-up failed before any resource was allocated. Confirm no partial allocation was created; if one was, release it before retrying. Fall back to a simpler/foreground control path only after confirming the clean state.
   - **Artifact**: the config/manifest references a path, checkpoint, image, or digest that is missing or renamed. Verify the referenced facts against the real filesystem/registry, correct the manifest (a scratch copy is fine), and re-validate it through the service's own validation API before relaunch.
   - **Probe/parameter**: the service is up but the probe used unrealistic parameters. Re-probe with realistic values.
5. **Single-variable ablation.** For A/B or forward-path ablations, keep baseline and treatment byte-for-byte identical except the one variable under test, and confirm from server/runtime logs that the intended variant actually bound — do not trust that a flag took effect.
6. **Cleanup is part of validation.** Stop the service, release the allocation, stop the control process, then actively verify the allocation has left the scheduler/queue (poll until the job/reservation is gone, through any transitional "completing" state). A validation that leaks an allocation has not passed. For borrowed-allocation work, cleanup also includes the baseline restoration checks in step 3.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Probe an already-running endpoint as the validation path | Reused a warm allocation to save setup time | It proves nothing about launch/allocation/cleanup and can be contaminated by prior state | Use a fresh allocation to prove launch and cleanup; use existing task-scoped authorization for suitable reuse probes |
| Fresh job under full capacity | Tried to place a cold-boot validation in a new scheduler job when no node of the required shape was free | No fresh allocation could start, so the validation could not run that way | When a fresh allocation cannot start and an authorized long-running allocation can host extra steps, add temporary capacity there and restore the baseline afterward |
| Relaunch immediately after a manifest launch failed | Retried without checking the referenced artifacts | The manifest pointed at a missing/renamed checkpoint; the retry failed the same way | Verify every referenced artifact path/digest against the real filesystem before relaunch |
| Trust a control-plane failure left nothing behind | Switched to a fallback control path without checking | A partial allocation could leak and contend with the fresh run | After a control-plane failure, confirm no partial allocation exists (and release it) before falling back |
| Probe with the status helper's tiny default output budget | Used a minimal `max_tokens`/output limit | Reasoning-heavy or slow-first-token services returned blank/empty output that looked like a failure | Probe with realistic parameters; distinguish "empty because too small a budget" from a real fault |
| Treat cleanup as an optional follow-up | Declared success when the probe returned OK | The allocation leaked in the scheduler queue | Stop → release → stop control → verify the queue is clear; cleanup is part of the pass criteria |

## Results & Parameters

### Configuration

- **Default posture**: prefer a fresh, isolated allocation for launch tests; use existing authorization for a suitable non-disruptive reuse probe.
- **Failure taxonomy**: control-plane vs artifact vs probe/parameter — classify before retrying.
- **Ablation rule**: exactly one variable differs; confirm the intended variant bound from logs.
- **Cleanup proof**: the allocation is observed leaving the scheduler/queue; a leaked allocation fails the run.

### Temporary Borrow Configuration

```yaml
borrowed_allocation_validation:
  preconditions:
    - no_fresh_allocation_can_start
    - existing_allocation_authorized_for_extra_steps
    - existing_allocation_stays_running
  baseline:
    capture: [config_sha256, target_pool_state, holder_list, unrelated_service_state, allocation_step_list]
  temporary_state:
    config: unique_temporary_identity
    registration: one_private_registration_only
  execution:
    steps: overlapping_inside_running_allocation
    sizing: explicit_cpu_and_memory_with_bounded_timeout
    per_boot: [readiness_route, bounded_smoke, stop_only_test_replica]
  cleanup:
    remove: own_temporary_registration_only
    wait: holder_drains_and_exits_cleanly
    restore: original_config_and_target_pool_state
    verify: [config_digest_matches_baseline, target_pool_matches_baseline, unrelated_service_state_matches_baseline, allocation_still_running]
  retained_logs:
    read_after_teardown: true
    record: [byte_size, digest, readiness_and_teardown_tail]
  forbidden: [cancel_running_allocation, restart_running_allocation, remove_production_registration]
```

### Expected Output

- The pre-existing allocation remains RUNNING with only its original wrapper or external steps.
- The temporary registration is gone, its holder drained and exited cleanly, and no test replica step remains.
- The original configuration digest and target pool state match the baseline; unrelated service state matches the baseline counts, digest, and health.
- Retained step logs remain readable after teardown and contain the readiness and teardown tail.
- The report states the result, before and after baseline values, drain evidence, and each verification limit.
- For a fresh-allocation run, a recorded before and after plan, the named capacity source and its state, a classified probe result, and an owner request when capacity must be re-registered.

## References

- [Host-bound admin CLI: overlap step and release tree](host-bound-admin-cli-overlap-step-release-tree.md) — overlap step sizing and placement inside a running job.
- [Nested scheduler step GPU overlap](slurm-nested-step-gpu-overlap.md) — share devices with the step that already holds them.
- [Pool down drains donation holders](pool-down-drains-donation-holders.md) — a pool down or cycle can drain holders; do not use it to clean up a temporary test.
- [Rehearsal shares production state store identity](rehearsal-shares-production-state-store-identity.md) — do not alter or remove a record you did not create.
- [Bounded startup log head and tail](bounded-startup-log-head-and-tail.md) — bounded log collector rules; use this entry for post-teardown log evidence of a validation gate.
- [Agent shell inherits scheduler allocation](agent-shell-inherits-scheduler-allocation.md) — inherited scheduler context that changes where a launch lands.

## Attribution

Generalized from a project-specific GPU/scheduler service-validation and corruption-reproduction runbook, with the concrete cluster, hardware, scheduler, engine, and checkpoint details removed. The transferable core — fresh-allocation-by-default, layered failure isolation, single-variable ablation, and cleanup-as-validation — is host- and project-neutral. A later branch for capacity-limited validation adds temporary borrowing of a running allocation and baseline restoration; its concrete identifiers and configuration values are also withheld.
