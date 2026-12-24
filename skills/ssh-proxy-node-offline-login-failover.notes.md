# Notes: ssh-proxy-node-offline-login-failover

Supporting evidence for the main entry. Privacy-checked: no internal hostnames, paths, account identifiers, cluster names, or job identifiers.

## Source provenance

- Distilled on 2026-12-22 from one live incident on a shared compute cluster with tunneled SSH access and a Slurm-managed long-running batch job.
- Disposition: create. Corpus inspection and open-PR discovery found no merged entry or open pull request for this intent. Related entries cover scheduler walltime expiry, attach-step lifetime, and stale provider state after local tunnel outages; none covers a login-node agent outage with a live job.
- Local discovery revision: `1b4583cdb6bebd0693a1e9a4f5a93ada887fb1f1` (local checkout branch was not `main`; freshness refresh was unavailable). The delivery base is the default-branch commit `098cd64acff5b408a2157d57d099731725c6b639`, resolved from the local remote-tracking branch and the GitHub API at preparation time.

## Evidence from the incident (generalized)

- The proxy failed for `<login-a>` with `failed connecting to host <login-a>: ... no tunnel connection found: no node reverse tunnel for <node-id> found`.
- The debug trace printed `MFA is not required to access resource` before the same tunnel failure. This was a fallback log line; the requested MFA path was not needed.
- `<login-b>` worked and returned its hostname and uptime. `<login-a>` kept failing with the same tunnel error.
- The proxy node listing still showed `<login-a>` with the tunnel connection mode. The node record expiry was older for `<login-a>` than for `<login-b>` at the same time; this is consistent with a stale heartbeat near the incident start. The record remains until its lease expires.
- The scheduler record for `<job-id>` showed `RUNNING`, a long elapsed runtime (about 25 days), an unlimited time limit, and one compute node. `scontrol` showed the allocation was submitted from the failed login node.
- `srun` printed `task 0: Killed`, `srun: forcing job termination`, `Munge decode failed: Failed to access "/run/munge/munge.socket.2": No such file or directory`, a decoded credential date at `Wed Dec 31 23:59:59 1969`, and `MESSAGE_TASK_EXIT has authentication error: Unspecified error`. These were client-host munge and step-termination symptoms, not a batch-job exit record.
- The SSH client reported `wait: remote command exited without exit status or exit signal` when the channel closed. The scheduler state was the proof that the job continued.

## Useful commands

```bash
# Failure probe (failed node)
tsh ssh <user>@<login-a> 'hostname; uptime'

# Healthy sibling probe
tsh ssh <user>@<login-b> 'hostname; uptime'

# Scheduler state from the healthy sibling
tsh ssh <user>@<login-b> 'squeue -j <job-id> -o "%.18i %.9T %.10M %.20R"; scontrol show job <job-id> | grep -E "JobState|RunTime|TimeLimit|AllocNode"'
```

## Verification limits

- The failing login node was not reachable for direct inspection. The offline node agent and missing `munge` socket are inferred from the proxy error, the older node expiry, the remote `srun` errors, and the failed connection path.
- No service restart was attempted. The behavior after an administrator restarts the node agent and `munge` is not verified.
- The sibling login node ran scheduler read-only queries and returned its hostname; job state was confirmed `RUNNING`. Shared storage was not written during diagnosis.
