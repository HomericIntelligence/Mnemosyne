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
