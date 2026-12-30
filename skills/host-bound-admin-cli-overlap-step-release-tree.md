---
name: host-bound-admin-cli-overlap-step-release-tree
description: "Run an admin CLI whose service listens on a local socket of another cluster node, or select the account for a composite admin command whose local driver reads service-owned files. Use when: (1) the CLI reports the socket is refused and the service heartbeat names a different host, (2) ssh to that host is blocked, (3) the service rejects the request with a context mismatch, because the CLI tree carries the wrong context or the operation requires a context the receiving service does not have, (4) a mutating call returns an unconfirmed reply, (5) a programmatic re-entry loops on 'step creation temporarily disabled', (6) a warning names a remediation command whose context gate excludes the context that emitted the warning, (7) the typed admin route works, but a composite command reports the service dead or a permission refusal because its local driver reads service-owned private records, or (8) an owner says a service-principal gate is available, local credential or write checks fail, and you must classify which admin subcommands run inside the service process and which run in the caller process. Launch the CLI as an overlapping scheduler step inside the service job with an explicit CPU count and timeout, use the CLI from the release tree the service runs, keep private file modes, run a full local driver as the service account, classify each subcommand by execution identity, and never retry an unconfirmed mutation."
category: tooling
date: 2026-11-20
version: "1.4.0"
user-invocable: false
tags: [slurm, srun, overlap, admin-cli, operator, unix-socket, audit-log, mutating-request, release-tree, service-owned-files, local-driver, account-boundary, forwarded-command, execution-identity, service-principal, gate-claim]
---

# Host-Bound Admin CLI: Overlap Step and Release Tree

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-20 |
| **Objective** | Run a mutating admin command (reset a breaker, set a pool size) against a service that accepts requests only on a node-local socket, or select the account for a composite admin driver with service-owned local inputs. |
| **Outcome** | Operational. The command reached the service from another node, each failure had a distinct cause and fix, and the boundary between administrator API authority, service-owner local file access, and forwarded versus local subcommand execution was mapped. |

## When to Use

- The CLI prints "socket refused" and a heartbeat file names the node that owns the service.
- The CLI offers a host-selection flag, but the flag only picks a socket path on the current node. It does not forward the call.
- ssh to the service node fails (for example host-key verification) and you must not change ssh trust.
- The service accepts the connection and then rejects the request with a context or version mismatch.
- The service rejects the request with a context error, but the CLI is already the release tree the service runs. The operation carries its own context gate, not a CLI-tree mismatch.
- A mutating call ends with "outcome not confirmed".
- A programmatic helper or release driver re-enters the service job with `srun --jobid=<job> --overlap --mem=<size>` and omits a CPU count or a bounded timeout.
- `srun` repeats `step creation temporarily disabled, retrying (Requested nodes are busy)` while the job is RUNNING and the node has free CPUs. This is the unsized-step symptom, not proof of node congestion.
- A typed administrator request succeeds, but a composite command (for example a release cutover driver) reports the service dead, unreadable, or permission denied because its local driver reads service-owned private records (release manifest, service heartbeat, runtime state, logs, or key files).
- An owner says a service-principal gate is available, but local credential or filesystem checks fail. The admin CLI has both server-forwarded subcommands and subcommands that run in the caller process.

## Verified Workflow

