# Notes: serving scale-in under load

## How the defects were found

A reviewer ran the decision function with synthetic load signals. Two review
rounds rejected the change before it passed. Simulation found each defect that
the first unit tests did not: the walk below the peak, queued replicas counted as
capacity, a demand signal held by a cap, and a forgotten cache peak. A later
review of a second consumer of the engine limit found the override flag that the
first reader missed.

## Useful test cases

- High load, then low load: the pool stops at the size that carries the high load
  until a new window passes without it.
- A rejected or queued request while the pool is at its ceiling: no release.
- A cache-use spike early in the window: no release that the spike forbids.
- One ready replica and two queued replicas, with load above one replica: no
  release.
- A limit set only by an override flag.

## Drain check

One real engine and one real router on a private stack: one streaming and one
non-streaming request were in flight, and their only replica was removed from the
router. Both completed in full. The engine showed both as running until they
ended, then zero. This did not cover a full deployment, priority classes,
multi-node replicas or a second engine type.

## Moving-average revision

A later revision added a configurable moving-average load window, a 70% target
utilization ceiling, waiting requests in the window peak, and the projected KV
use of waiting requests. The idle window remains separate: a waiting request
that fits on one fewer replica does not restart it, while a planner `up` signal
or a peak that does not fit restarts a window that has load.

Unknown samples exposed two failure modes. Resetting the release window on each
unknown sample lets a noisy telemetry path prevent scale-in forever: scale-up
still reacts to waits, but the release window never reaches its full length. In
the opposite direction, a lower-bound sample does not prove low load and must
block new parks for a full utilization window and releases for the idle window.

## Production telemetry note

A saturating proxy made almost every capacity sample unknown because the request
path reloaded the runtime configuration and logged a warning per request. The
symptom looked like "autoscale never scales down": the planner received too few
known samples to finish its release window while scale-up still worked. Check
sample coverage and worker CPU before changing the scale-in thresholds.

## Production observation of the add-on-wait rule

One model with a high engine request limit, one night, measured read-only and
compared with the same hours one day before. Requests in flight per replica rose
by more than an order of magnitude, to about half to three quarters of the limit.
Per-output-token and end-to-end latency each rose several-fold. The error rate
did not rise. The load was below the 70% target of the moving-average rule, so
that target alone would not have added replicas earlier.

This was not a controlled test. In the same period there were a restart, a manual
cut of the replica count and slow replica starts from a low-priority queue.

## Review findings on drains in several stop paths

Review of separate changes, and of their combination, found these faults before
the changes merged: two drain paths that each removed a route in one pass; a
fleet-wide floor count that included replicas that were leaving; a restart drain
that could accept an idle reading in the pass that removed the route; and two
borrowed nodes that drained at the same time after two parts were combined. Each
path had passed its own tests.

## Production observation of the moving-average rule

One pool, read-only, after several days. The desired count was more than twice
the total that the planner itself asked for, and more than three times the
serving count. The serving replicas were about one third full and a few requests
waited in the engine. The log held many up steps and no down step.

A release had to pass several gates. The planner asked for one only with no
waiting request. The scaling controller then also required that no replica was
starting, that time had passed since the ready count rose and since the last
retried request and, with a cache target, that the load had fitted on fewer
replicas for a long window. Holds were not logged, so the gate that held is not
proven. The planner log could not settle it: a sampler writes those lines when
the plan changes or a timer ends, and the controller reads one plan in each pass.
A logged line does not show what a pass read, and an unlogged state can still
reach a pass. A useful first check for this fault is to count up and down steps
over several days. Why requests waited at this low fill was not measured.
