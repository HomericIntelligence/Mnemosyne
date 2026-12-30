---
name: serving-default-recipe-switch
description: "Switch the default serving variant for a cluster while keeping the declared base recipe selectable and compatible with older live readers during a rolling upgrade, and recover a default-engine mismatch after a prepare-time configuration sync. Use when: (1) a measured alternate engine or recipe must become the default through a cluster pin, (2) the previous base recipe must stay available for explicit selection or rollback, (3) variant cluster overrides can replace base cluster settings such as a protected replica floor, (4) base-specific tests or tools assume the declared base is the default, (5) validation records, generated facts, or reports must cover the new default view, or (6) a live default selection change can reach already-running readers that still use the old selection rule."
category: architecture
date: 2026-12-30
version: "1.2.0"
user-invocable: false
tags: [serving, default-selection, engine-variant, cluster-pin, explicit-selection, base-recipe, rollback, validation-record, slot-cost, recipe-override, live-configuration, rolling-upgrade, compatibility-warning, prepare-sync, model-starting, holder-serving, pool-adopt-config]
---

# Serving Default Recipe Switch

**Supporting evidence:** [notes](./serving-default-recipe-switch.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Make a measured alternate serving variant the default for selected clusters without losing the declared base recipe or letting derived tests, documents, and validation evidence follow the wrong view. |
| **Outcome** | Operational. A default switch moved to the measured variant on two clusters for two models while the base recipe stayed explicitly selectable; base-specific consumers, derived facts, and validation records matched the final views. A later live switch stayed on hold while an older running reader lacked the new selection rule. A prepare-time sync then changed three live defaults before cutover and caused default-route 503s while holder-managed replicas stayed healthy; restoring only the previous engine values restored default-route completions without a pool adoption or restart. |

A default switch is a selection change, not a recipe replacement. Keep the base
recipe declared, put the default in the selection layer, and make each consumer
select its view explicitly. A variant cluster block replaces base cluster
values; it does not inherit them. Base-specific tests and tools can fail or
change target when they inherit the new default. Validation records and
generated documents are valid only when they bind to the final selection view
and final image digests. Before a live switch, also check every running
component that reads the configuration at request time. An older reader can
route live traffic by the old selection rule until it is replaced.

## When to Use

- A measured alternate engine or recipe must become the default for one or more clusters.
- The previous base recipe must remain declared and selectable for explicit use or rollback.
- A cluster pin selects a variant whose cluster block overrides base cluster values such as a protected replica floor or resource shape.
- Base-specific tests, renderers, or operator tools assume the declared base is the default.
- Derived profile facts, replica ceilings, dynamic-load tables, validation specs, records, or reports must describe the new default.
- Final image bindings or merged main changes arrive after an earlier validation run or document regeneration.
- A live default selection is read by already-running components, and the fleet is still rolling to the release that understands the new selection.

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
| Who must understand the new default? | Every component running now that reads the configuration at request time. If an older reader uses the old selection rule, keep the live default unchanged. |
| How does release sync guard a live default change? | Warn and record the model and both default engines when a synced configuration changes the default for a model with a running replica. Resolve the effective default with the runtime tolerant reader. Do not sync a changed default engine while an older serving reader handles live traffic; a warning is detection, not permission. If the sync already happened, restore the previous engine values, leave pins and running replicas untouched, and prove a default-route completion. |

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

### Live Readers and Release Synchronization

Before a live default switch, inventory every component that runs now and reads
the configuration at request time. If an older reader still applies the old
selection rule, keep the live default unchanged. Use explicit engine selection
to validate the candidate until every serving reader runs a release with the
new rule. A live default change can route traffic to the wrong engine pool or
refuse it, even when the new recipe and the new release are correct.

When release preparation synchronizes the configuration for a model with
running replicas, resolve the old and new effective default engines and warn
when they differ. The chosen policy can be warn-and-continue: the sync still
writes the configuration, but it records the model and both engines and logs a
warning. Emit no warning when the model has no running replica. Resolve the
effective default through cluster pins and the default variant with the same
tolerant validation that the runtime reader uses. A supported predecessor
compatibility field must not suppress the warning. A malformed, unreadable, or
invalid configuration must not stop the sync. Remove the warning after no
supported reader lacks the new selection rule.

That warning policy does not make an engine-default change safe to write while
the older gateway serves. Engine selection is also request routing, not only
recipe rendering. A changed default can exclude every healthy replica of the
previous engine and produce `model_starting` or `model_start_unavailable` for
the affected models while sibling models continue to serve. Keep the previous
default until every serving reader supports the new selection rule. If a
prepare sync already changed it, stop the rollout and restore only the previous
engine values. Do not run `pool adopt-config`, restart pools, restart the
gateway, or restore unrelated configuration and model records. Preserve
administrator-owned model JSON and pool pins. Full-file hash equality with the
predecessor is not required; the recovered default engine is the required
state. Prove recovery with default-route completions and stable no-replica
refusal counters. A `service_state=starting` record or zero classic
`live`/`ready` counters is not proof of an outage when holder-managed replicas
still serve.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Let base-specific tests inherit the new default | Updated the locally rendered cookbook without checking tests that intentionally size the base node shape | The port-contract test failed because the default selected another engine with another port contract | Base-specific consumers must resolve the declared base engine explicitly; do not move their expected values to the new default |
| Changed only the base recipe floor | Left the variant cluster override at its earlier zero floor | The variant cluster block replaces the base cluster block, so the new default would lose the protected base floor | Copy protected base cluster values into the variant cluster override and assert the resolved floor for every view |
| Rendered baseline and candidate specs from the new default | Generated both validation specs after the pin changed without an explicit baseline engine | The baseline view could resolve the candidate engine, so the comparison lost its intended baseline | Render the baseline spec with an explicit baseline engine flag under the new default |
| Validated before final image bindings | Ran the gate on earlier images, then merged rebuilt image bindings | The records did not cover the final recipe images; the report cited stale jobs and hashes | Run the gate against final bindings, or rerun it and replace records and report identifiers |
| Trusted a clean merge of derived documents | Merged main after CI started and kept auto-merged generated tables and expected digests | The dynamic-load check was stale, and a shared expected digest conflicted because both branches changed its inputs | Regenerate derived documents at the merged tree and recompute source-derived expected values from merged inputs |
| Used one prompt hash for both report fields | Labelled the prompts-file hash as the prompt-set hash | Review found the record carried a different prompt-set hash | Keep prompts-file and prompt-set hashes separate and use the exact field names in the report |
| Changed a live default while an older reader still ran | Set the new default in the live configuration before every serving reader ran the release with the new selection rule | An older gateway read the configuration at request time and applied the old rule, so the new default could route or refuse live traffic incorrectly | Inventory live readers first. Keep the live default unchanged until every running reader has the new rule; validate with explicit selection. A warning detects the hazard but is not permission to make the change. |
| Parsed the old default with the strict write model | Resolved the old and new default from live and synced configurations with strict schema validation in the change warning | A supported predecessor compatibility field failed validation, the probe returned no value, and the warning was suppressed while the sync still wrote the new default | Resolve the effective default with the same tolerant reader the runtime uses, include variant pins, and test a supported predecessor field, malformed input, and unreadable input. |
| Synced a new default engine during prepare before cutover | The previous gateway kept serving previous-engine replicas while the live default selected another engine | Default-route requests returned `model_starting` and `model_start_unavailable` for the affected models even though holder-managed replicas stayed healthy. Zero classic counters also looked like an outage. | Restore the previous engine values immediately. Do not adopt configs, restart pools, or treat zero classic counters as proof of an outage. Verify default-route completions and that no-replica refusals stop increasing. |
| Restored the entire candidate file after a default-engine outage | Full predecessor hash was not necessary because unrelated candidate edits remained live | Recovery depends on the effective engine selection, not on reverting every edit. | Restore only the affected engine values, preserve administrator-owned model JSON and pool pins, and compare the resolved default with the runtime tolerant reader. |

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

live_default_switch:
  precheck: every running reader of the live configuration supports the new selection semantics
  older_reader_present: keep-live-default-unchanged
  validation_until_upgrade: explicit-selection
  changed_default_engine:
    rule: do-not-sync-while-older-reader-serves
    warning_is_detection_not_permission: true
    outage_signature: model_starting or model_start_unavailable while holder-managed replicas stay healthy
    false_outage_signal: classic live/ready counters or service_state starting can ignore holder-managed serving
    recovery: restore previous engine values only; no pool adoption or restart; preserve admin model JSON and pins
    recovery_proof: default-route HTTP 200 and no-replica refusals stop increasing
  sync_warning:
    trigger: synced configuration changes the resolved default for a model with a running replica
    record: [model, old_default_engine, new_default_engine, warning]
    sync_continues: true
    resolver: cluster pins and default variant through the runtime tolerant reader
    probe_failure: do-not-stop-sync
    remove_warning_when: no supported reader lacks the new selection semantics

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
- Before a live switch, every running reader of the configuration supports the new selection rule; otherwise the live default stays unchanged and validation uses explicit selection.
- A release sync that changes the resolved default for a model with a running replica still writes the configuration and records a warning that names the model and both engines. It emits no warning when the model has no running replica.
- The warning resolves cluster pins, the default variant, and supported predecessor compatibility fields with the runtime tolerant reader. Malformed or unreadable inputs do not stop the sync.
- If a prepare sync already changed the default engine, the previous engine values are restored without pool adoption or restart. Default-route requests return HTTP 200 and no-replica refusals stop increasing; holder-managed serving counts, not zero classic counters, confirm serving.
- The validation records bind to the final cookbook, spec, and image hashes, with baseline and candidate rendered for the intended views.
- Generated-document checks, focused behavior checks, required CI, and merge complete.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal model-serving control plane | Default switch for two models across two clusters with the base engine recipe kept selectable; focused checks, validation gate, and full CI passed | See [notes](./serving-default-recipe-switch.notes.md) |
| Internal model-serving control plane | Live default switch held while an older serving reader lacked the new selection rule; release-sync warning tests and config-reconciliation tests passed | See [notes](./serving-default-recipe-switch.notes.md) |
| Production serving fleet | Prepare-time sync changed the default engine for three live cookbooks while the previous gateway served; default-route requests returned `model_starting` for the affected models. Restoring the previous engine values, without pool adoption or restart, restored default-route HTTP 200 responses and stopped no-replica refusals from increasing | Generalized coordinates. See [notes](./serving-default-recipe-switch.notes.md). |

## References

- [serving-replica-floor-enablement](serving-replica-floor-enablement.md) — floor layers, variant overrides, and slot cost across checked-in contexts.
- [serving-lane-zero-floor-demotion](serving-lane-zero-floor-demotion.md) — retaining a superseded serving profile as a selectable rollback path.
- [pr-rebase-conflict-resolution-patterns](pr-rebase-conflict-resolution-patterns.md) — recomputing source-derived test pins and handling main movement.
- [engine-argument-compat-before-launch](engine-argument-compat-before-launch.md) — revalidating a recipe when its image, source, or runtime changes.
- [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md) — use the runtime tolerant reader for diagnostics on configuration shared across releases.
- [release-activation-with-live-old-release-outage](release-activation-with-live-old-release-outage.md) — check long-lived components before a live release changes their inputs.
