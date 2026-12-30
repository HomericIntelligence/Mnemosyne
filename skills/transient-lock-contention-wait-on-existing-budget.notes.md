# Notes: Transient Lock Contention Holder Identity

Supporting evidence for
[transient-lock-contention-wait-on-existing-budget.md](transient-lock-contention-wait-on-existing-budget.md).
The main skill holds the decision rule. These notes hold privacy-safe evidence from a review of a
holder-identity repair.

## Observed condition

A non-blocking exclusive lock wait sampled the kernel lock table only after the waiter acquired the
lock. On a temporary memory-backed filesystem that exposed the lock record, the contender had
already released the lock. The lock table then named the waiter, so the wait log attributed the
delay to the process that waited. On a shared filesystem that did not expose the lock record, the
same lookup returned `unknown`.

## Repair checks

- Sample the holder during a failed acquisition, while another process still owns the lock.
- Retain the latest non-unknown identity across wait iterations. Do not replace a known contender
  with a later `unknown` sample.
- Remove every holder sample that runs after successful acquisition.
- Use a real child process as the contender. Assert that the wait log names that contender and
  never the waiter.
- Repeat the check on a filesystem without lock ownership records. Assert that the log reports
  `unknown`.
- Run the regression against the old implementation on a filesystem that exposes lock ownership.
  The old implementation failed by naming the waiter. On a filesystem without lock records, the old
  implementation returned `unknown` and the regression could not show the defect.

The reviewed repair passed both real-process checks: the exposing filesystem named the child
contender, and the shared filesystem reported `unknown`. The wait-budget and post-wait operation
window checks also remained green.

## Limits

Kernel lock tables and process metadata can be unavailable because of filesystem type, platform
limits, or access restrictions. The identity is a best-effort observation from a failed acquisition
attempt. The contender can release the lock or change between attempts, so the log identifies a
process observed during contention, not a proven holder at the later log time. Do not treat
`unknown` as evidence that no contention occurred.
