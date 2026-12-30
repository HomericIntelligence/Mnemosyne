---
name: slurm-required-allocation-launch-placement
license: BSD-3-Clause
description: "Start cluster launches, servers, and batch work inside the owner-designated Slurm allocation (for example, a long-running interactive job such as `anode`) instead of on a login node. Use when: (1) an owner rule says launches on a cluster must run on an allocation node, (2) a service record uses 127.0.0.1 but the API refuses connections from the login node, (3) a temporary OpenCode or other loopback server is needed for a cluster user, (4) a batch client must reach a server that runs inside a compute allocation, (5) a launch command such as `sbatch`, a submit script, or an admin command runs from a login node, or (6) no RUNNING allocation exists for the user because the job is PENDING or not started."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - slurm
  - srun
  - allocation
  - login-node
  - placement
  - loopback
  - opencode
  - anode
  - job-launch
---

# Slurm Required Allocation Launch Placement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Place cluster launches, servers, and batch clients inside the Slurm allocation that the owner requires, not on a login node. |
| **Outcome** | Operational. A batch client ran as a step inside the required allocation and reached a compute-node loopback service. Temporary servers started on login nodes were stopped after the owner corrected their placement. The owner also stated that job launches on the clusters must run on the allocation (`anode`) node, and an overlap step in the running allocation printed the allocation node that the scheduler names. |

## When to Use

- An owner instruction says jobs on a cluster must run on an allocation node (for example, a long-running interactive `anode` job), not on a login node.
- A service record contains a `127.0.0.1` URL and a live scheduler job exists, but a request from the login node fails with connection refused.
- You need a temporary OpenCode V2 server, another loopback server, or a batch client for a cluster user.
- A client must call a server that binds loopback inside a compute allocation.
- A launch command (for example `sbatch`, a benchmark submit script, or an admin command) starts on a login node, and the owner requires launches on the allocation node.
- The user has no RUNNING `anode` job: the job is PENDING, or the allocation was never started.

## Verified Workflow

### Quick Reference

```bash
# 1. Find the running allocation the owner named for this user. Filter by the
#    owner and RUNNING state; multiple accounts can have jobs with the same name.
squeue -h -u <user> --name=<allocation-job> -t RUNNING -o "%i %t %M %N"

# 2. Run a launch command or a one-shot batch script inside that allocation.
#    This includes sbatch wrappers, submit scripts, and admin commands.
srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 --quiet <launch-command>

# 3. Start a server in a step that stays alive for as long as clients need it.
srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 <server-command>

# 4. Run the API client from a second step in the same allocation and node.
srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 --quiet python3 <client>
```

Applicability: the server step must remain alive while clients run. A step's process tree ends with the step. For a multi-node allocation, pin the client and server to the same node.

- A step that names `--jobid` can attach only to a job of the same user. Do not select another account's job.
- If the lookup returns no row, do not fall back to the login node. Start the allocation with the owner's helper (for example `<helper> up`), or report the PENDING state and scheduler reason as the blocker.
- The interactive helper attaches to a session on the allocation node. In a non-interactive SSH shell the helper can be absent from `PATH`; use `squeue` and `srun` directly in automation.

### Suggested Approach

