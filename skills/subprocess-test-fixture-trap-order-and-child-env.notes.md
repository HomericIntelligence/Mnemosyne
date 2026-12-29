# Notes: subprocess-test-fixture-trap-order-and-child-env

Privacy-safe supporting evidence. Repository names, issue numbers, comment identifiers, commit
identifiers, and local paths are withheld.

## Case: two parameterized direct-service cleanup cases at a short deadline

- Context: a behavior test ran a rendered wrapper function in a shell harness. The wrapper started
  a fake direct service from a temporary directory on `PATH`. The fake service wrote its PID to a
  path from the environment, installed `trap '' TERM`, and looped.
- Failure: both parameterized cases failed at the three-second subprocess deadline. The trace
  showed the parent shell exited with status 2 because the PID file never became non-empty. The
  fake service stayed alive and held the captured output pipes open until the deadline.
- Causes verified in the repair diff:
  1. The harness script assigned the PID-file path as a plain shell variable. The spawned service
     did not inherit it, so the redirection target was empty.
  2. The fake service wrote the PID readiness marker before it installed `trap '' TERM`. A TERM
     signal delivered between readiness observation and trap installation uses the default
     disposition.
- Repair: the diff moved `trap '' TERM` before the marker write, removed the plain shell
  assignment, and added the path to the subprocess `env` mapping. The test function, the
  three-second timeout, the strict wait, the child-absence probe, and the kill-and-reap assertions
  did not change. Two files changed: the test module and a temporary skip manifest that removed
  the two exact node IDs.
- Evidence after the repair: both parameterized cases passed in hosted nightly JUnit records at an
  ancestor of the review base and at a later default-branch commit. The reduced fixture timeout
  stayed at three seconds.

## Related failure mode

The same trap-before-readiness pattern applies to any fake service that a test expects to ignore a
signal until an escalation step. When the service writes its readiness marker first, a fast
stop sequence can hit the default disposition and bypass the asserted escalation path.
