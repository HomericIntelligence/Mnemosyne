---
name: serving-default-recipe-switch
description: "Switch the default serving variant for a cluster while keeping the declared base recipe selectable. Use when: (1) a measured alternate engine or recipe must become the default through a cluster pin, (2) the previous base recipe must stay available for explicit selection or rollback, (3) variant cluster overrides can replace base cluster settings such as a protected replica floor, (4) base-specific tests or tools assume the declared base is the default, or (5) validation records, generated facts, or reports must cover the new default view."
category: architecture
date: 2026-12-23
version: "1.0.0"
user-invocable: false
tags: [serving, default-selection, engine-variant, cluster-pin, explicit-selection, base-recipe, rollback, validation-record, slot-cost, recipe-override]
---

# Serving Default Recipe Switch

**Supporting evidence:** [notes](./serving-default-recipe-switch.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Make a measured alternate serving variant the default for selected clusters without losing the declared base recipe or letting derived tests, documents, and validation evidence follow the wrong view. |
| **Outcome** | Operational. A default switch moved to the measured variant on two clusters for two models while the base recipe stayed explicitly selectable; base-specific consumers, derived facts, and validation records matched the final views. |

A default switch is a selection change, not a recipe replacement. Keep the base
recipe declared, put the default in the selection layer, and make each consumer
select its view explicitly. A variant cluster block replaces base cluster
values; it does not inherit them. Base-specific tests and tools can fail or
change target when they inherit the new default. Validation records and
generated documents are valid only when they bind to the final selection view
and final image digests.

## When to Use

- A measured alternate engine or recipe must become the default for one or more clusters.
- The previous base recipe must remain declared and selectable for explicit use or rollback.
- A cluster pin selects a variant whose cluster block overrides base cluster values such as a protected replica floor or resource shape.
- Base-specific tests, renderers, or operator tools assume the declared base is the default.
- Derived profile facts, replica ceilings, dynamic-load tables, validation specs, records, or reports must describe the new default.
- Final image bindings or merged main changes arrive after an earlier validation run or document regeneration.

Do not use this entry for benchmark selection or floor arithmetic alone. Use
[serving-replica-floor-enablement](serving-replica-floor-enablement.md) for
floor and slot-cost rules, and use
[pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md)
for conflicts in source-derived expected values.

## Verified Workflow

### Quick Reference

| Question | Rule |
| -------- | ---- |
| Where does the default live? | In the selection pin only. Keep the base recipe declared with its flags intact. |
| What does a variant cluster block do? | It replaces the base cluster block. Copy each protected base cluster value that the variant must keep. |
| What does a base-specific consumer use? | The explicit base view. Do not update its expected value to the new default. |
| What derived data moves? | Slot cost, packed replica count, ceilings, production facts, and dynamic-load tables. Recompute and regenerate all of them. |
| How is the switch validated? | Render the baseline spec with an explicit baseline engine and the candidate spec with the new default. Run the gate after final image bindings. |
| What if main changes after the jobs run? | Recompute conflicting expected digests from merged inputs, regenerate derived documents, and rerun focused checks. |

### Suggested Approach

1. **Separate selection from the declared recipes.** Set the cluster selection
   pin to the measured variant. Leave the base recipe declared with its measured
   flags and its explicit selection path. Keep the measured variant arguments,
   image, and environment unchanged. Add behavior tests that prove the default
   resolves the variant and an explicit selection resolves the base recipe with
   its flags. If the selected image lacks a fix for a feature, keep that feature
   disabled and keep its tracking record open.

2. **Reconcile variant cluster overrides and resource shape.** A variant cluster
   block replaces the base cluster block; it does not inherit missing cluster
   values. Copy each protected base value into the variant cluster override,
   including a nonzero replica floor, and verify the resolved floor for the base
   view, the variant view, and the deployment policy. Recompute the resource
   shape: per-replica slot cost, packed replica count, checked-in context
   declarations, test pins, and derived replica ceilings. Apply the floor and
   slot-cost checks in
   [serving-replica-floor-enablement](serving-replica-floor-enablement.md).

3. **Keep base-specific consumers on the base view.** Search tests, renderers,
   and standalone tools for base-specific assumptions: base node shape, base
   port contract, base-only replay, or base-only budget calculation. Make each
   one resolve the declared base engine explicitly when the cluster pin selects
   another engine. Do not solve a failure of this kind by changing the expected
   value to the new default. Keep separate tests for the default view and the
   explicit base view.

4. **Render the validation gate for the intended views.** Render the baseline
   spec with the baseline engine selected explicitly. Render the candidate spec
   through the new cluster default. Wait until final image bindings are in the
   cookbooks before the job run. Bind each record to the cookbook hash, spec
   hash, image digest, and prompt hashes. If image bindings or recipe content
   change after a run, rerun the gate and replace both the records and the job
   identifiers in the report. Do not present an older record as evidence for
   the new view.

5. **Regenerate derived documents and expected values at the final tree.**
   After the configuration change and after each main merge, regenerate the
   generated profile facts and model-load tables, then run their checks. If a
   shared test expects a digest computed from configuration content and both
   sides changed the expected value, keep neither side. Resolve the source
   content, compute the expected value through the repository derivation, and
   update the test. See
   [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md).

6. **Keep distinct hashes and report final evidence.** Store the prompts-file
   hash and the prompt-set hash in separate fields. Use the exact field names in
   the report. Report final validation job identifiers, hash prefixes, the
   performance comparison, and any disabled feature or image limitation. Remove
   superseded job identifiers and old record claims from the decision text.

7. **Verify focused behavior and merge on green checks.** Run the render tests
   for default and explicit base selection, base-specific consumers, floor and
   slot-cost checks, export or dynamic-load document checks, environment-surface
   checks, and the formatter and linter. Push the final tree, wait for required
   CI checks, and confirm the merge landed before worktree cleanup.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Let base-specific tests inherit the new default | Updated the locally rendered cookbook without checking tests that intentionally size the base node shape | The port-contract test failed because the default selected another engine with another port contract | Base-specific consumers must resolve the declared base engine explicitly; do not move their expected values to the new default |
| Changed only the base recipe floor | Left the variant cluster override at its earlier zero floor | The variant cluster block replaces the base cluster block, so the new default would lose the protected base floor | Copy protected base cluster values into the variant cluster override and assert the resolved floor for every view |
| Rendered baseline and candidate specs from the new default | Generated both validation specs after the pin changed without an explicit baseline engine | The baseline view could resolve the candidate engine, so the comparison lost its intended baseline | Render the baseline spec with an explicit baseline engine flag under the new default |
| Validated before final image bindings | Ran the gate on earlier images, then merged rebuilt image bindings | The records did not cover the final recipe images; the report cited stale jobs and hashes | Run the gate against final bindings, or rerun it and replace records and report identifiers |
| Trusted a clean merge of derived documents | Merged main after CI started and kept auto-merged generated tables and expected digests | The dynamic-load check was stale, and a shared expected digest conflicted because both branches changed its inputs | Regenerate derived documents at the merged tree and recompute source-derived expected values from merged inputs |
| Used one prompt hash for both report fields | Labelled the prompts-file hash as the prompt-set hash | Review found the record carried a different prompt-set hash | Keep prompts-file and prompt-set hashes separate and use the exact field names in the report |

## Results & Parameters

### Configuration

```yaml
default_recipe_switch:
  cluster_pin: <measured-variant>
  base_recipe: declared-with-flags-intact
  selection_test:
    default: resolves-variant
    explicit_selection: resolves-base
  variant_cluster_override:
    protected_floor: <copied-base-floor-when-required>
    slot_cost: <recomputed-resource-shape>
    image_sha256: <final-bound-image>
  base_specific_consumers: resolve-explicit-base-view
  derived_documents: regenerate-after-change-and-merge

validation_gate:
  baseline_spec: explicit-baseline-engine
  candidate_spec: cluster-default
  record_bindings: [cookbook_sha256, spec_sha256, image_sha256, prompts_sha256, prompt_set_sha256]
  rerun_after: final-image-bindings
  report_uses: final-job-identifiers-and-record-hashes
```

### Expected Output

- The cluster default resolves the measured variant, and explicit selection still resolves the base recipe with its flags.
- Every protected base cluster value required by the new default is present in the variant override.
- Slot cost, packed replica count, ceilings, checked-in contexts, and generated facts match the resolved recipe.
- Base-specific tests and tools select the base view explicitly and pass.
- The validation records bind to the final cookbook, spec, and image hashes, with baseline and candidate rendered for the intended views.
- Generated-document checks, focused behavior checks, required CI, and merge complete.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal model-serving control plane | Default switch for two models across two clusters with the base engine recipe kept selectable; focused checks, validation gate, and full CI passed | See [notes](./serving-default-recipe-switch.notes.md) |

## References

- [serving-replica-floor-enablement](serving-replica-floor-enablement.md) — floor layers, variant overrides, and slot cost across checked-in contexts.
- [serving-lane-zero-floor-demotion](serving-lane-zero-floor-demotion.md) — retaining a superseded serving profile as a selectable rollback path.
- [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md) — recomputing source-derived test pins and handling main movement.
- [engine-argument-compat-before-launch](engine-argument-compat-before-launch.md) — revalidating a recipe when its image, source, or runtime changes.
