---
name: delegated-policy-field-removal
description: "Remove a configuration policy field and every enforcement path after the owning artifact or runtime takes over the policy. Use when a configuration field sets a compatibility or safety minimum that another component now owns, when a render-time warning or launch-time probe repeats that ownership, when removing the field leaves generated schema, checked-in configs, templates, docs, tests, pinned digests, or historical records stale, or when a retained-behavior test fails in a strict fixture helper with extra_forbidden for the retired field."
category: architecture
date: 2026-12-22
version: "1.1.0"
user-invocable: false
tags:
  - policy-removal
  - config-schema
  - enforcement-path
  - responsibility-transfer
  - generated-schema
  - launch-probe
  - pinned-digest
  - historical-records
  - strict-validation
  - negative-test
  - retained-behavior-fixture
  - tolerant-reader
---

# Retire a Delegated Policy Field and Its Enforcement Paths

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Remove a configuration policy field and all of its enforcement layers when another component owns the policy, without leaving stale configuration, generated artifacts, tests, or documents. |
| **Outcome** | Successful. The field, generated schema entry, checked-in declarations, render warning, launch probe, template blocks, helper module, and stale tests and comments were removed together; negative tests proved the old field is rejected and the probe is absent. |

A retained-behavior test can fail at fixture setup when it passes the retired field to a strict authoring helper. The strict model rejects the field with `extra_forbidden` before the behavior assertion runs. Keep the strict authoring helper. Build a valid current record with it, then add the retired field to the raw document and load that document with the tolerant runtime reader.

## When to Use

- A configuration field declares a minimum version, compatibility floor, or safety limit for an artifact, and the artifact or runtime now owns that compatibility.
- A render-time warning or launch-time probe repeats the policy. The orchestrator must not enforce or report a rule it does not own.
- The field removal affects a strict configuration model, checked-in configuration files, a generated schema, launch templates, an emitter script, documentation, or test helpers.
- A pinned contract digest or test-duration map includes the model or deleted test names.
- A retained-behavior test fails in a shared fixture helper with `extra_forbidden` for the retired field, before the behavior under test runs.
- You must decide whether dated historical records keep the retired field or change with the schema.
- Do not use this workflow when the policy still protects an unproven safety property, or when ownership has not moved. Keep the gate in those cases.

## Verified Workflow

### Quick Reference

```bash
# Find every active and historical expression of the policy before you edit.
rg -n '<policy_field>|<warning_marker>|<probe_module>' src/ scripts/ templates/ schema/ tests/ docs/

# After removal, active code and generated schema must have zero hits.
rg -n '<policy_field>|<warning_marker>|<probe_module>' src/ scripts/ templates/ schema/ tests/ docs/ configs/
```

### Suggested Approach

1. **Confirm the owner transfer, then delete the policy.** Remove the configuration field instead of keeping inert metadata. A reader that sees the field believes the policy runs, and strict authoring rejects the field later. Remove the render warning and launch probe too; a fallback warning or probe still enforces a rule that another component owns. Keep the gate when ownership has not moved or the safety property is unproven.
2. **Enumerate every expresser by artifact kind.** Search for the model field and its merge or override path; checked-in config files; the generated schema; renderer warning and probe command helpers; each launch template; deleted helper modules and tests; scripts that emit the field; docs and comments; test fixtures, duration maps, and pinned digest expectations.
3. **Retain adjacent fields with a different purpose.** A field with a similar name can serve another contract, such as recording observed host identity for snapshot compatibility. Keep it, update its comment to state the remaining use, and keep its tests. Do not remove by name similarity.
4. **Regenerate derived artifacts and recompute pinned values.** Run the repository schema exporter after the model change and include the generated schema diff. If serialized identity includes the removed field, run the pinned contract test through the production helper and update the bound digest to the new actual value. Delete entries for removed tests from the test-duration map.
5. **Keep dated historical records and mark them.** Old benchmark or measurement records can keep fields that were valid at capture time. Add a short note to each record, or to its owning page, that the field predates removal. Remove the field from active schema, checked-in config, templates, and source, not from dated evidence.
6. **Replace removed-behavior tests with rejection and retained-behavior tests.** Add a strict-load test that a config carrying the removed field fails with `extra_forbidden` and names the field. Assert that rendered launch scripts contain no probe command or marker. Keep the ordering and behavior assertions for unrelated preflight probes and fields that remain. Delete tests for the deleted probe module and update the tier list. When a strict fixture helper fails with `extra_forbidden` for the retired field, select the repair by the test intent. Remove the field from fixtures that build current authoring input. For a retained-behavior test that must present an older record, build a valid current record with the strict helper, add the retired field to the raw document, and load that document with the tolerant runtime reader. Keep the strict rejection test separate.
7. **Check older running generations.** An optional field removal keeps older renderers working because absence is normal. New strict authoring rejects old checked-in configs, so refresh them through the normal release flow. A deployed strict reader that rejects the new shape needs a versioned record or predecessor projection; do not remove the field at the same path without that boundary.
8. **Verify the removal.** Search active source, schema, config, template, script, and test paths for old identifiers. Run focused schema, render, variant, and boundary tests. Run the lint and environment-surface checks. On a host that differs from the deployment platform, separate host-specific failures with a baseline run. Record exact commands and results.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Keep the field as ignored metadata | Left the old policy key in configs after removing enforcement | Readers still treated the key as an active guarantee, and strict authoring rejected the key | Delete the field from the model, schema, configs, and docs; add a strict rejection test |
| Remove only the render warning | Deleted the warning while the launch probe stayed in the templates | Launch still refused or warned from the retired policy | Remove every expresser: warning, probe helper, template block, emitter, and helper test |
| Remove the source field only | Updated the model and configs but not the generated schema, pinned digest, or duration map | CI failed on stale generated bytes and a rotated contract digest, and deleted tests stayed in the duration map | Regenerate the schema, recompute the digest with the production helper, and delete removed test keys in the same change |
| Delete all similar names | Removed an adjacent observed-version field that fed snapshot identity | An unrelated contract lost its input | Classify each field by consumer and purpose before deletion; retain fields with a different contract |
| Rewrite dated benchmark records | Deleted the old field from historical measurement files | Dated evidence no longer showed what the run used | Keep historical records and add a retirement note or pointer |
| Leave the old probe assertion after removing the probe | A layout-probe ordering test still searched for the old probe marker | The test failed with a missing marker instead of proving the new order | Replace the marker expectation with an absence assertion and keep the ordering check for the remaining probe |
| Pass the retired field through the shared strict helper | A retained-behavior test called the normal authoring fixture helper with the retired field as an override | The strict loader failed with `extra_forbidden` during helper setup, before the behavior under test ran | Build the current record through the strict helper, add the retired field to the raw document, and load it with the tolerant runtime reader; keep strict rejection in its own test |

