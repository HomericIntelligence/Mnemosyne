# Notes: bluegreen-reload-candidate-worker-replay

## Restart wait raced a successful activation

A production hot cutover used an in-place gateway restart with a 180-second
wait. The command returned the timeout warning with exit status 0. About four
seconds later, the allocation log showed the new generation activated and the
discovery record changed its `started_at` and generation. The old generation
then drained and stopped.

The measured end-to-end activation was about 198 seconds from command start.
The readiness budget was 180 seconds. Candidate startup, replay of active
worker keys, and the switch ran partly outside that readiness budget. An outer
wait equal to the readiness budget was therefore too short.

A resumed release step sent another restart signal. The restart verb always
sends a signal, even when the discovery record names the current release. The
second attempt performed another full swap and timed out again with the same
duration.

After the live discovery record and gateway state were reconciled, one restart
with a 240-second wait completed. The discovery record changed, the outer
serving check passed, and the cutover step completed. The operator-side wait
wrapper was removed after the run. The deployed release tree and manifest were
not changed, and no completion marker was written by hand.

## Decision checks

- Compare the timeout deadline with the activation time in the allocation log.
- Check the discovery record `started_at` and generation before any retry.
- Check whether the restart verb or the outer resume is a no-op when the
  release is current. Do not assume that a resume keeps the same swap.
- Measure end-to-end activation. Add a margin above startup, worker replay,
  the readiness budget, and the switch.
