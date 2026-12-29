---
name: fail-closed-validator-registered-exception
description: "Narrow a deny-by-default validation with one registered exact-identity exception without breaking its refusal test contract. Use when: (1) one artifact must pass a shared validator that refuses a flag or setting for every consumer, (2) the exception is keyed on an exact composite identity such as source repository, immutable revision, and content digest, (3) a parametrized refusal test enumerates all shipped records and includes the newly excepted subject, (4) a deployed hotfix changed the identity digest, or (5) the exception registry and the activating record edit are separate changes."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [fail-closed, deny-by-default, allowlist, exception-registry, exact-identity, policy-narrowing, parametrized-test, refusal-test, test-contract, drift-binding, digest, seal-check]
---

# Fail-Closed Validator Registered Exception

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Admit exactly one pinned artifact through a shared deny-by-default validator while every other consumer keeps the default refusal and the test contract stays sound. |
| **Outcome** | Operational planning pattern. A plan review established the exception shape, the broken parametrized refusal case, the change ordering, and the evidence-first rule for a disputed identity digest. No implementation or CI run followed the planning exchange. |

A deny-by-default validator is a shared security control. One exact-tuple
exception keeps its default when the tuple names the artifact and its content
digest. The exception is not a category toggle. Do not add a pattern, prefix, or
default-open switch.

## When to Use

- A shared validator refuses a flag or setting for every consumer, and exactly
  one pinned artifact needs that flag admitted.
- The admission key is a composite identity, for example source repository,
  immutable revision, and content digest.
- A parametrized test asserts refusal for every shipped record and includes the
  newly excepted subject.
- The exception registry and the activating record edit are separate changes.
- A deployed hotfix changed the identity digest, and a root-cause issue owns the
  mismatch.
- An override layer can change one key component, or can replace the base value
  list.

Do not use this entry to bypass a gate temporarily (see
[gate-bypass-enumerate-every-enforcement-path](gate-bypass-enumerate-every-enforcement-path.md))
or to verify that a claimed missing control is really absent (see
[verify-issue-premise-against-code-before-planning](verify-issue-premise-against-code-before-planning.md)).
A policy-document carve-out and lifecycle threading of an opt-in relaxation are
different intents.

## Verified Workflow

### Quick Reference

```text
registry   module constant frozenset of exact tuples beside the validator; exact equality; refusal message unchanged
binding    admission test LOADS the shipped record; one mutation test per key component
order      exception registry lands before the activating record edit
disputed   do not copy a hotfix digest; route the correction to the root-cause issue
scope      check override merge semantics and base-versus-resolved keying; recompute derived identities
```

### Suggested Approach

1. **Keep the refusal message identical.** Extend the existing guard condition;
   do not reword the error. Existing rejection matchers and callers depend on the
   message.

2. **Register one exact tuple beside the validator.** Use a single-entry set of
   tuples and exact equality only. Do not match by prefix, glob, or regular
   expression. A shared-code registration puts each new admission under the full
   review of the control that it narrows. Prefer this over a per-record toggle
   when the validator already holds artifact-specific constraints.

3. **Compare the key with the evaluation scope.** The guard can run for each
   resolved consumer (cluster, tenant, or lane override) while the key reads
   base-level fields. Check two items in the merge code:
   - Which key components can an override change? If an override can change one
     key component while the exception reads the base value, record the gap. The
     pinned record must keep the components equal.
   - Does an override replace the base list or concatenate it? A base-level entry
     reaches every resolved consumer only when the merge concatenates. Read the
     merge function; do not assume.

4. **Enumerate every test that pins the refusal.** A literal-message grep finds
   only literal pins; parametrized and generic matchers pin the same behavior
   without the message text (see
   [message-grep-misses-generic-behavior-pins](message-grep-misses-generic-behavior-pins.md)).
   Run the owning test file as the authoritative enumeration.

5. **Replace the universal-refusal case.** A parametrized "refuses for every
   shipped record" test that includes the newly excepted subject pins the
   removed behavior. Remove only that subject from the universal refusal list.
   Keep every non-excepted subject refused. Add two tests in its place:
   - **Admission test:** load the shipped record (its real pinned values) and
     assert that the validator admits the activating request. This binds the
     registry to the shipped record: a later record edit fails until the registry
     follows it.
   - **Mutation test:** change one key component at a time (a different source
     repository, a different revision, a different digest) with the other
     components intact, and assert the unchanged refusal for each change.

