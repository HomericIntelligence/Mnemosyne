---
name: external-recipe-adoption-parity
description: "Port an externally authored inference-serving recipe into an owned deployment configuration, and keep its performance claim honest. Use when: (1) another team's engine flags and environment are copied into a managed cookbook, profile, or launcher, (2) the source measurement ran on a different engine image, a different topology, or a different GPU count than the target, (3) a recipe that starts in its own harness fails or slows down after the port, (4) a benchmark client fails against a newly ported engine while the server is healthy, or (5) a recipe's numbers are about to be recorded as the target configuration's measurements."
category: optimization
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [serving, inference, recipe-porting, engine-flags, speculative-decoding, benchmark-client, evidence-binding, cookbook, adr]
---

# External Recipe Adoption Parity

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-15 |
| **Objective** | Copy an external serving recipe's engine settings into an owned configuration without losing a flag that the engine needs, without pinning a value the engine resolves itself, and without reusing the source measurement as the target's evidence. |
| **Outcome** | Operational. A three-arm campaign located the external recipe as the fastest arm, the ported settings reproduced its ordering, and the ported configuration carries the source image as an explicit revalidation limit instead of a measured claim. |

An external recipe is a working whole: flags, environment, launcher, client,
and image. A port keeps some of those and replaces others. Each replaced item
changes the claim that the numbers support.

## When to Use

- Another team's serving recipe, launcher, or benchmark harness is the model
  for your own cookbook, profile, or generated job script.
- A source measurement used a different engine image, a different parallelism
  topology, or a different number of GPUs than the target.
- A ported recipe fails to start, or starts slower, although the flags were
  "copied".
- A benchmark client fails while the ported server answers health and model
  requests.
- A recipe's measured throughput is about to be written into the target
  configuration as if the target had produced it.

## Verified Workflow

### Quick Reference

```text
Before you copy: classify each item.
  numeric-or-limit flag      -> port, then revalidate on the target image
  engine-resolved value      -> drop it; let the engine choose, or pin only
                                with an exact-image capability record
  environment knob that also
  has a CLI form             -> move it to the CLI form the renderer supports
Then diff the WHOLE invocation, including flags nobody mentioned.
Then bind evidence to the target, not to the source.
```

### Suggested Approach

1. **Diff the whole invocation, not the named changes.** A recipe's launcher
   passes more than the flags a summary lists. Port from the complete command
   line and environment block. An omitted flag can be a functional
   requirement. One missing parallelism flag changed a working recipe into a
   startup crash whose error named a kernel divisibility rule. The recipe was
   not "mostly right"; it did not load.
2. **Classify every item into three classes.**
   - *Numeric or limit* settings change speed and capacity directly:
     memory fraction, request caps, cache-tier ratios, prefill chunk sizes,
     graph batch sizes, speculation depth. Port them and revalidate.
   - *Engine-resolved* values are chosen by the engine after it reads the
     checkpoint: attention backend, MoE backend, parser selection. Porting a
     concrete pin can override a correct automatic choice. Leave the resolved
     value implicit, or pin it only against a record produced from the exact
     image.
   - *Environment knobs* sometimes duplicate a CLI flag. A renderer that
     validates engine arguments may accept only one form. Use the form the
     renderer supports and drop the duplicate, or the two forms disagree
     silently.
3. **Re-validate a numeric setting that guards a failure mode.** A memory
   fraction or chunk size can be safe in the source only together with a
   patch, an overlay, or a cache ratio that the target does not mount. If the
   port drops any companion, start from the value that passed without the
   companion and record why.
4. **Check the client, not only the server, when a benchmark level fails.**
   The client has its own contract. Two failures recur after a port:
   - the client resolves the tokenizer from the served name, and the name is
     not a path the client container can read;
   - the client calls a cache-reset route that the new engine does not serve.
   Fix the first by serving under a name that is also a readable local path.
   For the second, skip the reset and label the row warm-cache, because the
   warmup already filled the cache. Do not report the row as a cold result.
5. **Attribute a delta only to changes you isolated.** If the arms differ by
   image, topology, speculation, cache tier, and GPU count at once, report a
   recipe comparison and name every difference. Per-GPU figures, not totals,
   are the only fair cross-topology view.
