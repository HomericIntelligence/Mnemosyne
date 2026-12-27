---
name: shared-fs-hang-diagnosis-from-allocation
license: BSD-3-Clause
description: "Find the first cause, and why the outage lasted, when a scheduler-managed network service accepts TCP connections but never answers, and node access is denied. Use when: (1) every HTTP request hangs while the port is open and a published status record still says UP, (2) you cannot SSH to the node, (3) service logs show repeated health-probe timeouts or the supervisor and monitor logs stopped, (4) component logs report that a bound root changed its mode or identity, or (5) another operator already restarted the service and you must bound the onset and the duration from preserved logs and scheduler accounting, or (6) you review code that puts a file lock on a shared directory and must replace it, or (7) you retire a process record that still states the rule."
category: debugging
date: 2026-12-27
version: "1.4.0"
user-invocable: false
verification: verified-live
tags: [hang, shared-filesystem, flock, fuse, virtiofs, slurm, srun-overlap, request-wait-answer, accept-queue, proc, outage-diagnosis, root-identity-drift, estale, watchdog, no-file-lock, o-excl, atomic-replace, generation-check, compare-and-swap, elapsed-over-deadline, event-loop-blocked, deadline-parity, executor-thread, loop-lag-measurement, cache-lock, to-thread-tradeoff]
---

# Shared-Filesystem Hang Diagnosis From Inside The Allocation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-24 |
| **Objective** | Decide, with evidence taken before any restart, why a service that accepts connections gives no reply, and why supervision did not recover it. Rule causes in or out in a fixed order. |
| **Outcome** | Operational. A live outage was narrowed to threads that wait on a pending shared-filesystem request. A second stall had a different cause: a bound root changed its mode. |
| **Verification** | verified-live on a production-like cluster. Names, paths, job numbers and counts are generalized. A kernel stack for the blocked thread was not readable, so the exact lock file was inferred and not proved. |

## When to Use

- Connections to the service port succeed, but every request (including health and metrics) times out.
- A published status or discovery record still reports the service as up. That record does not test the live path.
- Node access is denied (SSH), but you can read the service logs and you own the scheduler job.
- Service logs repeat "health probe failed: read timeout" and the supervisor, monitor or fleet-report log stops or shows "read operation timed out".
- A component log says a bound root "changed during root resolution" with a different mode, owner or inode.
- Another operator already restarted the service; only preserved logs, the scheduler record and the new generation remain.
- You must review, or write, code that locks a file on a shared directory.
- You retire a process record that states the rule, and the maintained policy page must take the claim.
- Deadline-wrapped storage operations report elapsed seconds several times larger than their configured deadlines, across many wrapped operations at once. The wrappers did not fail; the loop thread that runs them is blocked by unbounded inline work.

## Verified Workflow

### Quick Reference

```bash
# Read-only probe inside the running allocation. Use a script file, not a long -c string.
# Give it up to 150 s. One attempt returned in seconds, an earlier one hung for 60 s.
srun --jobid=<job> --overlap --ntasks=1 -N1 -c1 --mem=0 --time=3 bash probe.sh > out.txt 2>&1

# probe.sh: what to collect
ss -tnl 'sport = :<port>'                      # listen row: Recv-Q = accept backlog now, Send-Q = backlog limit
ss -tan '( sport = :<port> )' | awk 'NR>1{c[$1]++}END{for(k in c)print k,c[k]}'
free -g | head -2; ulimit -n
ps -eo pid,ppid,etimes,nlwp,rss,stat,wchan:22,args --sort=-rss | head -15
for t in /proc/<pid>/task/*; do echo "$(cat $t/comm) $(cat $t/wchan)"; done | sort | uniq -c
ls -l /proc/<pid>/fd | awk '{print $NF}' | grep -E 'lock|\.lck'   # open lock files on shared storage
# Wrapped ops log elapsed far above their deadline: the loop thread is blocked
# by unbounded inline work on the same loop. Fix the peer without deadlines.
```

### Suggested Approach

1. **Save evidence first.** Copy the tail of every component log, the status records, and the scheduler job and node records to a directory outside the service tree. Do this before any restart. A restart destroys live process state.
2. **Confirm the live path is dead.** Probe with a short timeout. Do not trust the published record or the status command that reads it.
3. **Collect a process snapshot from inside the allocation** (Quick Reference). An `srun --overlap` step runs in the job's own resources, so it needs no node login. Write output to a file. If the step hangs, wait longer and retry once before you decide it is unavailable.
4. **Rule causes out in this order, and name the evidence for each:**

   | Cause | Evidence that rules it out |
   | --- | --- |
   | Accept-queue backlog | Listen row has `Recv-Q` near 0, far below `Send-Q`. |
   | File-descriptor exhaustion | Largest per-process fd count is far below `ulimit -n`. |
   | Memory or cgroup limit | `used` is small in `free -g`; the largest RSS is a small part of the reservation. Scheduler `MaxRSS` close to `AveRSS` shows no steep growth. |
   | Neighbour job interference | Neighbour CPU and memory do not touch the allocation; the service processes are idle, not CPU-bound. |
   | Scheduler walltime kill | Job accounting shows the job within its walltime limit, with no scheduler kill record. |