1. **Resolve the required placement before any launch.** Look for the RUNNING allocation job the owner named, for the same user, and use its job ID. Apply the rule to every launch path: servers, batch clients, `sbatch` wrappers, benchmark submit scripts, and admin commands. Do not run the launcher from the login node and do not use `nohup` or a background shell there when the owner requires allocation-node execution.
2. **Handle an absent or pending allocation explicitly.** If `squeue` shows no RUNNING job, check the job state with the owner's helper or `squeue -j <job-id>`. Start the allocation when authorized (for example `<helper> up`), or report the PENDING state and scheduler reason as the blocker. A missing allocation is not permission to use the login node. For an interactive shell, `<helper>` attaches to the allocation node session; for a scripted non-interactive shell, use `squeue` and `srun` directly because the helper can be absent from `PATH`.
3. **Run the server inside a durable step.** Keep the `srun` step alive for the server lifetime; stopping that step tears down the server. Keep service records and logs under the user's state directory with restrictive permissions. A server startup log can contain a credential, so read it programmatically and do not display it.
4. **Run clients inside the same allocation node.** A server that binds `127.0.0.1` on a compute node is reachable from a step on that node, not from the login node. A login-node connection-refused error does not prove the service is down. Use an `srun --jobid=<job-id> --overlap ...` step for the client and keep it on the server node.
5. **Clear inherited scheduler context when a launcher runs inside another allocation.** If the shell driving `srun` already has `SLURM_*` variables, clear all except the controller pointer before naming `--jobid`, as in `agent-shell-inherits-scheduler-allocation`.
6. **Verify the placement inside the step.** Print `hostname` and `SLURM_JOB_ID` from the step, check `squeue -j <job-id> -s`, and compare the printed host with the node that `squeue -h -j <job-id> -o "%N"` names. A process that answers requests or starts jobs while running on a login node does not satisfy an allocation-placement rule.
7. **Remove temporary servers and their logs.** Stop the server step, confirm its port is closed, and remove startup logs and pid files that can hold credentials. Do not change the user's existing service record unless a restore is required.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Start a temporary loopback server with `nohup` on a login node | Launched `opencode serve` on login nodes for small user batches; requests succeeded, so the placement looked acceptable. | The owner corrected the placement: cluster jobs on these systems must launch on the allocation node, not the login node. | Placement policy applies even when a login-node process can serve requests. Start servers and batch clients as steps inside the required allocation. |
| Probe the service API from the login node | Read the service record and requested `/api/session/active` from the login node; got connection refused. | The server bound `127.0.0.1` inside a compute allocation; loopback is node-local. | Run the probe and the client from a step on the same allocation node before concluding the service is down. |
| Start a server on a login node to avoid allocation steps | Used a short-lived login-node server for convenience. | Non-compliant with the owner rule and stopped after correction. | Use the allocation job for both the server and the client, even for small batches. |
| Launch a job from the login node | Ran the cluster launch command in a login-node shell. | The owner stated the rule: job launches on these clusters must run on the allocation (`anode`) node, not on the login node. | Run the launcher, including `sbatch` and submit scripts, as an overlap step in the RUNNING allocation. |
| Call the interactive allocation helper in a non-interactive SSH shell | Ran `type anode` in a scripted `ssh <login> '...'` command. | The helper was in the user's local bin directory, on `PATH` only in a login shell (`not found` in the non-interactive shell). | In automation, query `squeue` and call `srun --jobid=<job-id> --overlap` directly. Keep the helper for interactive attach. |
| Assume a RUNNING allocation exists | Started with the allocation lookup and found no RUNNING job on a second cluster. | The owner's allocation job was PENDING on a restricted partition (reason: partition configuration). | Check the job state first. Start the allocation with the helper or report the PENDING reason; do not fall back to the login node. |

## Results & Parameters

### Configuration

```text
allocation lookup:  squeue -h -u <user> --name=<allocation-job> -t RUNNING -o "%i %t %M %N"
launch in step:     srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 --quiet <launch-command>
server step:        srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 <server-command>
one-shot client:    srun --jobid=<job-id> --overlap --nodes=1 --ntasks=1 --quiet <client>
interactive attach: <allocation-helper>
start allocation:   <allocation-helper> up
```

### Expected Output

- `squeue -j <job-id> -s` lists the launch, server, and client steps under the required allocation job.
- `hostname` printed inside each step matches the node from `squeue -h -j <job-id> -o "%N"`.
- The allocation lookup returns no row when the owner's job is PENDING or absent.
- A request to `http://127.0.0.1:<port>/...` succeeds from the allocation client step and fails from the login node.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Shared Slurm clusters, OpenCode V2 batch client | Interactive allocation job used as the required execution node. | A batch sender step ran inside the allocation and reached its loopback API; temporary login-node servers for other users were stopped after owner correction. |
| Shared Slurm clusters, job launch placement | Owner rule: job launches on the clusters must run on the allocation node. | An overlap step in the running `anode` allocation printed the allocation node that `squeue` names; a non-interactive shell did not find the interactive helper; on the other cluster the owner's allocation job was PENDING, so the RUNNING lookup was empty. See [notes](slurm-required-allocation-launch-placement.notes.md). |

## References

- [Agent shell inherits its scheduler allocation](agent-shell-inherits-scheduler-allocation.md)
- [Slurm step-lifetime server ownership](slurm-step-lifetime-server-ownership.md)
- [Two-party live test inside a donor allocation](two-party-live-test-inside-donor-allocation.md)
