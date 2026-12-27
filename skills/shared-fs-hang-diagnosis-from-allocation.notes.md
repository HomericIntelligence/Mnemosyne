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

## What was measured when the move was applied to a request-path metadata builder

Supporting local evidence for the executor/trade-off decisions added in v1.4.0.
Generalized: a scheduler-managed gateway that builds per-request model metadata on the shared
filesystem, on a small windowed benchmark harness. No host names, paths, or identifiers.

- The function under test was a ~40-model metadata builder that reads the config tree, a cookbook
  per model, and a pin file per model (about 60-80 synchronous reads per call).
- Pre-change, the call ran synchronously on the event loop. Under sustained bursts the loop
  stayed occupied (~100% of the measurement window) and a background probe recorded no wake
  samples (it could not run while the loop was blocked).
- Post-change, the same calls ran via `asyncio.to_thread`. The loop stayed responsive
  (a 10 ms probe recorded ~1.1 ms typical overshoot, max ~6 ms) but the per-call latency rose
  steeply (roughly 6-7 ms per call to roughly 65-70 ms) and the number of calls completing in a
  2 s window fell (about 288 to about 176).
- The two honest numbers are loop overshoot and call count per window, not per-call latency.
  The fix buys loop responsiveness; it does not buy speed.
- The plain policy cache that the metadata path reads on a 2 s TTL was unsynchronized and became
  a stale-cache race once the reads ran in executor threads. Locking the read-check-insert with
  a threading lock closed both the stale read and the double-eviction race.
- A synthetic harness was used rather than a production front: the harness is not the production
  path, and the numbers are for the shape of the fix, not a production benchmark.

## Provenance

- Amendment evidence: one production diagnosis plus the delivered fix and its
  behavior tests (snapshot cache, bounded write-behind queue, deadline-bounded
  relaunch). Verification of the diagnostic is live-observed; the remediation
  pattern is verified by the fix's tests on the delivery repository side.
