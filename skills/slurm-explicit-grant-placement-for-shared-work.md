---
name: slurm-explicit-grant-placement-for-shared-work
license: BSD-3-Clause
description: "Charge shared-capacity Slurm work to the intended grant by setting account, Quality-of-Service (QOS), and partition from an owner-controlled cluster record. Use when: (1) a job or fleet must charge a shared grant, (2) donors or submitters have a different default association, (3) a shared command must not inherit the submitter's scheduler default, (4) a cluster profile supplies placement defaults, (5) production and non-production service work must charge different grants, even when one principal owns both, or (6) a production gateway or operator on a preemptible placement is preempted and the protected partition rejects the principal's QOS."
category: tooling
date: 2026-11-26
version: "1.2.0"
user-invocable: false
tags: ["slurm", "sbatch", "sacctmgr", "scontrol", "account", "qos", "partition", "placement", "shared-capacity", "cluster-profile", "preemption", "admissibility", "escalation"]
---

# Explicit Grant Placement for Shared Slurm Work

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-26 |
| **Objective** | Make shared-capacity jobs charge the owner-selected grant, not the submitter's Slurm default association. |
| **Outcome** | Successful. A shared command now reads a complete placement from a cluster profile. Tests cover the default, an explicit override, an absent record, a partial record, and a malformed record. A later case added selection by lane and owner: only the production service lane uses the base record, and every other lane or owner uses an optional non-production record. A later branch added admissibility handling: when the protected partition rejects the principal's QOS, keep queued jobs and request a scheduler grant before a profile change. |

## When to Use

Use this skill when one of these conditions applies:

- A job or fleet must charge a specific shared grant, such as donated capacity, a shared pool, or service work.
- The submitter can have a different default account or QOS, such as a personal, project, or legacy association.
- A command must work for many users without each user passing the placement.
- An owner-controlled cluster profile is the source of placement values.
- The same principal runs production and non-production service work, and only production may charge the service-only grant.
- A lane-only placement rule sends non-production work to a grant that its owner restricts to production.
- A production gateway or operator runs on a preemptible placement and the protected partition rejects the principal's QOS.
- Higher-priority jobs preempt those control-plane jobs, and they return to `PENDING` under the same job IDs.
- You are about to change the cluster profile to a partition or QOS that the scheduler rejects.

Do not use this branch when the gateway and operator-host jobs run and only worker replicas or floor holders are preempted. Use [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) for that pool-local branch. A stale public status record with a stalled supervisor is a symptom of control-plane preemption, not proof of a per-model pool fault.

## Verified Workflow

### Quick Reference

```bash
# 1. Find the submitter default and the allowed sets.
sacctmgr -nP show assoc where user="$USER" format=Account,Partition,QOS%60,DefaultAccount,DefaultQOS
scontrol show partition <partition> | grep -E 'AllowAccounts|AllowQos|Default'

# 2. Prove that a complete triple is admissible. This creates no job.
sbatch --test-only --account=<grant-account> --qos=<grant-qos> --partition=<partition> -t 1 --wrap true

# 3. Verify the charged values after submission.
scontrol show job <job-id> | grep -E 'Account=|Partition=|QOS='

# 4. If the protected placement rejects the triple, record the scheduler grant blocker.
scontrol show partition <protected-partition> | grep -E 'AllowQos|AllowAccounts|PriorityTier|PreemptMode'
sacctmgr -nP show assoc where user=<principal> format=Account,Partition,QOS
# A rejection such as "Invalid qos specification" is a grant blocker, not a pending wait.

# 5. Do not call a preempted control-plane lane recovered from one brief RUNNING job.
scontrol show job <gateway-job-id>,<operator-host-job-id> | grep -E 'JobState=|Reason=|StartTime=|Partition=|QOS='
```

Record selection when one principal owns production and non-production work:

```text
base record:       lane == production AND owner == service principal
non-production:    every other lane or owner
fallback:          the base record only when no non-production record exists
```

Applicability:

- Step 1 needs accounting rights. Without them, read `scontrol show partition` and ask the owner for the association.
- Step 2 is safe. The scheduler validates the request and creates no allocation.
- Step 3 answers for live jobs. Use `sacct` for completed jobs.

### Suggested Approach