6. **Order the two changes.** When the registry lives in shared code and the
   activating value is a record edit, land the registry first, or earlier in the
   same stack. Without the registry, the validator rejects the activating value,
   so the activating change and its tests cannot pass. Record the dependency in
   both plans.

7. **Do not sync a disputed digest.** If a deployed hotfix changed the identity
   digest to match a live artifact and the owning root-cause issue requires an
   evidence-first answer, do not copy the new digest into the repository in this
   change. A seal or digest check exists to detect drift. Editing the expected
   value to match the observed artifact hides the drift. Route the digest
   correction to the root-cause issue. The admission test fails until the
   correct value is established; that failure is the check that works.

8. **Recompute derived identities.** If the activating value feeds a
   content-derived identity (deployment identity, compatibility hash), recompute
   the pinned values and update their assertions in the same change.

9. **State the proof limit.** The admission test proves that the registry and
   the shipped record agree. It does not prove that the artifact bytes are
   qualified. Qualification keeps its own evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Copy the deployed hotfix digest into the repository | The deployed release changed the expected digest to match a sealed artifact whose identity an open root-cause issue disputed | The root-cause issue requires correction from evidence, not from the new number. The seal check exists to catch exactly this drift | Route the digest correction to the root-cause issue. Keep the coupling test failing until the artifact is proven correct |
| Keep the universal parametrized refusal test unchanged after adding the exception | Added the registry entry and left the "refuses for every shipped record" parametrization as written | The parametrization loads the newly excepted record and still expects refusal, so it fails and it pins the removed behavior | Remove the excepted subject from the universal list and replace it with an admission test plus per-component mutation tests |
| Land the activating value before the registry | Planned the record edit that adds the flag as a standalone change | The shared validator still refuses the flag for every consumer, so the change cannot pass validation or its tests | Land the exception registry before the activating record edit, or earlier in the same stack |
| Assume a base-level entry reaches every context | Treated the base-level value as active for all resolved consumers without reading the merge | The claim stayed unverified until review read the merge: the base list concatenated with the override, so it held here. A replace merge would leave the activating context refused | Read the override merge and the key evaluation scope before you claim coverage |

## Results & Parameters

### Configuration

```yaml
exception_registry:
  location: module constant beside the validator
  shape: frozenset of exact composite-key tuples
  match: exact equality only
  refusal_message: unchanged
tests:
  admission: loads the shipped record and expects admission
  mutations: one per key component, each expects the unchanged refusal
ordering:
  before: exception registry
  after: activating record edit
disputed_digest:
  action: route to the root-cause issue
  forbidden: copy the hotfix value into the record
scope_checks:
  - override merge: replace or concatenate
  - key evaluation: base fields or resolved fields
  - derived identity: recompute pinned values
```

### Expected Output

- The registry holds one exact tuple. All non-excepted records still refuse with
  the original message.
- The admission test fails when the shipped record changes without the registry,
  and passes when they agree.
- The mutation tests each refuse when one key component changes.
- The activating change lands after the registry and passes validation.
- A disputed digest stays unchanged until the root-cause issue establishes the
  correct artifact.

## Verified On

| Project | Context | Details |
| ------- | --------- | --------- |
| An internal multi-model inference platform | Plan-and-review exchange to admit one forbidden engine flag for one pinned model artifact, December 2026 | Evidence verified against repository code, configuration records, and their tests at plan time. The exchange ended in GO; no implementation or CI run followed. See [notes](fail-closed-validator-registered-exception.notes.md). |

## References

- [Message grep misses generic behavior pins](message-grep-misses-generic-behavior-pins.md) — enumerate parametrized refusal pins before a contract change.
- [Verify the issue premise against the code before planning](verify-issue-premise-against-code-before-planning.md) — verify the claimed absent control before planning a new one.
- [Gate bypass: enumerate every enforcement path](gate-bypass-enumerate-every-enforcement-path.md) — a temporary bypass differs from a registered permanent exception.
