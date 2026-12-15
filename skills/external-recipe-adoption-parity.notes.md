# Notes: external-recipe-adoption-parity

Privacy-safe supporting evidence. Recorded from an inference-serving recipe
port completed 2026-12. All project, model, engine, image, account, host, and
job identifiers are withheld.

## What was ported

- An externally authored serving recipe for a very large mixture-of-experts
  chat model was the reference. It runs two engines per node, each on half the
  GPUs, with a router in front.
- The owned deployment managed the same checkpoint as one engine per
  allocation, with a separate gateway.
- The port targets were a managed cookbook's engine arguments, its environment
  block, and its memory and request-limit fields.

## Decision branches that generalize

### An omitted parallelism flag is a load failure, not a default

The recipe summary listed the tuning flags. It did not mention the
expert-parallel and data-parallel flags that its launcher also passed. The
first ported start failed while loading weights: the mixture-of-experts kernel
refused an intermediate partition that was smaller than the kernel's block
requirement. The error named the kernel and the two dimensions.

The lesson is not "turn expert parallelism on". It is that a recipe summary is
not a recipe. Port from the complete invocation, and test load and serve, not
argument acceptance.

### A memory fraction travels with its companions

The source memory fraction had passed long-context prefill only together with
two single-file code overlays that the source image mounted. The owned
configuration bound an image without those overlays and had recorded an earlier
run that passed at a lower fraction without them. The port kept the source
fraction and dropped the overlays.

The general rule: a numeric setting that guards a failure mode is safe only
with everything the source mounted. Without a measurement of the combination,
start from the value that passed without the missing companion.

### An environment variable and a CLI flag can both be set

The source set the cache placement through a CLI option and an older
environment variable that the same engine also reads. The owned renderer types
engine arguments and validates them; the environment block does not check for
a duplicate. Setting both leaves the effective value to the engine's
precedence order.

The general rule: when two forms exist, use the form the target renderer
validates, and remove the other.

### The benchmark client is part of the port

Two failures appeared after the server was healthy:

1. The client resolved the tokenizer from the served model name. The name was a
   logical model id, so the client tried to download it. The client container
   mounted only the result directory. Serving under a name that was also a
   readable tokenizer directory fixed it.
2. The client reset the prefix cache before each level. The new engine served
   no such route, so the first level failed with a 404. Skipping the reset
   fixed it, but the engine warmup had already filled the cache, so the
   lowest-concurrency row was warm. That row is not comparable with cold rows
   from the other engines, and the record says so.

### Totals are not comparable across GPU counts

One arm ran one replica on half a node; another ran a whole node. Total
throughput then mixes "more work" with "more hardware". Per-GPU rates made the
ordering visible at high concurrency, and the record lists the GPU count for
each arm.

### The source image is a revalidation limit

The fastest arm ran on an upstream nightly engine image. The owned
configuration binds a pinned, locally built image. The settings port therefore
has a known image difference that no configuration text can remove. The record
states:
- the source measurement's jobs, image, topology, and GPU count;
- that the ported configuration binds a different image;
- that a launch on the ported image is still required before any production
  claim.

The harness also marked some runs' runtime evidence as degraded or
unverifiable. The record carries those labels beside otherwise complete client
aggregates, because the harness verdict, not the author's reading, decides
whether a run is decision-grade.

## Verification shape

- The ported configuration loads and serves on the pinned image in a managed
  launch path.
- The comparison records every arm's job, image, topology, GPU count, and
  limits.
- The raw per-level result files ship beside the summary so a reader can
  recompute each aggregate.
