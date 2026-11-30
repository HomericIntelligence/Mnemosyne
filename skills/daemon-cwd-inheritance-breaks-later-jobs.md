---
name: daemon-cwd-inheritance-breaks-later-jobs
description: "Use this skill when a long-running daemon or supervisor keeps answering requests, but every new child process or scheduled job it submits fails with a getcwd-class error. It diagnoses a stale working directory the daemon captured once at its own launch, and fixes it by relaunching the daemon with an explicit, stable working directory."
category: debugging
date: 2026-11-28
version: "1.0.0"
user-invocable: false
tags:
  - daemon
  - cwd
  - getcwd
  - worktree
  - supervisor
  - scheduler
  - stale-directory
  - process-state
---

# Daemon CWD inheritance breaks later jobs

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-28 |
| **Objective** | Diagnose and fix a running daemon that silently keeps a deleted working directory, so every new child job it submits fails with a `getcwd`-class error. |
| **Outcome** | Successful: root cause identified at the daemon's own process state, fixed by relaunching with an explicit, stable working directory. |

## When to Use

- A long-running daemon, supervisor, or operator process keeps responding to
  requests and reports itself healthy, but every new child process or
  scheduled job it submits fails quickly with an error such as
  `getcwd: cannot access parent directories: No such file or directory` or
  `shell-init: error retrieving current directory`.
- The failure surfaces deep inside a generic-looking subprocess or scheduler
  step, with no apparent link to a recent change.
- An ephemeral workspace (for example, a Git worktree created for one task)
  was deleted as routine cleanup shortly before the failures began, and the
  daemon that submits the failing jobs was started from inside that
  workspace at some point in the past.
- Restarting or re-running only the client/CLI that talks to the daemon, from
  a stable directory, does not fix the failures.

## Verified Workflow

### Quick Reference

```bash
# Read the daemon's OWN current working directory, not the caller's.
readlink -f /proc/<daemon_pid>/cwd

# For a workload scheduler, a newly submitted (already-broken) job often
# records its own working directory at submit time too. Checking that is
# often faster than reaching the daemon's own host:
scontrol show job <job_id> | grep -i workdir
```

A path that resolves to a workspace that no longer exists confirms the cause.

### Suggested Approach

A long-running daemon or supervisor process reads its current working
directory once, at its own launch time, from whatever shell started it. If
that directory was an ephemeral workspace and it is later deleted as routine
cleanup — entirely correctly, by the normal rules for cleaning up after a
merged or finished task — the daemon itself does not crash immediately. It
keeps running and keeps answering requests, because an already-running
process does not re-read its cwd from disk. But every *new* child process or
job it submits from then on inherits that same, now-deleted working
directory, and each of those fails with a `getcwd`-class error, often deep
inside a generic-looking subprocess, with no obvious link back to "a
workspace was cleaned up."

A client or CLI invoking the daemon from a perfectly stable directory does
not help diagnose or fix this: the working directory that matters is the
daemon's own, not the caller's.

To diagnose, do not trust the invoking client's cwd. Read the actual
long-running process's own cwd directly, for example
`readlink -f /proc/<pid>/cwd` on Linux, or run that same check through a
remote exec on whatever host the daemon lives on. For a workload scheduler, a
submitted job also records its own working directory at submit time (for
example, a Slurm job's `WorkDir=` field in `scontrol show job <id>`).
Checking a newly submitted, already-broken job's own recorded working
directory is often the fastest way to confirm the parent daemon's stale cwd,
without needing to inspect the daemon's `/proc` entry directly. A path that
matches a now-nonexistent ephemeral workspace confirms the cause.

To fix it, the running daemon itself must be relaunched with an explicit,
stable working directory that is guaranteed not to be deleted for the
daemon's lifetime. The launch wrapper should `cd` to that stable path (and
fail loudly if that `cd` fails) before it execs the real daemon command,
rather than relying on whichever directory the operator happened to be in at
launch time. Simply recreating or repairing the deleted directory does not
fix an already-running daemon: the daemon already has the old inode or path
baked into its own process state and does not notice a replacement created
at the same path afterward. Any job or step that was already submitted and
inherited the bad cwd before the daemon is fixed must also be cancelled and
resubmitted after the fix, not retried as-is, because retrying reproduces the
same stale cwd.

