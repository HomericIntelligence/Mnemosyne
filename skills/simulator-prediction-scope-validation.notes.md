# Notes: Simulator Prediction Scope Validation

Supporting evidence for
[simulator-prediction-scope-validation.md](simulator-prediction-scope-validation.md).

Project, model, vendor, host, path, job, and issue identifiers are withheld under
the privacy rules.

## Collected profile domain

One materialized four-GPU forward-pass profile held 145 rows: 108 prefill rows
and 37 decode rows.

| Axis | Collected minimum | Collected maximum | Unique values |
| --- | ---: | ---: | ---: |
| Prefill input tokens | 1 | 1,536 | 23 |
| Decode batch size | 1 | 3 | 3 |
| Decode KV read tokens | 2 | 4,096 | 28 |
| Prefill KV read tokens | 0 | 3,072 | 6 |

Both measured shapes used in the comparison were outside this domain: one used
70,000 input tokens, and one used 20,000 input tokens with 80,000 output tokens.
The profile loader rejected the requests with a message that the profile never
extrapolates. Profile accuracy from the profile metadata, 1.5 percent full-profile
MAPE on 38 held-out small geometries, was therefore not used for either shape.

## Hardware precision gap

The previous-generation data-center platform definition contained no
`fp4_tc_flops` entry. Two engine backends failed their static evidence step with
`MissingSystemFlopsError` for quant mode `nvfp4`, even after every explicit
precision mode was set to a supported value. The third backend succeeded with a
weight-only expert format mapped to its measured execution lane. No platform
definition was edited to add a placeholder throughput value.

## Analytic predictions versus measurements

Both predictions used a pure tensor-parallel four-GPU mapping with analytic and
hybrid estimation because the target shapes were outside the collected profile
domain. The measured runs used four GPUs with data-parallel attention and expert
execution, speculative decoding, a hierarchical cache, sliding-window replay,
and scheduler interval settings.

| Shape | Concurrency | Predicted total tok/s | Measured total tok/s | Delta | Predicted mean TTFT | Measured mean TTFT | Predicted mean TPOT | Measured mean TPOT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 70,000 input / 1,000 output | 32 | 26,237 | 71,026 | -63.1 percent | 39,715 ms | 6,576 ms | 46.9 ms | 25.5 ms |
| 20,000 input / 80,000 output | 32 | 3,984 | 3,702 | +7.6 percent | 10,936 ms | 13,214 ms | 9.90 ms | 8.79 ms |

The long-output shape agreed on total throughput despite the topology and feature
mapping. The prefill-heavy shape differed by about 2.7 times, which matched the
set of unmapped runtime features. One close shape did not validate the other.

## Adapter stack control rejection

A framework adapter stack rejected explicit engine model controls for weight,
expert, KV cache, attention, and communication precision and directed the user
to the engine-only stack. Removing those five overrides allowed the adapter stack
to run with inferred precision modes. Its router policy run produced the same
engine prediction values as the engine-only run: 3,984.35 total tok/s, 10,936 ms
mean TTFT, and 9.90 ms mean TPOT for the long-output shape. The adapter stack was
therefore used for router policy only, and the engine-only stack carried the
precision configuration.

## Host resource guard

On a shared login session, the host showed about 125 GiB total memory, but the
process cgroup limited memory to about 6 GiB with about 1.2 GiB available. The
default resource policy produced a 0.36 GiB execution budget. The long-context
prediction had a 0.58 GiB host estimate under the eager request model and was
rejected before execution. The resource plan file exposed the host total,
available bytes, cgroup-limited budget, and estimate. Running with a suitable
explicit resource policy on the same workload succeeded; the failure was a host
budget limit and not model infeasibility.