## Results & Parameters

### Configuration

```yaml
policy_removal:
  policy_owner: "<artifact or runtime subsystem that now owns the policy>"
  removed_surfaces:
    - schema_field
    - checked_in_configs
    - generated_schema
    - render_warning
    - launch_probe
    - launch_templates
    - emitter_script
    - docs_and_comments
  retained_fields: ["<adjacent field with a different contract>"]
  derived_updates:
    - generated_schema
    - pinned_contract_digest
    - test_duration_map
  historical_records: "keep dated fields with a retirement note"
  negative_tests:
    - "strict load rejects the removed field"
    - "rendered launch contains no probe command or marker"
  retained_behavior_fixture:
    current_record: "build with the strict authoring helper"
    retired_field: "add to the raw document only"
    parse: "use the tolerant runtime loader"
    strict_rejection: "keep in a separate test"
  verification:
    - identifier search in active and historical paths
    - focused schema, render, variant, and boundary tests
    - lint and environment-surface check
```

### Expected Output

- Active source, generated schema, checked-in configs, templates, scripts, docs, and tests have no retired policy identifier.
- A strict config with the removed field fails validation with `extra_forbidden`.
- A retained-behavior test supplies the retired field through the tolerant runtime reader and reaches its behavior assertion; a separate strict authoring test rejects that field with `extra_forbidden`.
- Rendered launch scripts contain no retired probe command or marker; unrelated probes keep their order and checks.
- The generated schema matches the model output. Pinned digests use the new value, and removed test names are absent from the duration map.
- Dated historical records keep the old field with a note that it predates removal.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A model-serving control plane | Removed a minimum host-driver policy field and launch GPU probe after the serving image took ownership of driver compatibility | Generalized counts and verification in [notes](delegated-policy-field-removal.notes.md). |

## References

- [Scope a removal by every expresser](planning-removal-scope-all-expressers.md) — enumerate every gate and keep shared arithmetic or the diagnostic that takes over.
- [Enumerate every enforcement path before a gate bypass](gate-bypass-enumerate-every-enforcement-path.md) — find action-path and status-path enforcement.
- [Retired config keys and silent drop resurrection](retired-config-key-silent-drop-resurrection.md) — the opposite case: a tolerant loader drops an old key, and new files must not revive it.
- [Serialized identity digests and additive fields](descriptor-digest-readmission-additive-fields.md) — recompute bound digests when model serialization changes.
- [Generated artifacts stale after input change](generated-artifacts-stale-after-input-change-pinned-regeneration.md) — regenerate generated schema with the repository exporter.
- [Inference image CUDA runtime fit](inference-image-cuda-runtime-fit.md) — runtime and driver compatibility belongs to the image side.
- [Testing a retired lever inertness guard](testing-retired-lever-inertness-guard.md) — when the removal already happened, ship inertness and resurrection guards.
- [Tolerant readers for cross-version records](tolerant-reader-cross-version-records.md) — preserve predecessor compatibility for deployed strict readers.
