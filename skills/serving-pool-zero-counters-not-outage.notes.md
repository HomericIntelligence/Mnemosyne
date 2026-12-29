# Notes: serving-pool zero counters

## Read-only status check, 2026-12-25

- No completion request was sent. The read-only fallback is verified only as
  far as the two counts agreeing. It does not prove that a model generates.
- The pool record counters read zero live and zero ready replicas for every
  pool with desired replicas.
- The holder serving counts matched the desired counts, except one pool that
  was one replica short with one start pending.
- The router's healthy count for that pool equalled its holder serving count.
- The router listed only some pools by name. Its shared default group equalled
  the sum of the holder serving counts of the pools without their own row.
