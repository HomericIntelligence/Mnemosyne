---
name: serving-replica-floor-enablement
license: BSD-3-Clause
description: "Verify that a serving replica floor enables the intended pool before you claim a warm lane. Use when: (1) a change raises, lowers, or adds a replica floor and the plan claims a warm or default lane, (2) a zero-floor pool must become available and the on-demand load path is the only documented start mechanism, (3) the same floor appears in a per-model recipe layer and a deployment-policy layer, or (4) a capacity check that sums floors disagrees with a recorded scheduler grant. Also use when a cluster pin selects an engine variant with its own floor, when capacity-warning tests use the model's positive recipe floor as an incidental fixture, when a recipe's resource shape changes and the checked-in contexts or tests still declare the old per-replica slot cost, when the source already retired a pool but the deployed config tree still resolves the old floor and the pool reports floor_breach with no issuance path, or when a model setting replaces the recipe floor as the runtime owner or a floor check runs without a bound deployment lane."
category: architecture
date: 2026-12-22
version: "1.4.0"
user-invocable: false
tags: [autoscaling, serving, replica-floor, pool-enablement, config-layers, runtime-authority, capacity-check, sealed-record, release, engine-variants, test-fixtures, resource-shape, slot-cost, config-sync, pin, deployed-tree, model-override, config-ownership, explicit-scope, missing-context]
---

# Serving Replica Floor Enablement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-19 |
| **Objective** | Change or move a serving replica floor or resource shape, prove that the runtime reads the intended layer and scope for each engine, and keep the pool, capacity, and test evidence consistent. |
| **Outcome** | Operational. Merged floor changes proved the runtime layer, the load and startup behavior, and the capacity checks. The amendments add the selected engine-variant floor layer, the incidental positive-floor test fixture failure, the recipe slot-cost branch, the deployed-tree residue branch, and the model-setting ownership and explicit-scope branch. |

## When to Use

Use this skill when these conditions apply:

- A change raises, lowers, or adds a replica floor, and the plan says the model is warm, default, or always available.
- A zero-floor pool must become available, and the on-demand load path is the documented start mechanism.
- The same floor appears in a per-model recipe layer and a deployment-policy layer, and you must know which one the runtime reads.
- A capacity check that sums floors disagrees with a recorded scheduler grant, and you must decide if the result blocks a release.
- A floor change must ride a release that pins a content-addressed pool record.
- A model declares engine variants or a cluster pins an engine, and the floor edit must cover the recipe view that the runtime selects.
- A floor change makes capacity-warning tests fail that used the model as an incidental positive-floor fixture.
- A recipe's resource shape changes (engine, parallelism, per-replica slot cost) and a checked-in context or a test still declares the old shape.
- A model setting becomes the floor authority, a recipe-only model must have floor 0, or a floor lookup runs without a bound deployment lane or cluster.

## Verified Workflow

### Quick Reference

Keep six rules:

```text
1. Resolve every layer the runtime can read before you edit: deployment policy or model setting, base cluster recipe, and the selected engine-variant recipe. Use one effective-floor resolver and pass the bound lane and cluster explicitly.
2. A floor configures an enabled pool. It does not create the pool.
3. Pick the start path from the floor value: zero permits the on-demand load, above zero requires the operator pool start.
4. A floor rotates the sealed pool record. Add the model to the release re-authoring list.
5. Check the slot cost too: every checked-in context that declares the model's per-replica slot cost must match the resolved recipe shape, and every test that pins the exact slot arithmetic must match the new shape. The capacity check catches that drift across every lane, not only the production lane, only in CI.
6. When a model setting owns the floor, an explicit value including 0 overrides the recipe default, an unset configured model inherits the recipe floor, a recipe-only model has floor 0, only the production lane has a protected floor, and an absent deployment context is not production and reports no floor.
```

### Suggested Approach

1. **Resolve the effective layer first.** Read the runtime resolver, not only the configuration files. When a model setting owns the floor, apply step 9. In a layered policy design where the policy and recipe floors still both apply, a deployment with bounded capacity applies the policy floor and can apply a ceiling; a deployment with unbounded capacity applies the resolved per-model recipe floor at runtime and the policy floor is inert. The mandatory-cost check uses the larger of the policy floor and the recipe floor when capacity is bounded and the policy declares a floor; otherwise it uses the recipe floor. Edit the effective layer. Keep the other layer equal, because a repository test may pin the pair or allow only zero or the recipe value.

   For a model with engine variants, resolve the engine that the cluster selects before you edit. A cluster pin can select a variant recipe. The variant replaces the base cluster recipe with its own cluster overrides. When the variant declares a top-level floor, that value replaces the base cookbook floor; the variant cluster does not inherit the base cluster floor. A change that edits only the base cluster floor and the deployment policy can leave an unbounded runtime floor unchanged. Edit the base cluster floor, each active variant floor, and the deployment-policy floor. Check the resolved floor for each engine view.

