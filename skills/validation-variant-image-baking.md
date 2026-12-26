---
name: validation-variant-image-baking
description: "Build a separate validation-only image variant when a reviewed serving-image route or a read-only production image store blocks a production build. Use when: (1) a proof overlay must be baked onto existing production image bytes, (2) the overlay targets a missing derived base image, (3) normal production image pins must stay intact for rollback, (4) baked helper and tool files need hash read-back, or (5) deployment or timing claims are blocked by credentials or missing runtime wiring."
license: BSD-3-Clause
category: architecture
date: 2026-12-26
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [serving-image, validation-variant, provenance, rollback, read-only-store, base-image-reconstruction, baked-artifacts, hash-verification, fast-start, deployment-blocker]
---

# Validation-Variant Image Baking

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-26 |
| **Objective** | Produce a separate validation-only serving image variant without replacing production image bytes or bypassing the reviewed production build path. |
| **Outcome** | Operational. Variant images were baked from exact production image bytes or a reconstructed proof base, verified by per-file read-back, kept outside the read-only production store, and recorded with the exact owner blockers. No production or deployment claim was made. |

A validation variant is not a reviewed production serving image. Keep the two
artifacts separate: preserve normal production pins for rollback, bake only
files with proof or hash evidence, and record the owner actions that the
reviewed route and deployment lane still need.

## When to Use

- A proof overlay, helper, or runtime tool must become an image variant, but the normal production image must stay unchanged for immediate rollback.
- The reviewed build path cannot produce the variant because the pinned reviewed source lacks a required model or runtime feature.
- The production image store is not writable by the current identity, or the target deployment lane needs an unavailable credential.
- A proof overlay refers to a missing staged base image and must be reconstructed from a pre-patch base plus a recorded patch stack.
- Baked files, markers, or tool paths need content verification after image export.
- A deployment test, capture, restore, or speedup claim cannot run because lane authority or runtime wiring is incomplete.

## Verified Workflow

### Quick Reference

| Question | Rule |
| -------- | ---- |
| What is the artifact class? | Validation-only variant, not a reviewed production serving image. |
| Which base bytes? | Exact current production image when every existing overlay target matches its pristine manifest; else reconstruct pre-patch base plus exact patch stack and verify all pristine hashes. |
| Where does it live? | Outside the production store until the store owner publishes it. |
| What is baked? | Only proven overlay files and reviewed helper/tool/library/cache files, with a sidecar record of destinations, sizes, hashes, and modes. |
| How is it checked? | Verify inside the build job, then read back files and markers from the exported image. |
| How is it rolled back? | Keep the default recipe and image pin unchanged; remove the staging variant selection. |
| What may be claimed? | Only observed checks. No deployment or speedup claim when owner permission or matched timings are absent. |

```text
classify -> bind lineage -> bake outside production store -> verify inside and after export
-> keep default production pin unchanged -> record owner blockers -> limit claim
```

### Suggested Approach

1. **Classify scope before building.** State that the output is a validation-only
   variant. Keep every production recipe default and image pin unchanged. If
   the requirement says a reviewed build route produces reviewed serving images,
   do not present a staged variant as reviewed; record why the reviewed route
   cannot produce it today.
2. **Bind the exact base lineage.**
   - Extract the proof bind manifest and its pristine-hash manifest.
   - Compare every existing overlay destination in the candidate production
     image with its expected pristine hash. If all match, copy that exact
     production image file.
   - If the proof targets a missing derived image, locate its pre-patch base
     image and exact patch-stack commit. Apply every patch in a scratch tree,
     then compare every proof pristine hash. Apply the overlay only after the
     full source tree matches. Record that this lineage can differ from the
     current production image and that its runtime layout (system versus
     virtual environment) must match the overlay.
   - Do not assume a pre-patch base equals the proof base. One mismatch means
     the patch stack or base is wrong.
3. **Bake proven files and tools into a separate image.**
   - Use an isolated build job and node-local workspace. Copy the base image
     with the container export tool.
   - Install each proof overlay destination and each proven helper: native
     helper and receipt, checkpoint/restore binary, GPU checkpoint helper,
     interposer frontend/core/coordinator, restore plugin, shared libraries,
     cache redirect file, and any model-specific preload or retention fix.
   - Remove an existing destination symlink before installing a regular file.
     Set executable modes on executables and read-only modes on libraries and
     metadata. Use in-image runtime paths so the recipe does not need operator
     staging binds.
   - Write compatibility markers and a variant record containing only
     destinations, sizes, hashes, and modes. Keep host-only paths out of the
     image record.
4. **Verify inside the build and again from the exported image.**
   - In the build container, check every destination hash with a manifest,
     run a syntax compile of installed source files, and apply all required
     patches before the overlay.
   - After export, verify the image SHA-256, file name digest, every baked
     destination, and all required markers by extracting only those paths.
   - Reject missing, empty, symlinked, or edited files. Record the output
     digest, size, job state, and verification command.
