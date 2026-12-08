# Notes: live-evaluator-smoke-evidence

Privacy-safe supporting evidence for the main entry. Project, model, dataset, endpoint,
path, and source identifiers are generalized away. No credential or model-quality metric
is retained here.

## Source evidence

- The run used an isolated checkout and a newly created runtime for the candidate evaluator
  revision. Focused tests had already passed before the live smoke.
- A read-only gateway catalog query supplied the available models. The selected low-cost
  instruct model accepted the intended chat-generation route during preflight.
- A catalog row that is first in the list is not proof of liveness: the served rows arrive
  sorted by name, not by liveness, and rows the serving system reports not live can sort
  first. Filtering to the rows the gateway reports live — before selecting — is required,
  and a check that finds nothing reported live must stop instead of firing at a not-live
  target.
- Three public dataset configurations supplied two-row slices with multiple-choice,
  arithmetic, and symbolic-reasoning inputs. Each derived configuration retained its real
  parser and grader, used a unique smoke identity, and declared the actual slice length.
- Request concurrency, grading parallelism, and total attempts were bounded. The evaluator
  was configured to fail on truncation.
- Every requested row produced a generation and a grade. All generations were nonempty and
  ended with the intended normal stop. One row succeeded on its second and final attempt;
  the other rows succeeded on their first attempts. No failure sidecar or unexpected error
  was present.
- Score artifacts were parsed as pipeline outputs. Their values were deliberately excluded
  from the quality claim and from these notes.
- Generated configuration retained environment-variable names rather than endpoint or
  credential values. The endpoint identity used a one-way digest. Direct scans of generated
  artifacts and logs found neither sensitive literal.

## Verification boundary

The evidence covers one real route through input conversion, generation, parsing, grading,
and score persistence. It also covers one naturally occurring bounded retry. It does not
cover other models, a full benchmark, model quality, throughput, or a forced truncation or
authentication failure. Enabling a failure policy is not the same as exercising its failure
branch.

The sensitive-value scan checked the exact credential and endpoint values used by the run.
It supports the absence of those literals in the retained surface; it is not a proof that
every possible secret form or derived identifier is absent.

## Decision delta from adjacent guidance

Existing guidance separately covers real producer-to-consumer contract tests, per-case live
CLI sweep verdicts, synthetic training smoke gates, request-boundary invariants, and durable
artifact redaction. This entry combines the different decisions needed for a live evaluator
smoke: real dataset slices, explicit external-call budgets, generation-to-grade artifact
reconciliation, terminal-finish checks, observed-versus-configured retry coverage, a
strict prohibition on quality claims from tiny scores, and the live-presence filter:
selection must derive from the served rows' own liveness report, never from list order.
