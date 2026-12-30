---
name: removal-gate-removed-state
description: "Gate removal or retirement of an optional runtime component on a test run that omits it, and name the tested state in every matrix row. Use when a removal decision relies on test results, when a matrix mixes with-component controls and component-absent candidates, or when a removable component has no stated removal gate."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [removal-gate, retirement, absent-state, control-run, test-matrix, configuration-column, overlay, mount, rollout]
---

# Removal Gate Must Test the Removed State

**Supporting detail:** [notes](./removal-gate-removed-state.notes.md)

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Gate removal or retirement of an optional runtime component on a test run that omits it, and make the tested configuration clear in the result matrix. |
| **Outcome** | A documentation-only review found a removal gate that named with-component runs, a test matrix with no tested-state column, and a missing gate for a multi-mount component. No page edit and no live run occurred in the review; the fixes are pending in the PR under review. |

A passing test that keeps a component in place proves the retained
configuration. It does not prove that removal is safe. A removal decision
needs evidence from a run that omits the component from the test
configuration. When removal also moves the base image or version, the absent
state needs evidence on the target base too. A test matrix must show the
configuration under test in a dedicated column. Keep the production baseline
separate from the test state. Readers can otherwise treat a control run as an
absent-state run.

## When to Use

- You gate removal or retirement of an optional runtime component on test
  results: an overlay, mount, wrapper, hook, library, feature flag, or
  compatibility shim.
- A test campaign has baseline or control runs with the component and
  candidate runs without it.
- A removal gate names a run identifier, model row, or scenario, and you must
  confirm that the run omits the removed component.
- A test result table shows production configuration and tested version or
  image, and you must show the exact tested state per row.
- One removable component or mount set has no removal gate or no keep
  rationale.
- A removal also changes the target image, version, or platform, so the absent
  state can fail only on the new base.

## Verified Workflow

### Quick Reference

```text
For each removable component:
  gate = pass of a run with the component removed from the TEST configuration
  control = run with the component present; explains a failure, never satisfies the gate
  if base also changes: require a component-absent pass on the new base
  if the component set is removed together: gate the set and forbid partial removal
  matrix row must show: baseline configuration | tested base | test component state | result
```

### Suggested Approach

1. **List each removable component or mount set.** For each row, name the test
   that must pass and the state that it must exercise. If a component has no
   gate, either add a component-absent gate or state the explicit keep
   rationale and the owner of the later decision.
2. **Require the component-absent run.** The gate must remove the component
   from the test configuration (mount list, overlay list, flag, or wrapper
   path), not just change the image or label. A with-component control run is
   useful to explain a failure, but a pass on that run cannot justify removal.
3. **Match the gate to the final base.** If the decision only removes the
   component on the current base, the component-absent run on that base is
   sufficient. If the change also moves to a new image or version, require a
   component-absent run on the new base. Do not let a passing old-base run
   authorize a combined move and removal.
4. **Verify the actual test configuration from the run artifacts.** Read the
   generated command, configuration, or scheduler script. Confirm that the
   removed component is absent. Do not infer the test state from the gate
   prose, the baseline table column, or a missing annotation.
5. **Make the test state explicit in the matrix.** Give the tested component
   state its own column or per-row annotation. Keep the production or baseline
   configuration in separate columns. State which runs are controls and which
   are absent-state candidates. A reader must not need to infer that an
   unlabeled row has no mount or no overlay.
6. **Gate sets that travel together.** When several related files, mounts, or
   libraries are removed as one unit, state that one run gates the whole set.
   Do not permit partial removal without a separate gate for each removed item.
7. **Keep failed or unstarted runs unresolved.** If a gate run did not run or
   produced no measured result, keep the component and its installation step.
   Do not record a pass or remove configuration from an unexecuted run.
8. **Record the decision and the rollout order.** State which base change must
   precede the component removal when an old base without the component is
   unsafe. Keep rollback paths and older-generation readers in scope.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Gate removal on a with-component control run | Named a live baseline or control run as the pass gate for removing an overlay or mount | The control configuration still contained the component, so it never exercised the removed state | Gate removal on the run that omits the component; keep controls for failure diagnosis only |
| Left test state implicit in the matrix | Matrix listed production image plus overlays and tested image digest, without a column for the tested mount state | Readers inferred that a run kept the production mount, so the gate looked invalid even when the run script had removed it | Add an explicit tested-state column and name controls; do not rely on omission to mean absent |
| Gated only the old base | Used a component-absent pass on the current image to authorize a move to a new image without the component | The new base was never tested in the removed state | Require a component-absent pass on the new base when the change also moves the base |
| Omitted one removable component | Removal section named gates for three components but gave none for a fourth with multiple mounts | The fourth component had no criterion to retire or keep its mounts | List every removable component or set and state its gate or explicit keep rationale |
| Treated an unstarted run as unresolved evidence | Kept the removal gate as pending and kept mounts in place | No removal occurred, but a later writer could misread the gate as satisfied | Keep the component and installation step until the named absent-state run returns a measured pass |

## Results & Parameters

### Configuration

```yaml
removal_gate:
  scope: [component, overlay, mount_set, wrapper, flag]
  required_run_state: component_absent
  control_runs: with_component_only_for_failure_diagnosis
  base_change_rule: require component_absent pass on target base
  set_removal_rule: one gate covers the full set; no partial removal without its own gate
  unresolved_run_rule: keep component and installation step
matrix_columns:
  baseline: production configuration
  tested_base: image, version, or platform
  tested_state: explicit component state (none, mount-name, control)
  result: measured verdict or unresolved
```

### Expected Output

- Every removable component or set has a named component-absent gate or an
  explicit keep rationale.
- Each gate names a run that removes the component from the test
  configuration.
- A combined base move and removal has a component-absent pass on the new
  base.
- Each matrix row shows baseline configuration, tested base, tested component
  state, and result without inference.
- Unstarted or unmeasured runs leave the component and installation step in
  place.
- Rollout and rollback order name which base change must land before removal.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| A private serving platform | Read-only documentation review of a runtime-overlay test matrix, 2026-12-30 | The review verified the matrix, gate, and cookbook citations and raised the removal-gate finding; no page edit or live campaign run occurred. Details generalized in [notes](./removal-gate-removed-state.notes.md). |

## References

- [Evidence-Gated Record Retirement](evidence-gated-record-retirement.md) — retire a hold record only after the named live evidence run passes.
- [Workaround Demolition Wave Strategy](workaround-demolition-wave-strategy.md) — a removal not exercised by the validation canary needs its own behavior evidence.
- [Fleet Model Smoke Validation](fleet-model-smoke-validation.md) — per-row truth and state evidence for fleet smoke reports.