1. Name the charge owner. Decide which grant pays for the work. Do not use the submitter's default as the answer.
2. Read the owner record. Put `account`, `qos`, and `partition` in one owner-controlled cluster profile record. Keep the record optional. A cluster without one keeps the submitter default.
3. Require a complete triple. If the record is present, reject it unless all three values are set. A partial record can pair one owner value with a submitter default and create an invalid or wrong charge.
4. Resolve every placement from the record. Pass all three values to every submission. Do not omit one value and rely on ambient `SBATCH_*` variables or the scheduler default.
5. Keep explicit flags on top. A caller override wins per field. Document that the account and QOS are one scheduler pair and should be overridden together.
6. Fail closed on a present-but-invalid record. Fall back only when the record is absent. A silent fallback recreates the defect.
7. Verify. Run `sbatch --test-only`. Then read the queued or running job record. Confirm the account, QOS, and partition. If the scheduler rejects the target triple, go to the protected-placement branch below.

### Protected Placement Refused by Scheduler

Use this branch when a production gateway or operator host is on a preemptible placement and higher-priority jobs preempt it, or before you move it to a protected partition.

1. Prove the protected triple with `sbatch --test-only`. Compare the partition `AllowQos` with the principal's association `QOS`. A rejection such as `Invalid qos specification` means the principal lacks that QOS grant.
2. Do not change the cluster profile to the rejected placement. Do not cancel queued control-plane jobs, submit replacement control-plane jobs by hand, or change scheduler policy. Those actions cannot make the protected placement admissible and can cause a gap or duplicate.
3. Keep queued or requeued jobs in place. A retry can start on a free node and then be preempted again. Do not call the lane recovered after a brief `RUNNING` window. Confirm that the gateway and operator jobs are `RUNNING` and that the health and discovery paths answer.
4. Report the blocker with the rejected command, the partition `AllowQos`, the association `QOS`, the current job states, `Reason=Priority` and start estimates, and the higher-priority jobs or saturated nodes that occupy the cluster. Request the owner or cluster administrator to grant the protected QOS to the service principal, allow the current QOS on the protected partition, or record a decision to accept preemptive exposure.
5. Apply the profile change only after the triple passes `sbatch --test-only`. Then release and verify through the normal deployment path.

### Lane and Owner Selection

Use this branch when one principal runs both production and non-production work, and only production may charge the service-only grant.

1. Keep one base record for the production service lane.
2. Add an optional non-production record for every other lane.
3. Select the base record only when the lane is production and the owner is the service principal.
4. Select the non-production record for every other lane or owner. Use the base record only when the non-production record is absent.
5. Do not select the base record by lane alone. A service principal can own a development or main deployment, and a lane-only rule charges that work to the production-only grant.
6. Treat an owner mismatch as non-production. This is the fail-safe branch.
7. Require the complete triple for both records.
8. Test each branch: production with the service principal, production with another owner, development, main, and an absent non-production record. Set the service principal in every fixture that exercises the owner gate. An unset value silently takes the fallback branch and hides the defect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Inherit the submitter default | Omitted `--account`, `--qos`, and `--partition` and let the scheduler choose | The scheduler used the submitter association and charged a different grant with a small cap. The job waited at the cap or consumed the wrong budget. | Set the triple explicitly from the owner record. |
| Override only the account | Passed `--account` and kept the profile QOS | The account and QOS pair was invalid or mixed two sources. | Treat the account and QOS as one pair. Select both from the same record or pass a matched pair. |
| Treat an invalid record as absent | Caught all profile errors and used the fallback | The command restored the submitter default with no warning. | Fail closed on a present-but-invalid record. Fall back only on absence. |
| Hardcode the grant in the command | Put the account name in the CLI default | The command broke other clusters and mixed policy with code. | Keep placement in the cluster profile. Keep the command cluster-neutral. |
| Lane-only default | Selected the base placement for every deployment lane | A non-production deployment owned by the same service principal charged the production-only grant. The grant had a small cap, so the job also waited at that cap. | Select the record by lane and owner. Keep an optional non-production record. |
| Change the profile to a protected placement before admission | Set the profile to a protected partition that rejected the principal's QOS | `sbatch --test-only` failed with `Invalid qos specification`; the principal had no grant for that QOS | Prove the triple with `--test-only` first. A missing grant needs a cluster-admin decision, not a profile edit. |
| Treat a brief control-plane start as recovery | Saw the operator host reach `RUNNING` and reported the lane recovered | The operator was preempted again, and the gateway remained `PENDING` with a multi-day start estimate | Check both gateway and operator jobs plus service health. A scheduler retry is not a durable protected placement. |
| Leave the outage as an implicit wait | Kept checking the queue without recording the rejected placement and the grant need | The queued jobs could not start while higher-priority work saturated the cluster | Report the exact rejection, job states, and start estimates, and request the grant or an owner decision. |