6. **Bind the evidence to the target configuration.** Write the source
   measurement into the benchmark record with its jobs, image, topology, and
   GPU count. In the ported configuration, state that the numbers come from
   the source image and that the ported image still needs a run. A header note,
   the benchmark limits, and the delivery record all carry the same limit.
7. **Keep the harness's own verdict.** If the harness marks runtime evidence
   degraded or unverifiable, carry that label. Client aggregates can be
   complete while the run is not decision-grade.
8. **Land the configuration change and its evidence together.** A settings port
   without the measurement, or a measurement without the port, leaves the next
   reader unable to check either. Keep them in one change, with the raw level
   files beside the summary.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Port the flags named in the recipe summary | Copy the evident tuning flags and leave the rest to defaults. | The summary omitted a parallelism flag that the recipe's own launcher passed. The MoE shard became too small for the kernel, and the server refused to load with a divisibility error. | Diff the complete command line. An omitted flag can be a requirement, not a default. |
| Keep both environment and CLI forms | Set the environment variable and the CLI flag for the same setting because both appeared in the source. | The two forms disagree; one silently wins. A renderer that types engine arguments rejects or ignores the duplicate. | Pick the form the target renderer supports and remove the other. |
| Port the memory fraction with its tuning flags only | Reuse the source value after dropping the companion patches the source also mounted. | The value had passed only with those patches. Without them it ran out of memory at long context. | Start from the value that passed without the companion, and record the reason. |
| Assume the client is engine-neutral | Run the same benchmark client unchanged against the ported engine. | Two separate failures: the tokenizer name was not a client-readable path, and the cache-reset route did not exist on the new engine. | Treat the client as part of the port. Fix name resolution and route availability, and label a warm-cache row. |
| Copy the source numbers into the ported profile | Mark the ported configuration with the source throughput. | The ported configuration binds a different image, so the numbers describe an artifact the deployment does not run. | State the source image as a revalidation limit; do not present its numbers as the target's. |
| Declare the port complete after a clean config diff | Stop once the settings matched the source text. | The source measurement was one replica on part of a node, so neither the per-node figure nor the totals described the ported topology. | Report the comparison with its GPU count and per-GPU rates, and record what remains unmeasured. |

## Results & Parameters

### Configuration

```yaml
port_classes:
  numeric_or_limit: [memory_fraction, request_cap, cache_tier_ratio,
                     prefill_chunk, graph_batch_sizes, speculation_depth]
  engine_resolved: [attention_backend, moe_backend, parser_pair]
  environment_vs_cli: "choose the renderer-supported form; never set both"
source_diff:
  scope: complete command line plus environment block
  omission_test: "does the engine load and serve, not only accept arguments?"
client_contract:
  tokenizer: "serve under a name the client container can read as a path"
  cache_reset: "skip when the engine serves no reset route; label the row warm"
evidence_binding:
  source_row: [job, image, topology, gpu_count, shape, concurrency]
  ported_config: "name the source image as a revalidation limit"
  harness_verdict: "carry degraded or unverifiable labels"
  delivery: "configuration and raw level files in one change"
cross_topology_view: "per-gpu rate; totals are not comparable across gpu counts"
```

### Expected Output

- A ported configuration whose flags load and serve on the target image.
- A comparison that names every difference between the arms and reports
  per-GPU rates.
- A benchmark record that binds each row to its job, image, topology, and GPU
  count.
- The ported configuration states the image it was measured on and the run it
  still needs.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal serving fleet | Ported an external team's serving recipe for a large mixture-of-experts chat model into a managed cookbook, then recorded a three-arm comparison of two engines and two recipes. | [notes.md](external-recipe-adoption-parity.notes.md) |
| Internal serving fleet | Earlier engine-adoption gate on published benchmark numbers | Related: [external-benchmark-config-match-adoption](external-benchmark-config-match-adoption.md) |

## References

- [external-benchmark-config-match-adoption](external-benchmark-config-match-adoption.md) — gate an adoption on a configuration match between a published result and the deployment.
- [serving-benchmark-evidence-profile-validity](serving-benchmark-evidence-profile-validity.md) — which evidence can support a profile, and which concurrency and units to use.
- [cross-repo-script-and-library-porting](cross-repo-script-and-library-porting.md) — porting code between repositories without downgrading the destination.
