---
name: ssh-proxy-node-offline-login-failover
license: BSD-3-Clause
description: "Recover access when a tunnel-based SSH proxy reports that a login node has no reverse tunnel or tunnel connection, and decide whether a killed attach step also ended the batch job. Use when: (1) an SSH proxy fails with no tunnel connection found or no node reverse tunnel, (2) a debug trace shows an MFA not-required line before the same tunnel error, (3) srun reports a killed task and forcing job termination during an attach, (4) srun reports a missing munge socket or authentication error, or (5) you must decide whether a scheduler job survived a lost login session."
category: debugging
date: 2026-12-22
version: "1.0.0"
user-invocable: false
tags: [ssh-proxy, reverse-tunnel, node-agent, login-node, failover, mfa, slurm, srun, munge, scheduler, outage-diagnosis, job-liveness]
---

# SSH Proxy Node Offline and Login Node Failover

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Classify a tunneled SSH proxy failure as a login-node agent outage, recover access through a healthy sibling login node, and avoid cancelling a batch job that is still running. |
| **Outcome** | Operational. The proxy had no live reverse tunnel to one login node while a sibling login node worked. Scheduler state showed the batch job still RUNNING; the killed task was the attach step. The failed login node also reported a missing munge socket. |

## When to Use

- An SSH proxy fails with `no tunnel connection found` or `no node reverse tunnel` for a login node.
- A debug trace shows `MFA is not required to access resource` before the same tunnel error.
- `srun` reports a killed task and `forcing job termination` during an interactive attach.
- `srun` reports `Munge decode failed`, a missing `/run/munge/munge.socket.2`, or a task-exit authentication error.
- You must decide whether a scheduler job survived a lost login session.
- A node still appears in a proxy node listing while the SSH connection to it fails.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the final proxy error. "no tunnel connection found" or
#    "no node reverse tunnel" means the node agent is offline.
<proxy-ssh> <user>@<login-a>

# 2. Test a sibling login node for the same cluster.
<proxy-ssh> <user>@<login-b> 'hostname; uptime'

# 3. Prove the batch job state from the healthy login node.
squeue -j <job-id> -o "%.18i %.9T %.10M %.20R"
scontrol show job <job-id> | grep -E 'JobState|RunTime|TimeLimit|AllocNode'
sacct -j <job-id> --format=JobID,State,ExitCode,Reason,Start,End,Elapsed,Timelimit