2. **Check that the pool exists.** The supervisor reconciles only pools that have a desired-state record. A floor keeps an enabled pool at a count. It does not create the record. List the desired records. If the record is absent, run the operator pool start once, for example `pool up <model> --replicas 1`.

3. **Select the start path from the floor.** A pool with a floor of zero has no uptime guarantee. The on-demand load request creates the pool and a time-bounded hold. A pool with a floor above zero is a protected tier: the load request fails with a protected-tier code and changes no state. After you raise a floor, do not tell users to use the on-demand load command. Give them the operator start command or the pool status.

4. **Check the sealed record.** A content-addressed pool record hashes the resolved recipe, including the floor. A floor change rotates the record. Find the release-prep re-authoring list. Confirm that an existing issue covers the model. If it does not, open a follow-up for that release boundary. Do not hand-edit a sealed record.

5. **Read the capacity check before you claim a result.** A grant check can charge every declared floor, including pools with no desired record and floors that are unrelated to the change. A shortfall can be a warning, not a refusal, when the supervisor starts anyway. Report the exact check, its demand model, and whether it blocks. Do not report a sum of only the policy floors as the check result.

6. **Expect identity rotation.** A deployment-policy edit can rotate the deployment context identity. Operator requests or holds bound to the old identity must be reissued. State this in the release notes, not only in the code change.

7. **Verify the pair and the behavior.** Run the tests that pin the policy floor to the recipe floor, the deployment-context tests, and the capacity checks. If the model's positive recipe floor was a fixture in unrelated capacity-warning tests, those tests can fail with no warning after the floor becomes zero. Search test references to the model, not only tests that pin the production floor. Replace the incidental fixture with a stable positive-floor recipe, or declare the bound in the bounded test context. Record the exact command and result. If the live operator tree is not writable, state that the change ships in the next release and give the one-time operator start commands.

8. **Match the slot cost across every checked-in context and test pin.** A change that edits a recipe's engine, parallelism, or slot cost changes the resolved cost for the model. Edit the per-replica slot cost in every checked-in context that declares the model, in the same change. Search the tests for the model and for the exact slot arithmetic before you edit; capacity-warning tests pin the cost as an incidental fixture. The capacity check fails in CI, not locally, and the failure names every lane. Keep the declarations and the test reconciliation in the same commit as the recipe edit.

9. **Use one effective-floor resolver with explicit scope and ownership.** When a model setting becomes the floor authority, keep one resolver and call it from capacity validation, runtime bounded views, operator notes, pool-record retention, scale floors, and supervisor fallbacks. Do not copy a second precedence rule into one consumer.
   - Apply the floor on the production lane only. Non-production lanes start at 0.
   - An explicit model floor, including `0`, overrides the recipe default. Do not use `max(explicit, recipe)`. An unset model setting inherits the recipe floor.
   - A recipe-only model with no configured model setting has floor 0, even when its recipe declares a positive floor.
   - An absent deployment context, lane, or cluster is not production. Do not select the production lane or a fallback cluster name. Return 0 or an empty note so the caller skips the floor check.
   - When sync or reconcile compares model settings, compare only the keys the release default owns. Preserve an administrator-only key and its origin when the default omits the key. Build a replacement pin from the current synced settings, not from the release default; if the model write is refused, keep the prior pin instead of falling back to sparse default settings.
   - Pin every branch with a test: explicit zero over a positive recipe floor, unset fallback to the recipe floor, recipe-only floor 0, non-production floor 0, absent context floor 0, an administrator-only key across sync and pin replacement, and a refused model write that keeps the prior pin.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Changed only the deployment-policy floor in an unbounded deployment. | The runtime used the per-model recipe floor, so the effective count did not change. | Resolve the runtime authority before you edit a floor. Edit the layer the runtime reads. |
