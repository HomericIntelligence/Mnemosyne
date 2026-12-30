---
name: prepublication-model-enablement-scaffold
description: "Enable the public configuration and request surfaces for a model before its checkpoint and engine support are published, using assumed recipe values and explicit non-claims while keeping fail-closed admission gates. Use when: (1) a model announcement exists but the checkpoint repository, immutable revision, manifest, or engine architecture class does not, (2) the owner asks to wire cookbook, image bindings, staging destinations, model defaults, and request guards before weights arrive, (3) a scaffold must not invent a source pin, checkpoint manifest, discovery metadata, or precision claim, or (4) a prepublication config change must keep load, stage, pull adoption, and older-reader behavior safe."
category: architecture
date: 2026-12-22
version: "1.1.0"
user-invocable: false
verification: verified-ci
tags:
  - serving
  - model-enablement
  - prepublication
  - scaffold
  - fail-closed
  - assumptions
  - non-claims
  - source-pin
  - staging
  - compatibility
---

# Prepublication Model Enablement Scaffold

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-22 |
| **Objective** | Wire the public configuration and request surfaces for a model before its checkpoint and engine support exist, without inventing source identity or weakening fail-closed gates. |
| **Outcome** | Operational. A prepublication scaffold enabled assumed serving configuration, floor-0 model defaults, a request-time guard, generated facts, and operator steps. Load, stage, inventory, and pull adoption stayed fail-closed until the source pin and staged weights exist. Focused checks and required CI passed. |

A model announcement is not an artifact identity or an engine-support claim.
An enablement scaffold can make the deployment ready for publication, but it
must keep missing artifacts missing and make every assumption visible.

## When to Use

- A model announcement gives a context size, input modalities, or reasoning
  modes, but no checkpoint repository, immutable revision, checkpoint manifest,
  or engine class exists.
- The owner asks to enable as many deployment surfaces as possible before
  weights arrive: recipe flags, image binding, staging destinations, per-lane
  defaults, request-time guards, generated facts, and operator guidance.
- The system already has fail-closed gates for absent weights, absent source
  identity, or adoption of an unpinned artifact.
- A change needs an assumption for topology, memory, flags, image, or staging
  location, but the immutable source identity is unavailable.

Do not use this entry when the checkpoint and engine support exist; use the
normal activation and qualification flow. For policy layers that select a model
during an inert registration, use
[inert-registration-policy-omission](inert-registration-policy-omission.md).
For engine-support proof, use
[forked-engine-model-support-evidence](forked-engine-model-support-evidence.md).

## Verified Workflow

### Quick Reference

| Question | Rule |
| --- | --- |
| What can the scaffold bind? | Operator-controlled runtime surfaces: assumed topology, flags, existing serving image, interpreter layout, and per-cluster staging destinations. Label every value as an assumption. |
| What must stay absent? | Every unavailable immutable identity: source repository, full revision, checkpoint manifest, and verified context-manifest row. Never substitute a placeholder or a guessed value. |
| What floor and policy shape? | Use floor `0` in each lane, no protected floor, no `floor_order`, no gateway placement, and no new per-model routing, admission, or fair-share entry that bypasses the allow-list. |
| What must the gates do? | Absent weights refuse load as `not_installed`; absent source identity refuses stage, inventory as `not_stageable`, and pull adoption. A pinned copy alone can pass adoption. |
| What may the change claim? | Only observed facts and explicit non-claims. Announced context or modalities are not measurements. A KV-cache dtype is not weight precision. Do not add discovery metadata before self-hosted behavior is verified. |
| How prove compatibility? | Exercise every refusal boundary and an older-generation reader of the seeded files. A floor-0 entry starts no replica. |
| How finish activation later? | Set the source repository and full revision, generate the context-manifest row, bind verified engine support and staging, measure topology/memory/behavior, then qualify and set a production floor only by owner decision. |

### Suggested Approach

1. **Separate evidence from assumptions.** List what exists now: the public
   announcement, the owner-approved topology and flag direction, the selected
   serving image, and the staging store. List what does not exist: checkpoint
   repository, immutable revision, checkpoint manifest, engine architecture
   class, measured capacity, and qualification evidence. Put the first group in
   the scaffold as assumptions. Keep the second group absent.

2. **Bind runtime and staging surfaces without inventing identity.** Use an
   existing image digest and the runtime revision that matches it. Bind each
   cluster's weights path inside its active model store. Set assumed topology,
   flags, parsers, environment, and graph bounds from owner direction or a
   named precedent. Leave `hf_repo`, `hf_revision`, and `checkpoint_manifest`
   unset. Do not add a placeholder commit, digest, or manifest.

3. **Describe trust fields by their real boundary.** If remote code execution
   is enabled, state that it trusts the checkpoint staged at the bound path.
   State that no checkpoint binding is checked and that source pinning and
   staging are operator controls. Do not claim that the flag validates the
   checkpoint.

4. **Keep the model inert and request-time guards bounded.** Use floor `0` in
   every lane's model defaults. Do not add a protected floor, `floor_order`, or
   gateway placement. Do not add a per-model routing, admission, or fair-share
   entry unless the allow-list admits it. If a request guard is needed, apply
   it at request time to the named input shape. Do not stop, evict, or mark
   unhealthy a running component because a record or artifact is absent.

5. **Prove each fail-closed and compatibility boundary with behavior tests.**
   Cover at least: absent weights refuse load with the documented code and
   path; absent source identity classifies inventory as not stageable; pull
   adoption refuses the unpinned scaffold and adopts a pinned copy; an older
   release reader parses the new seeded files without degradation; the request
   guard rejects the legacy shape and allows the supported shape; recipe,
   render, and generated-fact checks match the new floor and ceiling.

