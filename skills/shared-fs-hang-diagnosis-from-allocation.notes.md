# Notes: shared-fs-hang-diagnosis-from-allocation

Supporting evidence for the elapsed-over-deadline diagnostic added in v1.3.0.
Generalized: one production incident on a scheduler-managed gateway that serves
from a network filesystem; no host, path, or record identifiers.

## What was observed (one incident, December 2026)

- Several deadline-wrapped storage operations in one serving component logged
  elapsed seconds of roughly 11-12 s in the same window, against configured
  deadlines of 2-5 s per operation. The same window showed the aggregate
  telemetry record stop advancing and the health route stop answering.
- The component that owned the serving event loop had no deadline mechanism at
  all: it ran a periodic snapshot write (tmp file, fsync, atomic replace, and
  directory fsyncs) plus per-request record reads directly on the loop. A
  sibling component integrated a bounded off-loop deadline pool and stayed
  responsive until its own loop was blocked by the unprotected component's
  runtime files.
- The incident ended when storage answered again; a relaunch of the front child
  had been failing for the whole stall because its validation path re-read
  registry and release records from the same stalled storage with no deadline.

## Why elapsed-over-deadline is the load-bearing signal

- A deadline wrapper can deliver its timeout only when the thread that runs it
  is free to fire timers. Elapsed far above the configured deadline is therefore
  not evidence of a wrapper defect; it is evidence that the thread was blocked
  by work that shares the loop and has no bound.
- One elapsed measurement that starts before the wrapper call includes
  loop-blocked stretches. Compare elapsed against the configured deadline, not
  against the local call duration, and treat a several-fold excess across many
  wrapped operations at once as a loop-blockage finding.

## Remediation that this evidence supports

- Move the unprotected component's periodic writes and per-request reads behind
  the same bounded off-loop deadline mechanism its peers use.
- Serve record reads from a last-known-good in-memory snapshot with a
  deadline-bounded refresher; answer health routes from that snapshot so a
  storage stall degrades to a stale marker instead of a dead loop.
- Bound supervisor relaunch work (context validation, release validation, child
  start) behind the same deadline mechanism, and reuse the last validated
  evidence when re-validation cannot complete, so recovery stays responsive
  during a stall.
- Test the fix against a dead-server path: block reads and writes past the
  deadline with events, not sleeps, and assert the health route still answers
  from cache while the storage operations time out.

## Provenance

- Amendment evidence: one production diagnosis plus the delivered fix and its
  behavior tests (snapshot cache, bounded write-behind queue, deadline-bounded
  relaunch). Verification of the diagnostic is live-observed; the remediation
  pattern is verified by the fix's tests on the delivery repository side.