When a step in this workflow is unavailable — for example, no direct host
access to read `/proc/<pid>/cwd` — fall back to the scheduler's own recorded
working directory for a freshly submitted job, since that is frequently
sufficient to confirm or rule out this cause without needing process-level
access to the daemon's host.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Relaunch only the client | Restarted only the client/CLI command from a stable directory, assuming that would fix submission. | The daemon, not the client, is what actually submits the downstream jobs; the daemon's own cwd was still stale, so new jobs kept failing identically. | The working directory that matters is the daemon's own process state, not the caller's. Always check the long-running process, not the short-lived invoker. |
| Retry the same submission | Assumed the error was a transient scheduler or filesystem hiccup and retried the identical job submission. | It failed identically every time, because the cause was a permanently dead directory baked into the daemon's process state, not a transient condition. | A `getcwd`-class failure that repeats identically on retry is a structural problem (stale process state), not a flake; stop retrying and go look at the daemon's own cwd. |
| Chase the wrong subsystem | Misread a retry/backoff loop in the daemon's own health-check or job-submission logic as the root cause, and spent time tuning that logic. | The real cause was this unrelated cwd staleness surfacing through a completely different subsystem than the one being debugged, so changes to the retry logic had no effect. | When a failure is generic and repeats across otherwise-unrelated subprocesses, check the parent daemon's own working directory before assuming the failure lives in whichever subsystem first reported it. |

## Results & Parameters

### Configuration

```yaml
diagnosis:
  check: daemon_own_cwd
  methods:
    - "readlink -f /proc/<daemon_pid>/cwd"
    - "scheduler job record, e.g. `scontrol show job <id>` WorkDir field"
fix:
  action: relaunch_daemon
  launch_wrapper: "cd /stable/permanent/path || exit 1; exec <daemon-command>"
  stable_path_requirement: "must outlive the daemon process; never an ephemeral worktree or task-scoped workspace"
  post_fix_cleanup: "cancel and resubmit any job/step that inherited the stale cwd before the fix; do not retry as-is"
```

### Expected Output

- The daemon's own `/proc/<pid>/cwd` (or the scheduler's recorded `WorkDir=`
  for a freshly submitted job) resolves to a path that no longer exists,
  matching a deleted ephemeral workspace.
- After relaunching the daemon with an explicit stable working directory, new
  jobs it submits no longer fail with `getcwd`-class errors.
- Jobs submitted before the fix continue to fail until they are cancelled and
  resubmitted; they are not expected to self-heal.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal operator/scheduler deployment | One operational incident: a long-running operator/supervisor daemon for a scheduled-job deployment, launched from an ephemeral Git worktree that was deleted as routine post-merge cleanup while the daemon was still running. | Confirmed by reading the daemon's own `/proc/<pid>/cwd` and a freshly submitted job's own recorded working directory, both pointing at the deleted path. Fixed by cancelling the broken job and relaunching the daemon via a wrapper that `cd`s to a stable path before exec. |

## References

- [daemon-startup-environment-provenance.md](daemon-startup-environment-provenance.md) — a related but distinct entry: same deeper principle (a long-running service inheriting ambient start-context state that it should instead receive explicitly), but a different concrete resource (a network connection setting, such as a loopback dial host or tunnel port, rather than a working directory), diagnosed and fixed differently (environment/cmdline inspection and explicit connection config, rather than `/proc/<pid>/cwd` or scheduler `WorkDir=` and an explicit stable cwd).
- [worktree-deleted-mid-session-recovery.md](worktree-deleted-mid-session-recovery.md) — covers recovering Git's own worktree metadata and the current session's shell cwd when a linked worktree path vanishes. This entry's concern starts where that one leaves off: a separate, already-running process that captured the old cwd before the path vanished, which that entry does not cover.