6. **Write the guide around assumptions, non-claims, and ordered remaining
   steps.** Record every assumption and every enabled surface. State explicit
   non-claims: the pinned engine may have no support class; announced context
   is not a verified ceiling or KV-capacity result; modalities are unproven;
   no discovery metadata is declared until engine behavior is verified; cache
   dtype is not weight format; no capacity, floor above zero, or qualification
   is approved. End with ordered steps for source pinning, manifest generation,
   release seeding, staged adoption, load, and measurement.

7. **Review against the current schema and bind validation to the exact head.**
   Rebase on current main when surrounding policy fields retire. Do not copy a
   retired field from a sibling recipe. If a head changes after local
   validation, record which commit ran locally and which commit CI tested.
   Treat a platform-blocked test as pending until CI runs it on the target
   platform.

8. **Replace assumptions only after publication.** Once the source exists, set
   the repository and full revision, generate the context-manifest row, record
   engine support with an image that carries the architecture, stage the
   checkpoint, measure topology, memory, and behavior, and update the assumed
   fields. Add discovery or modality claims only from verified
   behavior. Set a production floor only by a separate owner decision.

When a required artifact check cannot run on the local host, keep the scaffold
documented as locally unverified for that check and use target-platform CI or
an operator record. Do not convert an unrun check into a success claim.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Copy a sibling recipe field | Copied a driver-related recipe field from an existing model recipe into the scaffold. | The current schema had retired that field and rejected the recipe; the first review returned no-go. | Validate against the current schema first. Rebase and remove retired fields instead of copying sibling recipes by appearance. |
| Describe the trust flag as a binding check | The recipe comment said enabling remote code applied only to a verified checkpoint. | No checkpoint binding is checked; trust applies to whatever checkpoint is staged. Review returned the comment as inaccurate. | State the actual trust boundary and name source pinning and staging as operator controls. |
| Omit explicit limits from the guide | The initial guide listed the announced context window and native modalities without non-claims. | Readers could treat the announcement as a measured ceiling or proven behavior; review found the non-claims missing. | Add explicit non-claims beside every unverified capability or announcement-derived field. |
| Treat local results for an older head as current | Local checks ran on the reviewed commit, then a test-only update moved the head before merge. | The validation record named the wrong commit and review flagged the mismatch. | Bind local and CI evidence to exact commits. Re-check the delta when a head changes, even when the change is test-only. |
| Rely on local platform coverage | Proxy tests failed at fixture setup on a host without a required filesystem facility. | The failure was environmental, so the gate remained unverified locally. | Record the platform limit and verify the tests in target-platform CI instead of claiming local success. |
| Activation list carried a retired seal step | The scaffold listed "stage and seal the checkpoint" among the remaining activation steps. | The control plane retired its checkpoint seal command. Model and replica use now writes automatic provenance logs, so a seal is neither required nor possible. A guide copied from the list would direct a retired operation. | List only steps that the current command surface supports, such as staging. Check the command surface and documentation before you list a seal step. |

## Results & Parameters

### Configuration

```yaml
model: <logical-model-id>
autoscale_min_replicas: 0

assumptions:
  topology: <owner-directed or precedent value>
  runtime_flags: <owner-directed or precedent value>
  serving_image: <existing image digest>
  interpreter_layout: <existing image layout>
  staging_destination:
    <cluster>: <path under that cluster's model store>

unavailable_source_identity:
  checkpoint_repository: null
  checkpoint_revision: null
  checkpoint_manifest: null
  discovery_reasoning_metadata: null

non_claims:
  - no_engine_support_class
  - announced_context_not_measured
  - input_modalities_not_proven
  - cache_dtype_not_weight_precision
  - no_capacity_or_qualification_result
  - no_production_floor_above_zero

remaining_activation_steps:
  - pin source repository and full revision
  - generate and review the context-manifest row
  - record engine support and the matching image
  - stage the checkpoint
  - measure topology, memory, and behavior
  - qualify and set a floor only by owner decision
```

### Expected Output

- The recipe renders the assumed single-node script, and each lane reports
  floor `0` with no protected floor or per-model placement override.
- Generated profile facts list the model at floor `0` and the ceiling derived
  from the configured slots.
- Missing weights make load refuse with the documented not-installed code and
  path.
- Missing source identity makes stage and inventory refuse and blocks pull
  adoption until an exact source pin is present and staged.
- Behavior tests cover the refusal boundaries and an older-generation reader of
  the seeded files.
- The guide records every assumption, enabled surface, non-claim, and ordered
  remaining step.
- No source revision, manifest, capacity, precision, modality, or discovery
  claim is invented.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| An inference-serving control plane | Merged prepublication model-enablement scaffold with floor-0 defaults, assumed runtime bindings, staging destinations, request-time guard, and focused refusal tests | [Supporting evidence](./prepublication-model-enablement-scaffold.notes.md) |

## References

- [Inert registration with policy omission](inert-registration-policy-omission.md) — policy-layer consistency when a model is registered before it can serve.
- [Forked engine model-support evidence](forked-engine-model-support-evidence.md) — how to establish engine support instead of assuming it.
- [Serving replica floor enablement](serving-replica-floor-enablement.md) — floor semantics and enabling an on-demand start path.
- [Provenance absence warns when digest check remains](provenance-absence-warns-when-digest-check-remains.md) — boundary: absent source identity here is a required refusal, not optional traceability.
- [Model version retarget for issue-tracked enablement](model-version-retarget-issue-tracked-enablement.md) — what to do when a published checkpoint later changes.