## Results & Parameters

### Configuration

```yaml
# Optional owner-controlled record in the cluster profile.
shared_work_placement:
  account: <shared-grant-account>
  qos: <shared-grant-qos>
  partition: <partition>

# Optional second record when one principal runs both kinds of work.
shared_work_placement_nonproduction:
  account: <non-production-account>
  qos: <non-production-qos>
  partition: <partition>

placement_admissibility:
  proof: sbatch --test-only --account=<account> --qos=<qos> --partition=<partition> -t 1 --wrap true
  sources: [scontrol show partition AllowQos, sacctmgr show assoc QOS]
  rejection: "Invalid qos specification"
  refused_actions: [profile change to rejected triple, cancel queued control-plane jobs, manual control-plane resubmission, scheduler policy edit]
  escalation: [rejected command, partition AllowQos, association QOS, current job states and start estimates, admin grant or owner decision]
  recovery_check: [gateway job RUNNING, operator-host job RUNNING, gateway health answers, discovery record current]
```

Rules:

- Absent record: use the submitter default.
- Present record: require all three fields.
- Invalid record: stop the command before submission.
- Explicit CLI flag: wins over the record.
- Base record selection: require both the production lane and the service-principal owner. Lane alone is not sufficient.
- Non-production record: use it for every other lane or owner. Fall back to the base record only when it is absent.

### Expected Output

- The submission arguments and the batch script contain the explicit account, QOS, and partition.
- Ambient scheduler variables cannot choose the placement.
- A cluster without the record behaves as before.
- An invalid record stops the command before it submits.
- A rejected protected placement records the exact `--test-only` refusal, the partition and association grants, current job states, and the owner or administrator decision needed before a profile change.
- A preempted control-plane service is recovered only when both the gateway and operator-host jobs are `RUNNING` and the service health and discovery paths answer, not when one job briefly starts or a replacement is queued.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared-capacity Slurm service | Production cluster with multiple account grants. A shared command changed from the submitter default to a profile record. | Behavior tests cover the default, an explicit override, an absent record, a partial record, and a malformed record. Identifiers are generalized. |
| Shared-capacity Slurm service | One service principal runs production and non-production deployments. | A lane-only base placement charged a non-production deployment to the production-only grant. The fix added a non-production record and an owner-gated resolver. Tests cover production with the principal, production with another owner, development, main, and an absent non-production record. Identifiers are generalized. |
| Production control-plane service on a shared Slurm cluster | Gateway and operator-host jobs on a preemptible placement were preempted by higher-priority work; the protected partition rejected the principal's QOS | `sbatch --test-only` failed with `Invalid qos specification`. Queued jobs were kept and the grant blocker was reported as an administrator decision. No profile change could make the protected placement admissible. See [notes](slurm-explicit-grant-placement-for-shared-work.notes.md). |

## References

- [sbatch(1) — batch submission and `--test-only`](https://slurm.schedmd.com/sbatch.html)
- [sacctmgr(1) — associations and QOS limits](https://slurm.schedmd.com/sacctmgr.html)
- [scontrol(1) — job and partition records](https://slurm.schedmd.com/scontrol.html)
- [Slurm account and partition discovery](slurm-account-partition-discovery.md) — commands that answer account and partition questions
- [Slurm multi-account capacity evaluation](slurm-multi-account-capacity-evaluation.md) — one account and one QOS per job
- [Slurm requeue loop escape](slurm-requeue-loop-escape.md) — detect repeated preemption and requeue and escalate when no admissible protected placement exists
- [Serving-pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) — pool-local replica or floor-holder preemption while the control plane serves
