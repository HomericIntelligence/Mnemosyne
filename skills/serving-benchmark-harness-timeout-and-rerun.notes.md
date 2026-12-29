# Notes: Serving Benchmark Harness Timeout and Rerun

Supporting detail for [serving-benchmark-harness-timeout-and-rerun.md](serving-benchmark-harness-timeout-and-rerun.md).

Project, model, vendor, host, path, job, and issue identifiers are withheld under
the privacy rules.

## Failed first attempt

One 20,000-input / 80,000-output campaign ran one-wave clients at 1,024,
2,048, 4,096, and 5,120 concurrency (32, 512, 1,024 already had exact
results). The pinned serving benchmark client used a 6-hour total timeout.
The clients aborted every unfinished request at exactly 21,600 seconds.

| Array | Completed of requested | Failure rate | Duration | Output throughput | Mean E2E |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1,024 | 356 | 65.2% | 21,602 s | 1,318.4 tok/s | 4.17 h |
| 2,048 | 356 | 82.6% | 21,604 s | 1,318.3 tok/s | 4.25 h |
| 4,096 | 356 | 91.3% | 21,608 s | 1,318.0 tok/s | 2.84 h |
| 5,120 | 356 | 93.0% | 21,610 s | 1,317.9 tok/s | 3.65 h |

The matching vLLM arms also stopped at the same client timeout:

| Array | Completed of requested | Failure rate | Duration | Output throughput | Mean E2E |
| --- | ---: | ---: | ---: | ---: | ---: |
| 4,096 | 3,421 | 16.5% | 21,605 s | 12,667.2 tok/s | 3.28 h |
| 5,120 | 3,519 | 31.3% | 21,606 s | 13,029.5 tok/s | 3.28 h |

The server continued progressing after the timeout and continued generating;
the client failure was not evidence of server failure.

## Remediation and repeated attempt

The campaign wrapper patched the client timeout to 72 hours. The first vLLM
retry finished:

| Array | Attempt 1 | Attempt 2 |
| --- | ---: | ---: |
| 4,096 | 3,421 / 4,096 (16.5% fail) | 4,096 / 4,096 (0%) |
| 5,120 | 3,519 / 5,120 (31.3% fail) | 5,120 / 5,120 (0%) |

The first SGLang retry finished 1,024 of 1,024 as well. The old failed results
were archived under an `attempt1-failed/` directory instead of being overwritten.

## Limits

The timeout correction does not guarantee that a low-concurrency, longer-wave
configuration finishes cleanly. It moves the failure destination from the
client timeout to actual server limits, scheduler limits, or finite time limits.
The lesson is not that a fixed client timeout is safe; it is that an estimated
end-to-end latency and an explicit timeout are mandatory.