# 4. Reattach from the healthy login node. Do not cancel or resubmit a
#    RUNNING batch job.
<proxy-ssh> <user>@<login-b>
srun --jobid=<job-id> --overlap --pty bash
```

For a Teleport `tsh` client, `<proxy-ssh>` is `tsh ssh`.

### Suggested Approach

1. **Classify the tunnel error before you check credentials.** A failure such as `failed connecting to host <login>: ... no tunnel connection found: no node reverse tunnel for <node-id> found` means the SSH proxy has no live tunnel from the node agent. The node agent is offline or disconnected. The proxy cannot reach the node even when your login session is valid.
2. **Treat an MFA log line as a fallback message, not the cause.** A debug trace that prints `MFA is not required to access resource` followed by the same tunnel error only shows that the client checked MFA and then used the direct tunnel path. Do not change tokens, roles, or MFA settings; diagnose the tunnel.
3. **Prove a sibling login node works.** Connect to another login node for the same cluster and run a harmless command such as `hostname; uptime`. A successful answer proves that the proxy, your credentials, the cluster controller path, and shared storage path work. Use that node for the remaining checks. If no sibling node exists, report the node outage to the administrator and stop destructive actions.
4. **Compare node heartbeat records.** A node listing can still show the failed host because the auth service keeps the node resource until its heartbeat lease expires. Read the node record expiry (or heartbeat time) of the failed host and a healthy sibling. An older expiry on the failed host shows that its agent stopped heartbeating. A display such as `Tunnel` shows the configured connection mode; it does not prove that a tunnel is live. The actual SSH probe is the proof.
5. **Separate an attach-step kill from a batch-job failure.** `srun: error: <compute-node>: task 0: Killed` plus `srun: forcing job termination` can describe the interactive attach step. It is not proof that the batch job ended. Run `squeue` and `scontrol show job` from the healthy login node. A `JobState=RUNNING` result with the node list and elapsed runtime proves the allocation survives. Do not cancel, resubmit, or duplicate the job before that check.
6. **Read munge errors as a login-node service fault.** `Munge decode failed: Failed to access "/run/munge/munge.socket.2": No such file or directory`, a decoded credential at the 1969 epoch, and `MESSAGE_TASK_EXIT has authentication error` show that the `munge` daemon or its socket is unavailable on the host that runs the client. They do not show an invalid job or user credential. Ask the cluster administrator to check and restart `munge` (and the SSH proxy node agent) on the failed login node.
7. **Record the transport failure separately.** `wait: remote command exited without exit status or exit signal` describes an SSH channel that closed without an exit code. It is a transport symptom, not a job exit status. Keep it as evidence and use scheduler state for the job verdict.
8. **Recover with the healthy login node.** Run scheduler queries and reattach from the sibling login node. Pass `--jobid` and `--overlap` to `srun` when you attach to an existing allocation. If site policy requires all work to start from the failed node, report the exact blocked command and ask the administrator; do not kill a running allocation to clear the error.
9. **Report three separate facts.** State: (a) the failed login node's agent is offline; (b) a sibling login node works; and (c) the batch job state from scheduler accounting. Record the node-side service failure for the administrator as a separate item from the job result.

### Decision table

| Observation | Classification | Action |
| --- | --- | --- |
| Proxy error names no tunnel connection or no reverse tunnel for the node | Node agent offline | Use a healthy sibling login node; report the failed node |
| Debug trace has `MFA is not required to access resource` and then the tunnel error | Non-fatal fallback log | Ignore MFA as the cause; diagnose the tunnel |
| Failed node expiry is older than healthy sibling expiry | Stale node heartbeat | Treat the node record as unverified; test SSH |
| `srun` reports `task 0: Killed` and `forcing job termination`, but `squeue` shows `RUNNING` | Attach step killed | Keep the job; reattach from a healthy node |
| `srun` reports missing `/run/munge/munge.socket.2` or `Munge decode failed` | Login-node service fault | Ask an administrator to check `munge` on that node |
| `wait: remote command exited without exit status or exit signal` | SSH channel closed | Check node and job state independently |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treated the debug MFA line as the fault | Read `MFA is not required to access resource` as the cause and planned credential changes | The client was authorized; the final step failed because the node had no reverse tunnel | Read the final transport error first; the MFA line is a non-fatal fallback log |
| Trusted `srun: forcing job termination` as a job death notice | Planned to cancel or resubmit the long-running batch job after the attach failed | Scheduler state from a healthy login node showed the job still `RUNNING`; only the attach step was killed | Query `squeue` and `scontrol` from a healthy login node before any cancel or resubmit |
| Retried the failed login node | Repeated SSH attempts to the same login node after the first session ended | The node agent had no live reverse tunnel, so the proxy could not reach it | Test a healthy sibling login node and use it for recovery |
| Treated the `munge` error as a job credential problem | Looked for a fault in the job or user credential after `Munge decode failed` | `/run/munge/munge.socket.2` was missing on the login node; the daemon or socket was unavailable | A missing local socket is a node service fault, not a scheduler job fault |
| Treated the node listing as liveness proof | Read the node still present in the listing as proof that the node worked | The auth service keeps the node record until heartbeat expiry; the actual SSH probe failed | Compare heartbeat expiry with a healthy sibling and test SSH |

## Results & Parameters

### Configuration

```yaml
classification:
  proxy_error_patterns:
    - "no tunnel connection found"
    - "no node reverse tunnel"
  nonfatal_log_lines:
    - "MFA is not required to access resource"
  attach_step_signals:
    - "task 0: Killed"
    - "forcing job termination"
  node_service_fault_signals:
    - "Munge decode failed"
    - "/run/munge/munge.socket.2"
    - "authentication error"
  transport_end_signal: "remote command exited without exit status or exit signal"
  job_state_commands:
    - "squeue -j <job-id>"
    - "scontrol show job <job-id>"
    - "sacct -j <job-id> --format=JobID,State,ExitCode,Reason,Start,End,Elapsed,Timelimit"
healthy_sibling_probe: "<proxy-ssh> <user>@<login-b> 'hostname; uptime'"
recovery_rule: "Use a healthy sibling login node; do not cancel or resubmit a RUNNING batch job"
```

### Expected Output

- The failed login node returns a proxy error that names no tunnel or no reverse tunnel.
- The healthy sibling login node returns a shell and host information.
- Scheduler output shows the job state, elapsed runtime, time limit, and node list. A `RUNNING` state proves the batch job survived the lost attach session.
- The login-node `munge` socket error and the attach-step kill stay separate from the job verdict.
- The failed node is reported for administrator service recovery; the running job is kept.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared compute cluster with tunneled SSH access and Slurm | Live outage of one login node during an interactive attach to a long-running batch job | Proxy reported no reverse tunnel for the failed node; a sibling login node worked; scheduler showed the job still `RUNNING`; the failed node reported a missing `munge` socket. See [notes](ssh-proxy-node-offline-login-failover.notes.md). |

## References

- [slurm-walltime-expiry-outage-diagnosis](slurm-walltime-expiry-outage-diagnosis.md) — check scheduler accounting before crash forensics for a scheduler-managed service.
- [slurm-step-lifetime-server-ownership](slurm-step-lifetime-server-ownership.md) — keep an interactive server alive across attach and detach steps.
- [provider-host-stale-after-tunnel-outage](provider-host-stale-after-tunnel-outage.md) — the separate branch for stale provider models after a local SSH forward outage.
- [prove-long-running-process-liveness](prove-long-running-process-liveness.md) — prove liveness with an advancing signal, not silence or a listing.