| Attempt 2 | Claimed that the new floor would create a warm lane. | The pool had no desired-state record, so the supervisor never reconciled it and no replica started. | A floor does not create a pool. Check the desired record and run the operator start once when it is absent. |
| Attempt 3 | Told users to use the on-demand load command for the newly protected model. | The request failed with a protected-tier code because the resolved floor was above zero. | Choose the start path from the floor value: zero uses load, above zero uses the operator pool start. |
| Attempt 4 | Summed only the policy floors to predict the capacity check. | The check charged every declared recipe floor, including pools with no desired record, so the reported footprint was much larger. | Read the check's demand model. A shortfall can be a warning, not a refusal. Record the check type. |
| Attempt 5 | Edited the base recipe cluster floor and the deployment policy, then verified only the base recipe view. | A cluster pin selected a variant recipe. The variant cluster recipe replaced the base cluster recipe, and the variant's own top-level floor stayed above zero. The unbounded runtime floor did not change. | Resolve each selected engine view and edit its floor: base cluster, variant recipe, and policy. Assert every view. |
| Attempt 6 | Updated only the tests that asserted the production floor, then ran those tests. | Unrelated capacity-warning tests used the demoted model's positive recipe floor as an incidental fixture. At floor zero they emitted no warning and failed. | Find tests that rely on the model's positive floor as a fixture. Replace it with a stable positive-floor recipe or a declared test floor. |
| Attempt 7 | Changed a recipe's engine and slot cost while the checked-in contexts, including non-production lanes, kept the old per-replica declaration. | The capacity check failed across the non-production lanes in CI; the production lane was consistent already. | Keep the per-replica slot cost equal between every checked-in context and the resolved recipe in the same change, and reconcile the tests that pin the exact cost. |
| Attempt 8 | Used `max(explicit floor, recipe floor)` in some capacity checks, let a recipe-only model inherit the recipe floor, and treated an absent deployment context as production on a fallback cluster name. | Explicit zero did not disable a positive recipe floor; non-production and context-free callers could report a protected floor; validation refused otherwise valid writes. | Use one resolver: production only, explicit override including zero, unset configured fallback to the recipe floor, recipe-only floor 0, and absent context returns no floor. |
| Attempt 9 | Reconcile compared every model-setting key even when the release default omitted it, and pin replacement used release defaults after a refused model write. | An administrator-only per-cluster setting looked changed, was overwritten, and vanished from the replaced pin; a refused model write could replace the pin with sparse defaults. | Compare only release-owned keys, preserve administrator-only keys and origin, use current synced settings for the pin, and keep the prior pin when the write is refused. |

## Results & Parameters

### Configuration

Keep the effective and the mirrored layer equal:

```yaml
# Per-model recipe layer: the runtime floor in an unbounded deployment.
clusters:
  <cluster>:
    autoscale_min_replicas: 1
    autoscale_max_replicas: <ceiling>

# Selected engine variant: its recipe replaces the base cluster recipe.
engine_variants:
  <engine>:
    autoscale_min_replicas: 0

# Deployment-policy layer: the mirrored floor and the per-replica slot cost the resolved recipe uses.
policy:
  models:
    <model>:
      slots_per_replica: <gpu-slice>
      autoscale_min_replicas: 1
      autoscale_max_replicas: <ceiling>
```

Start an enabled pool once when the desired record is absent:

```bash
<operator-cli> pool up <model> --replicas 1
```

### Effective-Floor Decision Table

| Situation | Required result |
| --------- | --------------- |
| Production lane, explicit model floor 0, positive recipe floor | Floor 0; the recipe floor is overridden |
| Production lane, configured model with unset floor | Recipe floor |
| Production lane, recipe-only model with no model setting | Floor 0 |
| Non-production lane | Floor 0 |
| Absent deployment context, lane, or cluster | No protected floor; return 0 or an empty note |
| Sync sees an administrator-only key omitted by the release default | Unchanged; preserve the key and its origin |
| Model write is refused while a pin exists | Keep the prior pin |

### Expected Output

- The cookbook floor and the policy or model-setting floor agree under the active ownership rule.
- The per-replica slot cost in every checked-in context matches the resolved recipe shape.
- Each selected engine view resolves to the intended floor.
- Every floor consumer agrees on explicit overrides, unset fallback, recipe-only zero, lane scope, and absent context.
- An administrator-only per-cluster setting survives sync and pin replacement.
- A refused model write leaves the prior pin unchanged.
- The pool reports one live or desired replica after the operator start.
- The on-demand load path refuses the model with a protected-tier code.
- The sealed-record re-authoring has an owner in the release-prep list.
- The capacity check result names its demand model and says whether it blocks.
- The targeted floor, deployment-context, and capacity tests pass.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Production model-serving control plane | Merged floor-policy change for five model families, with a sealed-record follow-up and a full CI pass. | [notes.md](./serving-replica-floor-enablement.notes.md) |
| Production model-serving control plane | Zero-floor change on a model with a selected engine variant and incidental positive-floor test fixtures; full CI pass. | [notes.md](./serving-replica-floor-enablement.notes.md) |
| Production model-serving control plane | Engine-shape change (engine, parallelism, slot cost) across checked-in contexts; full CI pass. | [notes.md](./serving-replica-floor-enablement.notes.md) |

## References

- [serving-lane-zero-floor-demotion.md](./serving-lane-zero-floor-demotion.md): the related demotion decision, where a lane keeps its registration and loses its floor.
- [serving-idle-baseline-per-model-opt-out.md](./serving-idle-baseline-per-model-opt-out.md): the nullable per-model override and one-resolver rule for an additive baseline layer.
- [shared-default-fallback-single-source.md](./shared-default-fallback-single-source.md): delegating unset values to one canonical default without duplicating fallback literals.
- [live-hotfix-content-addressed-identity-rotation.md](./live-hotfix-content-addressed-identity-rotation.md): the identity chain that a recipe or floor edit rotates.
- [inert-registration-policy-omission.md](./inert-registration-policy-omission.md): policy layers that can name a model before the allow-list admits it.