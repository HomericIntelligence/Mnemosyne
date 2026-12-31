# Notes: Plan Proof-Time Budget Must Match Measured Runtime

Privacy-safe evidence and decision sequence for the main skill.

## Measured case

- A technical specification set a proof-time ceiling of 30 minutes for repeated and parallel stress commands.
- The canonical repeated command ran a focused test suite 20 times sequentially.
- Isolated baseline runs of the focused suite took about 99-104 seconds each (positive selected count about 300 tests).
- `20 x 99-104 s` gave an expected 1981-2081 seconds, above the 1800-second ceiling.
- The first plan treated the conflict as non-blocking because the aggregate acceptance timeout had headroom.
- A plan reviewer blocked the plan: a larger aggregate timeout does not excuse a command whose expected runtime exceeds a narrower stated ceiling.
- The planner recorded the source-spec conflict and blocked on an owner ruling instead of editing the canonical command or trimming iterations.
- The planning lane was held for about 16 minutes until the owner ruled to raise the proof-time ceiling to 45 minutes (2700 seconds), preserving the 20-iteration command and the parallel command.
- The source specification and decision record were updated, the planning task was unblocked and rebased, and the owner ruling was relayed as task input.
- The final acceptance run recorded:
  - focused suite: 301 passed;
  - targeted supervisor tests: 5 passed;
  - in-process prune test: 1 passed;
  - 4 concurrent focused-suite runs: 301 passed each;
  - 20 sequential focused-suite runs: 301 passed each, completed in about 2430 seconds (40.5 minutes), inside the revised 2700-second ceiling;
  - all 10 canonical validation commands exited 0.

## Why the margin mattered

The simple sum of isolated baseline runtimes was 1981-2081 seconds. The actual repeated batch took about 2430 seconds, roughly 17-22% longer than the isolated product. The extra cost came from repeated runs performed under batch load. The 45-minute ceiling still covered the run, with about 4.5 minutes of headroom.

Use either a representative-load measurement or an explicit margin when the remainder is small. Do not set the ceiling at the isolated product if the harness runs many repetitions back to back.

## Decision options presented to the owner

1. **Extend the proof-time ceiling with measured headroom** (chosen). Keeps the required 20-iteration sequential command and the 4-process parallel command unchanged.
   - Pro: full stress coverage and clean evidence.
   - Con: the stress validation step takes tens of minutes.
2. **Reduce the repeated iteration count.** Fits the old 30-minute ceiling with about 12-15 iterations.
   - Pro: shorter validation.
   - Con: weaker repeated-stress evidence; the issue did not mandate 20 runs, but the plan did.
3. **Defer or drop the repeated stress proof.** Keeps the old ceiling.
   - Pro: fastest handoff.
   - Con: removes a Must-level proof from the change.

## Carrier updates

Record the ruling in the source specification and decision record before relaying it. Update the plan's expected runtime and `timeout_seconds` calculation and the acceptance manifest mapping in the same revision. Keep the canonical command unchanged when only the ceiling changes. Verify the final run records the actual wall time, positive counts, and exit status.

## Related corpus entries checked

- `plan-test-must-match-repo-runner` covers runner and selection wiring, not proof-time ceilings.
- `planning-code-block-is-the-contract` covers plan snippet/prose consistency, not measured runtime versus a time bound.
- `over-budget-changed-test-integration-marker` covers per-test CI duration thresholds and integration markers, not a stated proof-time ceiling for repeated validation commands.
- No open corpus pull request at discovery time added a proof-time-ceiling decision rule.