5. **Read the kernel wait channel of every thread.** `wchan = request_wait_answer` means the thread waits for a reply to a pending FUSE or virtiofs request. A blocking `flock`, or any call on a stuck shared-storage path, shows this state. Threads in `futex_wait` or `ep_poll` are idle or waiting for the blocked thread. A blocked event loop makes every request hang while the port stays open. An `ESTALE` (stale file handle) error in any component log corroborates a storage-side event (server restart, failover or remount); it supports this branch and asks for a check of the storage event logs where they are readable.
6. **Read the elapsed-over-deadline signal.** A deadline wrapper reports elapsed time only after it returns. When many wrapped operations at once report elapsed seconds several times their configured deadline, the wrappers did not fail. Their timers could not fire because the loop thread that runs them is blocked by unbounded inline work. Find the operation that shares that loop without a deadline, such as a periodic snapshot write or a per-request read, and move it behind the same bounded off-loop mechanism. Do not treat a wrapped component as healthy only because the wrapper exists: its elapsed includes the blocked stretches, and a component without the deadline mechanism is the outage path even when its peers are protected.
7. **Find the blocking call in the code.** List open file descriptors of the blocked process that point to lock files on shared storage. Search the source for `fcntl.flock` with `LOCK_EX` or `LOCK_SH` and no `LOCK_NB`. A repository rule that "shared storage takes no file lock" does not prove that every call site follows it. Report the lock as inferred if the thread stack is not readable.
8. **Fix the cause class, not only the process.** Do not replace a blocking lock with a bounded `LOCK_NB` loop. A file lock on shared storage can wait without limit, even when the call is non-blocking, because the wait can be inside the storage client. Remove the lock itself. Restart only to restore service.
9. **Record the duration cause when it differs from the first cause.** If a wedged worker ran for many minutes, read the supervisor gate. A gate that counts a live PID or a fresh aggregate heartbeat as liveness preserves a wedged child without limit. The gate must ask for progress evidence from each worker and bound how often a disagreeing freshness signal may extend preservation before the supervisor restarts the child.
10. **Keep a backstop for any remaining shared-path call.** The replacement from step 8 removes the lock. The file call beside it can still stop against a dead storage server. Keep a progress-based watchdog as the backstop, and test the fix against a dead-server path, not only a contested-lock path.

### Verified fix: move the blocking operation off the loop

The outage-fix step 6 moves the unprotected operation (a per-request read, a periodic snapshot write, a metadata build) behind an off-loop mechanism. Two non-obvious decision points apply when that move is reviewed.

1. **Mechanism.** For storage-heavy work, keep the bounded off-loop mechanism: a small pool of threads with a deadline, the same code path the peers use. For small synchronous work in a request path (a metadata build, a cookbook selection, a pin-file read), `asyncio.to_thread` is the accepted pattern when the codebase already uses it: it keeps the loop free of both the CPU cost and the synchronous opens. Do not leave either class of work directly on the loop.
2. **Measure loop lag, not per-call latency.** The loop is the latency-critical constraint, not the call's wall time. Measure a background probe that sleeps for a fixed interval and records the overshoot, or measure the stretch in which the loop was fully blocked. Per-call latency alone hides both the fix and the regression. Count calls and bursts in the window, not just the mean.
3. **Expect a throughput cost under saturation.** Executing the same small work in executor threads moves it off the loop but does not make it faster: threads share the GIL, so a burst of calls can see per-call latency grow substantially while the loop stays responsive. Do not report the move as a latency win. Report the two honestly: loop lag and call count.
4. **Lock the cache that the loop shares with the executor.** A plain dict or deque read-check-insert shared by the loop and by executor threads is a stale-cache race: two threads can both miss the cache, both build the same entry, and both evict. Lock the read, the insert, and the eviction as one unit.

### Rule: shared storage takes no file lock

Do not put a file lock on a shared directory. Do not call `fcntl.flock`, `fcntl.lockf`, or one of their `LOCK_*` constants on a shared directory. A lock on shared storage can wait without a limit, and the waiting process stops taking requests when it does.

Use one of these instead:

| Need | Use |
| --- | --- |
| One winner claims work | An exclusive create, such as `os.O_EXCL`. |
| One record is published | An atomic replace, such as `os.replace`. |
| Read-modify-write without lost updates | A generation check, a compare-and-swap update. |

Keep the lock only where the owner is one node. A node-local per-port lease is such a site. A lock there cannot block on the storage server.

State the rule where reviewers read it. Do not add a test that scans the source to prove the rule. A scan test passes when a new call site uses an alias, and it fails when the source changes shape. Review is the control.

Give the review control a live home. A claim in a separate process record, such as a plan, an issue, or a decision record, does not control the rule. The claim goes stale when the policy changes or when a sweep retires the record, and a repository test that guards the prose then blocks the change. Put the rule in one maintained policy page that a documented check covers.