5. **Prepare selection and rollback without changing production.**
   - Keep default cookbook and image pins untouched. Put the variant fields in
     a staging record and validate both the default view and the variant view
     with the real configuration loader.
   - Check whether a named variant that merges map-valued fields can remove an
     inherited value that the image rejects. A merge-only override cannot
     delete a base key; record the base-restructuring blocker instead of
     assuming the variant clears it.
   - For a GPU-serving variant, check the selected cluster engine: a default
     cluster pin can select another engine, and the variant must select the
     engine that the baked image supports.
   - Give the store owner the exact load command and digest. Rollback is the
     unchanged default recipe or removal of the variant selection.
6. **Bound the validation claim.**
   - If production store publication, lane credentials, or capture/restore
     wiring is unavailable, record exact commands and errors and continue the
     checks that do not need them. Do not edit live configuration directly or
     substitute another lane.
   - Do not claim deployment, capture, restore, or speedup from image-content
     verification alone. Claim a fast-start win only when warm
     restore-to-serving is strictly faster than cold-to-serving under matched
     conditions.

### Continue When a Step Is Unavailable

- If the production store is not writable, stop before publication, keep the
  staged image and sidecar, and record the exact owner command.
- If a lane administrator credential is pending or unavailable, do not mutate
  the live config tree; record the failing command and owner action.
- If the reviewed source lacks required model classes, record that the
  reviewed route is blocked and keep the staged variant explicitly
  validation-only.
- If a named variant cannot remove an inherited rejected environment key,
  record the merge limitation and the required base recipe change.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | --------------- | ------------- | -------------- |
| Present proof-baked images as reviewed serving variants | Planned to call the staged images reviewed serving outputs | Review rejected the plan because it bypassed the reviewed source, patch-stack, embedded record, and GPU-probe path | Classify staged outputs as validation-only and record reviewed-route blockers separately |
| Overlay onto a pre-patch base without replaying its patch stack | Compared a pre-patch base image with the proof overlay manifest | Multiple existing files differed from the proof pristine hashes | Reconstruct from the recorded patch stack, apply all patches, and verify every pristine hash before the overlay |
| Assume a named variant clears inherited environment keys | Planned to remove a rejected environment key with an empty variant map | Map-valued variant overrides merge with base values and cannot delete the key | Record the base-recipe blocker or move the inherited setting out of the base map |
| Treat proof-time host binds as production inputs | Planned to keep operator-staged helper, tool, and library paths in the runtime recipe | Production would still depend on non-durable operator paths and fail the artifact contract | Bake the proven files into the variant image and declare in-image paths |
| Edit the live lane config directly to run a test | The lane administrator credential was pending and the config tree was writable by group | Direct edits bypass the typed authority and race the running service | Record the exact credential and claim errors; keep the lane unchanged |
| Claim a deployment or speedup after build verification | Build and per-file read-back passed, but lane access and matched timing were missing | Image verification does not prove deployment, restore, or timing | Limit the claim to observed checks; gate speedup on matched warm-restore and cold-to-serving evidence |

## Results & Parameters

### Configuration

```yaml
scope: validation-only
normal_production_pins: unchanged
base_lineage:
  existing_overlay_targets: all_match_pristine_manifest
  missing_derived_base: reconstruct_patch_stack_and_verify_all_pristine_hashes
  record_different_production_lineage: true
baked_artifacts:
  - overlay_files
  - helper_and_build_receipt
  - restore_binary
  - gpu_checkpoint_helper
  - interposer_and_restore_plugin
  - shared_libraries
  - cache_redirect
  - model_specific_preload_fixes
verification:
  inside_build: [hash_manifest, syntax_compile, patch_apply]
  after_export: [image_digest, baked_file_readback, markers]
selection:
  default_unchanged_until_owner_publication: true
  rollback: remove_variant_selection
claim_gate:
  deployment: requires_live_lane_authority
  timing: warm_restore_to_serving_strictly_faster_than_cold_to_serving
blocked_action:
  record: [exact_command, exact_error, owner_action]
  no_direct_live_config_edit: true
```

### Expected Output

- Separate variant image files outside the production store, with base digest, proof artifact digest, source revision, per-file destination/size/hash/mode, and output digest recorded.
- Every baked destination and marker verified from the exported image.
- Unchanged production image pins and a one-step rollback to the default recipe.
- A concise staging record with exact owner publish, credential, artifact, and reviewed-route blockers.

## Verified On

| Project | Context | Details |
| -------- | ------- | ------- |
| Internal serving fleet | Four validation-only variants built from pinned serving bases, including one reconstructed from a pre-patch base plus a 32-patch stack matching all 23 proof pristine hashes | Build jobs completed; all 35 or 36 baked files per image passed read-back; default production pins stayed unchanged. Deployment stayed blocked by a pending lane credential and read-only image store. See [notes](validation-variant-image-baking.notes.md). |

## References

- [Blocked Probe: Pinned Evidence Substitution](blocked-probe-pinned-evidence-substitution.md) — read-only evidence substitution when an artifact access path is blocked.
- [Machine-Local Container-Artifact Validation Lane](machine-local-container-artifact-validation-lane.md) — digest-verified container artifact validation and least-privilege staging.
- [Serving Default Recipe Switch](serving-default-recipe-switch.md) — keep the default selection separate from the declared recipes and preserve explicit rollback.
