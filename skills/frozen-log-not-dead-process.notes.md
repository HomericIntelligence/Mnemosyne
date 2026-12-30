# Frozen Log Is Not a Dead Process — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A long-running GPU inference replica ran under a batch scheduler. A supervisor
launched it as a scheduler step and captured the step output into a per-replica
log file through a relay chain. On the second day of operation the log froze:
the last line was a normal, complete scheduler line, the file size was about
4.8 MB (not a power of two), and no error appeared anywhere.

The service itself never stopped. Over the next 5+ days:

- its health endpoint answered 200 continuously;
- application counters (prompt and generation token totals, running-request
  gauge) kept rising between samples taken seconds apart;
- the engine processes kept the same stdout and stderr pipe inodes that were
  created at launch (the write side never changed);
- the capturing supervisor stayed healthy (lease renewals continued, session
  generations advanced, no errors logged);
- the fleet state kept reporting the replica as serving, with zero unhealthy
  passes.

The only observable symptom of the fault was the frozen log mtime. The log
capture chain broke on day two and no component reported it.

## The relay chain

```text
process (engine)
  -> stdout/stderr pipes (created at step launch; write side held by the process)
  -> scheduler step daemon for the step
  -> scheduler client of the step (launched by the step wrapper)
  -> wrapper stdout
  -> outer scheduler client (supervisor child, spawned by the capture code)
  -> drain thread (reads the pipe, appends to the log file)
  -> step log file
```

Any hop can stop forwarding while staying alive. The exact broken hop was not
proven in the field; three hypotheses fit all observations:

1. **Drain thread death.** The drain task ended on an exception outside its
   caught error types; its cleanup closed the stream. Nothing read the chain
   afterwards.
2. **Intermediate client stall.** A scheduler client lost its connection to the
   step daemon and stopped forwarding while the process stayed alive.
3. **Step-daemon relay buffer full.** Least likely: this would block the process
   on the full pipe. The process demonstrably kept processing work.

## Why the process survives its own dead log path

- Runtimes commonly ignore SIGPIPE. Writes to a pipe with no reader fail with
  an error instead of killing the process.
- Logging frameworks catch handler write errors by design and continue. The
  error-reporting path writes to stderr, which is usually just as broken, so
  even the report is lost.
- The result: a live process, no logs, no errors, no crash. Liveness must come
  from the service, not from its log path.

## Inspection commands (generic)

```shell
# 1. Stat the frozen log: mtime, exact size, last line.
stat -c "%y %s %n" <log-file>
tail -1 <log-file>

# 2. Check the process still holds the launch-time pipes.
ls -la /proc/<pid>/fd/1 /proc/<pid>/fd/2   # compare pipe inodes with launch time

# 3. Sample application counters twice, seconds apart.
curl -s <service>/metrics | grep <counter>   # e.g. token or request totals

# 4. Compare sibling captured logs on the same host: still growing?
#    Growing siblings mean the fault is per-step, not host-wide.

# 5. Thread check for a supervisor-owned drain task (if the runtime exposes it):
ls /proc/<supervisor-pid>/task | wc -l
```

## Detection design pointers (for the capture owner)

- Add the inverse check: a running step whose capture went quiet (no write for
  well beyond the quiet threshold while the process is alive) must be reported
  in the control log and the status report, not left silent.
- Observe drain-task exit explicitly (done-callback or supervisor task) so a
  dead reader is logged and optionally retried.
- A per-step canary (the supervisor controls the step environment) gives an
  end-to-end capture health signal when passive checks are too weak.

## Companion observation (same supervisor, separate gap)

The same supervisor stopped recording one replica's GPU sample rows in its
database table while sibling replicas on the same node kept recording. The
file-based sample path kept feeding the dashboard rollup, so diagnostics were
not lost — but the missing row was a second silent per-step bookkeeping gap on
the same registration. Missing rows about one step are a claim about the
tracking daemon's bookkeeping, not about the resource; verify with the resource
itself before concluding (see `missing-record-not-absent-resource`).

## Verification record

- Field verification: Dec 2026 production investigation. Log freeze observed
  2026-12-25 05:27:57 UTC; liveness re-verified 2026-12-30 16:17 UTC (health
  200; counters rising; pipe inodes unchanged since 2026-12-24 launch).
- The capped-log branch (power-of-two size, cut final line) is documented in
  `readiness-probe-over-log-watcher`; this entry does not repeat it.
- Related entries: `missing-record-not-absent-resource` (missing ledger rows),
  `controller-allocation-is-not-serving-capacity` (do not read allocation or
  counts as proof of service).