---
name: plan-proof-time-budget-measured-runtime
description: "Reconcile a stated proof-time ceiling with the measured runtime of its canonical validation command before plan approval. Use when a spec or plan sets a time bound for a repeat, stress, or batch validation command, when the measured command runtime exceeds that bound, or when a plan reviewer rejects reliance on aggregate timeout headroom."
category: testing
date: 2026-12-31
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - planning
  - plan-review
  - proof-budget
  - time-budget
  - validation-runtime
  - wall-clock
  - canonical-command
  - stress-test
  - acceptance-contract
  - owner-decision
---

# Plan Proof-Time Budget Must Match Measured Runtime

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-31 |
| **Objective** | Remove a plan-review blocker caused by a stated proof-time ceiling that is shorter than the measured runtime of its canonical validation command. |
| **Outcome** | Successful — the planner measured the canonical command, the reviewer blocked reliance on aggregate timeout headroom, the owner raised the proof-time ceiling with measured margin, and the repeated stress command completed inside the new ceiling. |

## When to Use

- A spec, plan, or acceptance contract states a per-command proof-time ceiling for a repeat, stress, or batch validation command.
- The canonical validation command repeats a suite many times, or has a measured duration that is near or above the stated ceiling.
- A plan reviewer blocks a plan because an aggregate `timeout_seconds` or overall budget is larger than a narrower stated proof-time ceiling.
- A planner must choose between extending a time ceiling, reducing a required iteration count, or changing the proof command.
- A timeout value in an acceptance contract must be derived from measured runtime rather than an assumption.
- A validation run exceeds a ceiling after a plan was already merged, or the proof-time ceiling and the canonical command disagree in the source documents.

## Verified Workflow

### Quick Reference

```text
1. Find every stated proof-time ceiling and its canonical validation command.
2. Measure the exact command on the base revision; record wall time and selected count.
3. Multiply by required repetitions. Add realistic margin for repeated load.
4. If expected runtime > the narrowest stated ceiling:
     treat it as a plan blocker.
     aggregate timeout headroom does not make the command fit the narrower ceiling.
5. Ask the owner to choose:
     extend ceiling with measured headroom  | keep proof coverage (normally preferred)
     reduce repetition count                | weaker stress coverage
     change or drop the proof              | lost acceptance evidence
6. Update the source spec, decision record, plan, and acceptance contract together.
7. Unblock the planning task, rerun, and record the actual wall time against the new ceiling.
```

```text
Example calculation:
  20 sequential iterations x about 100 s each = about 2000 s.
  Stated proof ceiling = 1800 s.
  Aggregate batch timeout = 6000 s.
  Decision: blocker. 6000 s does not satisfy the 1800 s proof ceiling.
```

### Suggested Approach

1. **Identify the hard envelope.** Read the spec and plan for each time value, not only the largest timeout. Separate a per-command proof ceiling, a repeated-stress ceiling, an overall admission timeout, and per-invocation test timeout. The plan must satisfy the narrowest applicable ceiling.
2. **Measure the exact canonical command.** Run the command with the same runner, flags, worktree state, and selection as the plan. Record wall time and the positive number of selected tests. Do not substitute a smaller smoke subset for the full command unless you label the result as a lower bound or shape probe. Repeat the measurement when the value is close to the ceiling, and measure under representative load if possible.
3. **Account for repetitions and load.** For a sequential stress command, multiply the measured runtime by the required iteration count and add margin. Repeated runs under a full batch can be slower than a single isolated baseline. Parallel repetitions can also slow down from resource contention. Record the calculation and its basis.
4. **Treat an exceeded stated ceiling as a blocker.** Do not accept a plan because the aggregate timeout or overall batch budget covers the expected runtime. An aggregate timeout covers a different envelope. The plan reviewer must reject the plan until every stated ceiling is satisfied or an authorized decision changes it.
5. **Put the choice to the owner.** Present the measured values, required coverage, and cost of each option. Prefer extending the proof-time ceiling when the canonical command is required for the stated coverage and the measured runtime is legitimate. Reducing iteration count weakens repeated-stress coverage. Do not trim the command or lower a bound silently; that changes the acceptance proof without authority.
6. **Record the decision in the source of truth.** Update the source spec proof ceiling, the decision record, the plan's expected runtime and `timeout_seconds` calculation, and the acceptance manifest mapping in one change. If the planning task is blocked, relay the ruling and unblock or replan it. Keep the canonical command unchanged when the ruling only moves the ceiling.
7. **Verify the actual run.** Record the real wall time of the repeated or stress command. Confirm that every iteration passes, that the count is positive and complete, and that the runtime is inside the revised ceiling. If the actual runtime approaches the ceiling, revise the margin before the next run instead of accepting a fragile pass.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Rely on aggregate timeout headroom | The plan argued that a larger total `timeout_seconds` covered a run longer than the narrower proof-time ceiling | The reviewer treats each stated envelope as binding; aggregate headroom does not excuse a specific ceiling violation | Compare every required runtime against the narrowest stated ceiling, then calculate the aggregate budget separately |
| Estimate the ceiling without measuring | The spec set a 30-minute stress ceiling while the 20-iteration command was later measured at about 33-35 minutes before batch load correction | The conflict appeared at plan review and blocked the only planning lane until the owner ruled | Measure the exact command before fixing a proof-time ceiling, or state the assumption and do not present the ceiling as settled |
| Trim the iteration count to fit | Considered reducing the required repeats so the command fit the old ceiling | It weakens the repeated-stress proof and changes a settled acceptance requirement without authority | Present the coverage trade-off to the owner; do not silently reduce mandated proof |
| Move only the plan value | The plan could raise its own timeout while the source spec still stated the old ceiling | The source spec remains the governing requirement, so the plan still conflicts with it | Update the source spec and decision record first, then the plan and acceptance contract |
| Set the ceiling equal to the baseline product | Used `iterations x isolated baseline runtime` as the ceiling with no margin | The full batch ran slower under repeated load and took about 40.5 minutes for 20 iterations, though a raised 45-minute ceiling still covered it | Add representative-load margin or measure the full repeated batch when the margin is small |

## Results & Parameters

### Configuration

```yaml
measured_baseline_runtime_s: 99-104
required_iterations: 20
estimated_sequential_runtime_s: 1981-2081
original_proof_ceiling_s: 1800
selected_proof_ceiling_s: 2700
actual_repeated_runtime_s: 2430
actual_result: passed
```

### Expected Output

- The plan states the measured runtime, iteration count, margin, and ceiling calculation.
- The plan reviewer accepts only when every stated ceiling is satisfied or an authorized owner decision changes the ceiling.
- The source spec, decision record, plan, and acceptance contract agree on the ceiling and timeout.
- The repeated or stress command completes with positive selected test counts inside the revised ceiling.
- The actual wall time and result are recorded in the validation evidence.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An isolated checkout | A 20-iteration stress command exceeded a 30-minute proof ceiling at plan review; the owner raised the ceiling to 45 minutes and the final repeated run completed in about 40.5 minutes with all selected tests passing | [Notes](plan-proof-time-budget-measured-runtime.notes.md) |

## References

- [Plan test must match the repository runner](plan-test-must-match-repo-runner.md)
- [Planning: the plan's code block is the contract](planning-code-block-is-the-contract.md)
- [Over-budget changed-test integration marker](over-budget-changed-test-integration-marker.md)
- [Notes](plan-proof-time-budget-measured-runtime.notes.md) for privacy-safe measurements and the decision sequence
