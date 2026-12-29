---
name: guard-relaxation-lifecycle-threading
description: "Thread an opt-in relaxation of a fail-closed guard through every check in an admission, revalidation, and post-admission read lifecycle. Use when: (1) a fail-closed guard gains an allowlist or capability flag for approved targets, (2) private helpers called inside the admitting function or methods on the admitted object run the same guard, (3) admission tests pass but a post-admission check denies, or (4) a descriptor-based guard needs an inspection fallback that must stay fail-closed."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags: [fail-closed, policy-threading, opt-in-relaxation, admission-lifecycle, revalidation, bound-object, allowlist, capability-policy, descriptor-bound, three-state-verdict]
---

# Guard Relaxation Lifecycle Threading

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make a narrowly scoped relaxation of a fail-closed guard apply to the complete lifecycle of an admitted object, without relaxing any other object or caller. |
| **Outcome** | Design rule. A two-round plan review of a guarded root-binding change proved that an admission-only threading plan fails: the object admits, then the first revalidation or post-admission read denies it. The corrected design stores the policy on the admitted object and threads it through the helpers called inside admission. |
| **Verification** | unverified. The failure mode is proven by static call-graph inspection, not by an executed test. No implementation ran this rule. |

## When to Use

- A fail-closed guard (access-control read, permission probe, capability probe, integrity check) gains an opt-in allowlist or flag for approved targets.
- The guard has callers in three classes: the top-level admission function, private helpers that the admission function calls, and methods on the admitted object (revalidation, readers, duplicate-descriptor builders).
- The guard has a fail-closed default parameter that keeps old callers closed, and a plan leaves internal callers on that default.
- A review or plan wires the relaxation into the admission-call sites only.
- The guard decides from an open descriptor, and the relaxation needs a host or mount property that the caller cannot supply as a path.
- A guard reports two outcomes (allow, deny) but needs a third "unknown" outcome for inspection failures that only an approved target may tolerate.

## Verified Workflow

### Quick Reference

```text
Thread the relaxation through every guard caller class:
1. Enumerate every call of the guard in the module.
2. Top-level admission passes the effective policy explicitly.
3. Helpers called inside admission take the policy as a parameter.
4. The admitted object stores the policy (frozen field, fail-closed default);
   revalidation, readers, and duplicate builders use the stored value.
5. External module-level callers out of scope keep the default: closed.
6. The guard returns three outcomes: present, absent, unknown.
   Policy consent covers "unknown" only; a determinable result stays denied.
7. Probe properties from the open descriptor; fail closed on probe failure.
```

### Suggested Approach

1. Enumerate the guard callers first. A missed caller compiles and fails only at runtime: it uses the strict default and raises after admission succeeded.
2. Classify callers into three groups and treat each group differently:
   - admission call sites: pass the effective policy from the caller that already owns the configuration;
   - helpers called during admission (chain walk, child opens, path descent): add the parameter; they run before admission returns;
   - methods on the admitted object (revalidate, read, duplicate, identity): store the policy as a frozen field with a fail-closed default when the object is created. Revalidation must use the same verdict set that admitted the object, or it denies what admission allowed.
3. Keep the module-level default closed for external consumers that the change does not scope in. Do not widen the relaxation for them. Record them as follow-up.
4. Split the verdict into three states: target found, deterministically absent, and unknown. Policy consent changes "unknown" to "absent" only for an approved target. A successful inspection that finds nothing needs no policy; a determinable finding stays a denial.
5. Derive capability facts from the open descriptor. To learn a property of the object or its mount, resolve the descriptor (for example, read the process file-descriptor link and match the longest mount-table prefix) and return unknown on any read or parse failure. Do not accept a caller-supplied path for the probe: it re-opens the time-of-check/time-of-use window that descriptor identity checks exist to close.
6. Let the probed property, not a caller name or cluster name, choose the verdict. A per-cluster profile only supplies the allowlist value.
7. Add behavior tests for the complete lifecycle, not admission only:
   - approved target with an inspection error: admission, revalidation, and post-admission read succeed;
   - default-constructed admitted object: the same fixture denies;
   - unapproved target, missing entry, and unreadable probe source: deny even with a non-empty policy;
   - supported inspection with a present marker: denies and never consults the policy;
   - external default callers: behavior unchanged.
8. Make test inputs deterministic: inject the probe source (mount table or descriptor link) behind a private replaceable constant. Never read the host's live table in a test.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | --------------- | ------------- | -------------- |
| Admission-only threading | The plan passed the allowlist to the top-level admission checks only. Helpers inside admission and the admitted object's revalidation and read methods kept the fail-closed default. | The object admits, then the first revalidation or post-admission read calls the guard with the strict default and denies. Admission tests pass while the feature fails at runtime. | Store the policy on the admitted object and thread it to helpers called inside admission. |
| Caller-supplied path for the capability probe | The probe helper took a path argument for the filesystem lookup. | Descriptor-based guard call sites have no trusted path; a caller string re-opens the TOCTOU window that descriptor identity checks exist to close. | Derive the property from the open descriptor and fail closed when it cannot resolve. |

## Results & Parameters

### Configuration

```text
guard call:      check(descriptor, *, ..., approved_targets: tuple[str, ...] = ())
admitted object: frozen field approved_targets: tuple[str, ...] = ()
verdicts:        present | absent | unknown
policy consent:  unknown -> absent only when the probed property is in approved_targets
```

### Expected Output

- The admitted object passes revalidation and every post-admission read with the policy that admitted it.
- Any unknown property, unapproved target, or probe failure denies.
- Default-constructed objects and unscoped external callers stay fail-closed.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Plan review (generalized) | Guarded root-binding change, two review rounds | Failure mode found by call-graph inspection in a plan review; the corrected design passed round 2. No test executed this rule. See [notes](guard-relaxation-lifecycle-threading.notes.md). |

## References

- [Fail-closed validator: tool error and policy finding separation](cli-validator-fail-closed-tool-policy-separation.md)
- [A discovery-time bound does not bound a later re-open](bounded-discovery-unbounded-reread-toctou.md)
- [Directory identity checks with stable stat fields](directory-identity-check-stable-stat-fields.md)
