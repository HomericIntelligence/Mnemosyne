# Notes: serving-memory-fraction-version-regression

Supporting evidence for the main entry. This file contains no organization,
model, account, host, job, repository, or personal identifiers.

## Source context

A fixed-shape 70K-input / 1K-output / concurrency-32 benchmark compared an older
and a newer serving engine build on the same 4-GPU H200 engine and the same
checkpoint, prompt cache policy, concurrency, and client. The newer build failed
at the older memory fraction with runtime CUDA OOM. A nearby band of memory
fractions then completed exact-shape cells with zero client errors.

The measured lesson was not "use the highest fraction." The best measured point
sat inside the band, with a larger effective KV token pool and higher total
throughput. Other points completed too, but were slower. A still higher point
failed again. The fraction therefore belongs in the benchmark report beside the
throughput and the exact OOM details, not as an explanation to skip.

A larger prefill chunk also failed with a multi-GiB scheduler allocation error
at otherwise stable settings. This is a second reason to bind chunk size to the
fraction and to record the allocation and free memory in the result record.

Parallel variants on other nodes reinforced the need for a same-node control.
A later sweep encountered a shared client/toolchain checkout that disappeared
during part of the run. Those cells produced no valid benchmark result and were
excluded as infrastructure failures, not treated as slower engine variants.

## Decision branches that generalize

- A newer build at the old memory fraction is an arm, not a regression verdict.
  Sweep the fraction and read effective KV capacity before assigning cause to
  the build.
- A slightly different fraction can both avoid OOM and improve throughput. A
  higher point can still OOM on a longer soak, so record the runtime allocation
  and free headroom instead of declaring the point stable.
- More free memory is not always faster. Capacity lost to a smaller KV pool can
  cost more than the free memory saves.
- Chunk size is part of the same memory decision. A chunk that is safe at one
  fraction can fail at another fraction or on another engine.
- Parallel sweeps need a control on every node. Node speed and run order can
  change throughput independently of the arm.
- Startup validation failures, CUDA OOM, engine runtime crashes, and missing
  shared client or toolchain failures are different outcomes. They are not
  ranking data.

## Boundaries and near entries

- `external-recipe-adoption-parity` covers porting and revalidating numeric and
  engine-resolved settings. This entry adds the version-regression check for the
  memory fraction and chunk-size variables.
- `serving-benchmark-evidence-profile-validity` covers measured-shape checks
  and A/B attribution. This entry requires a same-node control before using
  those A/B deltas to blame a version.
- `inference360-dynamic-serving-capacity` covers request-capacity derivation.
  This entry treats effective KV capacity as an explanatory variable to record,
  not as a static request cap.
- `cache-tier-verdict-depends-on-reuse-shape` covers reuse-shape effects. This
  entry requires cached-token share and cache state in every comparison.
- `gpu-oom-long-context-prefill-transient-peaks` covers transient allocator
  failures. This entry separates those failures from valid throughput results
  and from version regressions.

## Verification limits

- The evidence is from one fixed long-context shape and one engine family on
  H200. It is not a claim that any particular fraction is best for another
  engine, checkpoint, concurrency, or cache policy.
- One cached prompt came from warmup. It is not evidence of a general cache
  benefit, and the cached-token share belongs beside every measured result.
- No cross-node mean should replace a same-node control. Missing shared
  toolchain cells were excluded and are not evidence about engine speed.