1. When you retire a record, find its policy claim and change both in the same change.
2. If a repository check asserts the policy text, make the edit that the check requires in the same change. Report the exact check and result.

Do these checks in review, against the code, not by grep alone:

1. Find each lock call site and the path it locks.
2. Decide whether that path is on a shared mount. A path is shared when another node can write it.
3. Replace every shared-path lock before it ships.

### Branch: stall with a healthy front

If the front answers (a protected endpoint returns 401 quickly, a health route returns 200) but the supervisor and monitor stop, the cause is not a hang.

1. Decode the mode in the log message as octal. For example `17901` is `0o42755` and `16877` is `0o40755`. The difference is the setgid bit.
2. Run `stat` on the named root. Compare its mode and ctime with the first error. Look for new entries that appeared at the same second. A one-shot command from another lane can create entries and clear the bit.
3. A guard that compares live identity with the identity captured at start fails closed for ever when the root changes. Restoring the captured mode is a small, reversible repair. A restart only captures the new mode.
4. Prove recovery by the error count, not the log tail. Log lines may have no timestamps. Count the matching lines, wait one interval, and count again. Also confirm that the heartbeat file advances.

### Branch: another operator already restarted the service

The live wedge is gone, so steps 3 to 5 have no target. Prove recovery first, then reconstruct the onset and the duration from preserved evidence.

1. Prove recovery on the live path: the published record has a new generation, the health route answers 200, and one real request completes. Do not call the service restored from the status record alone.
2. Bound the onset with throughput buckets. Count timestamped requests in fixed windows (for example 5 minutes) in each preserved component log. Decay in the buckets comes before the full stop and marks the onset window.
3. Bound the duration from the onset window to the time the old job left the scheduler queue. A long duration with a supervisor that looks healthy means its liveness gate did not detect the wedge (step 9).
4. Use scheduler accounting for the remaining rule-outs: the walltime limit, `MaxRSS` against the reservation, and the job end state.
5. Treat a job, deploy or command that starts near the onset as correlation only. Name it a trigger after you show a mechanism: a lock conflict, captured IO saturation, or a cgroup overlap.

### Branch: restart choices

- A graceful blue/green reload can refuse to run when the running job predates its protocol marker. The refusal sends no signal. The tool then names a full stop and start.
- Wait until the old job has left the scheduler queue before you start the new one. A stale record for a job that is still completing can block the start.
- If the start command times out while it waits for the activation receipt, do not run it again. Inspect the scheduler job and the published record first.
- An environment variable that selects a deployment context can conflict with the explicit flag and give a generic error. Unset the variable for the command.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Node login | SSH to the gateway node | Public-key login denied for the job user | Use a read-only scheduler step inside the allocation. |
| First overlap step | `srun --overlap` with a 60 s limit and default resources | The step hung and was killed | Add `-c1 --mem=0 --time=3`, use a script file, allow 150 s, and retry once. |
| Kernel stack | Read `/proc/<pid>/task/<tid>/stack` and `syscall` | Permission denied for an unprivileged user | Use `wchan` and the open-fd list, and label the blocked file as inferred. |
| Lock table | Read `/proc/locks` on the node | No row for the lock file | Lock state on a shared mount may live on the host. An empty table does not clear a lock. |
| Status record | Trust the published status that said UP | The record is not written from the live path | Probe the live port. |
| Free memory | Treat low `free` as a leak | Almost all of it was page cache | Compare `used` with `buff/cache`, then use scheduler `MaxRSS`. |
| Onset attribution | Named a neighbour job that started in the onset window as the trigger | Correlation in time is not a mechanism | Prove a resource or lock interaction before you name a trigger. |
| Bounded lock wait | Replaced a blocking lock with a bounded `LOCK_NB` retry loop and a typed timeout | The lock call can still wait without limit inside the storage client, so the process still stops | Remove the shared-path lock. Use an exclusive create, an atomic replace, or a generation check. |
| Rule home | Left the rule claim in a decision record that a sweep retired | The claim went stale, and a repository test that guards the policy text then failed the sweep | Change the retiring record and its policy claim together. Run the check that asserts the policy text. |
| Elapsed accounting | Treated deadline-wrapped operations as healthy because each wrapper had a timeout | Wrapped operations logged elapsed several times their configured deadline during a storage stall; a timer can only fire when the loop is free | Elapsed far above the deadline shifts suspicion to the unbounded inline operation that shares the loop; move it behind the same bounded mechanism |

## Results & Parameters

### Expected Output

- A hung event loop shows one or two threads at `request_wait_answer` and all others idle. The listen `Recv-Q` is near 0.
- A mode drift shows a repeating "mode expected X observed Y" line and a heartbeat file that stops. It ends when the mode matches again.
- A post-restart reconstruction shows decaying throughput buckets before the full stop. Recovery shows a new record generation, a 200 from the health route, and one completed real request.

### Notes

- Keep the probe read-only. Do not signal, ptrace, or attach a debugger to a production process unless you have separate authority.
- Report each ruled-out cause with its evidence, and report the lock as inferred when the stack is unavailable.