1. Find the service node from the heartbeat or the diagnostic. Find the service's scheduler job on that node.
2. Run the CLI as an overlapping step inside that job: `srun --jobid=<job> --overlap --mem=0 -c1 -N1 -n1 --time=5 <cli> ...`. A short test first (`hostname`) proves the step starts and the node is right.
3. Size the step explicitly in manual calls and in programmatic helpers. Without `--mem=0 -c1` the step can wait without limit or fail with "Unable to create step ... already completing" while the job is still RUNNING. When the job's CPUs are all held by its current steps, an overlap step that sets `--mem` but no CPU count loops on "step creation temporarily disabled, retrying (Requested nodes are busy)" without limit; the node can still have free CPUs. Put a CPU count in the generated argument vector and a bounded timeout on the subprocess. Audit each helper that builds an overlap step: one path can pass `-c` while another omits it. A wall-clock `timeout` around a queued step call gives exit 143 and no output. That result is not a service failure (see the queued-srun timeout lesson).
4. Take the CLI from the release tree that the running service uses. Read the service process command line on its node (`/proc/<pid>/cmdline`) to find the tree. A CLI from a development checkout can carry a different registered context and be rejected as "context does not match". A rejected request changes nothing.
5. When the transport works and the CLI is already the release tree the service runs, but the operation still refuses with a context error, the operation carries its own context gate. The operation runs under the context that the receiving service binds; the client cannot choose it. Read the context class the error names. Check which running service binds a context that satisfies the gate, and route the call there. If no running service satisfies the gate, report the blocker and let the owner decide. Do not force the operation or start a stopped service. A warning can name a remediation command whose gate excludes the context that emitted it; check that gate before you promise the fix.
6. Separate API authority from local service-owner access. A composite admin command can use the operator route for typed effects and still read service-owned records directly on the shared deployment root. When a simple read or typed request succeeds but the composite command reports the service dead or a local permission refusal, check the owner and mode of each local input. Private records often have mode 0600 and their directories 0700, so membership in the service group does not let a human administrator account read them. An unreadable heartbeat can make a live service look dead in local preflight. Do not loosen the private modes and do not treat the result as an outage or a credential failure. Run the full composite driver as the service account in the service-owned allocation; use the administrator account for approval, typed admin requests, and readback. A branch promotion is a forge operation with its own review and merge authority; the admin CLI driver does not create or merge it. A forwarded subcommand runs inside the service process, so its credential checks, local file access, and scheduler submissions use the service identity. A subcommand whose driver runs in the caller process keeps the caller identity for local reads, writes, and submissions, even when the admin request is authorized. Read the CLI dispatch, or observe the owner of a new file or scheduler job for each subcommand. Probe each exact command with the smallest authorized action before you report a gate as available or blocked. A gate is available only on the command path whose execution identity matches the required principal.
7. Check target names against the service's registry before you mutate. List the registered pools or models from the release data and the service state directory. A near-miss name fails with a missing-file error, and a name with no breaker state answers "nothing was reset". Ask the owner when no registered name matches. Do not guess a nearby name.
8. If the reply says the outcome is not confirmed, do not retry. Find the request ID in the service audit log and read the `phase` and `ok` fields of every entry near that time. A `completed` handshake entry is not the action. A later `rejected` entry means the action did not run. The audit log also separates the two failure classes: no entry for the request ID means the call never reached the service, and an `accepted` entry followed by `completed` with `ok=false` means the service received the call and refused or failed the operation.
9. After a successful call, state the accepted value and the convergence delay. Read the live state again before you claim the final result.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Ran the CLI from the local checkout on another node. | Socket refused; the heartbeat named a different node. | The host flag selects a path only. Run on the service node. |
| Attempt 2 | `ssh` to the service node. | Host-key verification failed. | Do not alter ssh trust. Use a step in the service job. |
| Attempt 3 | `srun --overlap` with no step sizing, wrapped in `timeout`. | Hung, then "Unable to create step". | Add `--mem=0 -c1 --time`, and test with `hostname`. |
| Attempt 4 | Used the development-checkout CLI for the mutation. | Context mismatch; the audit log showed a rejected request. | Use the CLI from the release tree that the service runs. |
| Attempt 5 | Guessed a model name from a job name. | "No blocked breaker" or a missing cookbook file. | Verify names against the registry first. |
| Attempt 6 | An automated driver re-entered the service job with `srun --jobid=<job> --overlap --mem=2G` and no CPU count or timeout. | The job's CPUs were fully held by its batch and service steps. The step printed `step creation temporarily disabled, retrying (Requested nodes are busy)` for about 54 minutes until the driver was killed. | Pass a CPU count (`-c`) in every overlap step and add a bounded timeout to automated callers. A short probe started with `--mem=2G -c 1` and looped with `--mem=2G` only. |
| Attempt 7 | Ran a context-gated operation from the service host with the release-tree CLI. The transport worked. | The operation refused with a context error: it requires a context that the receiving service does not have. The CLI tree was already correct. | The operation binds the receiving service context; the release-tree fix does not apply. Check whether a running service satisfies the gate, and report the blocker when none does. |
| Attempt 8 | Ran a composite release cutover driver from an administrator account whose typed admin requests the service accepted. | The driver read service-owned records directly. The private heartbeat was unreadable, so local preflight classified the live service as dead and would refuse. | API authorization does not grant local service-owned file access. Keep private modes and run the full driver as the service account; use the admin account for approval, typed requests, and readback. |
| Attempt 9 | An owner comment said service-principal access and a required artifact were available. A local credential check failed, and the caller could not write the service-owned store. | A forwarded admin subcommand submitted a scheduler job as the service principal, while a locally executed build-and-publish command kept the caller identity and could not write the store. | Classify each subcommand by execution identity and probe the exact path. A local failure does not prove the entire gate is blocked, and one forwarded success does not give a local subcommand service-principal access. |

## Results & Parameters

| Item | Rule |
| ----- | ----- |
| Step form | `srun --jobid=<service job> --overlap --mem=0 -c1 -N1 -n1 --time=5 <release-tree cli> <command>` |
| Automated re-entry | Include a CPU count and a bounded timeout in the generated `srun` command, and test the generated argument vector before a long run. `--mem` alone does not size the step for placement while the job's CPUs are held. |
| CLI source | The tree named in the service process command line. |
| Unconfirmed mutation | Never retry. Read the audit log by request ID first. |
| Zero-size request | Setting a pool size to 0 is accepted for a registered name. Report it as "desired=0", not as "drained". |
| Context-gated operation | The operation runs under the context that the receiving service binds; the client cannot choose it. If the CLI is the correct release tree and the transport works but the operation refuses with a context error, check the gate against the running services. If none satisfies it, report the blocker; do not force the operation. |
| Composite local driver | A typed admin credential proves operator authorization only. Check local inputs for service-owner read/write access; do not relax 0600/0700 modes. Run the full driver as the service account, not the administrator account. |
| Subcommand execution identity | A forwarded admin subcommand runs inside the service process and uses the service identity for credential checks, local paths, and scheduler submissions. A locally executed subcommand uses the caller identity. Probe each exact path and observe the scheduler job owner or new file owner before you report a gate state. |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared cluster with an allocated service job | Isolated probes on a job whose CPUs were fully held | An overlap step with an explicit CPU count (`-c 1`) started; the same step without `-c` looped on `step creation temporarily disabled`. |
| Shared-cluster deployment | Administrator account with a valid credential and a service-owned deployment root | Typed admin reads worked; the local cutover driver could not read service-owned manifest, heartbeat, runtime-state, log, and key files or enter the service job. See [notes](host-bound-admin-cli-overlap-step-release-tree.notes.md). |
| Shared cluster with a multi-subcommand admin CLI | Owner said service-principal access was available; local credential and write checks failed | A forwarded subcommand submitted a scheduler job owned by the service principal; a local build-and-publish subcommand could not write the service-owned image store. See [notes](host-bound-admin-cli-overlap-step-release-tree.notes.md). |
