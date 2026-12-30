---
name: fallback-default-opt-in-caller-audit
description: "Preserve existing fallback behavior for every supported caller when a shared helper gains an opt-in strict path. Use when: (1) a new keyword argument or flag makes an unconditional fallback, retry, or compatibility path conditional; (2) one caller opts into the new path while other callers omit the argument; (3) a review or regression shows that an omitted caller now fails on an input that the previous default handled; or (4) a regression test must distinguish the primary path from the fallback path."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - fallback
  - default-change
  - backward-compatibility
  - caller-audit
  - opt-in
  - legacy-caller
  - regression-testing
---

# Preserve Callers When a Fallback Becomes Opt-In

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Add a strict or targeted path to a shared helper without removal of fallback behavior that supported callers still use. |
| **Outcome** | Successful. Independent review found that a new default-off option removed a legacy caller's fallback. The repair opted that caller into the fallback, kept the targeted path strict, and passed focused tests and required checks. |
| **Verification** | verified-local: real-process tests, static checks, and required checks passed on the repaired revision. |

A new option does not change the old contract only because the new caller uses it correctly. Every supported caller that omits the option still uses the old default. Compare that default with the merge-base implementation before you make the new behavior conditional.

## When to Use

- A shared helper has an unconditional fallback, retry, compatibility route, or default start state.
- A change adds an optional parameter, flag, or mode that makes that behavior conditional for one caller.
- One caller passes the new option. Other supported callers omit it and rely on the previous behavior.
- A review or regression finds that an omitted caller now fails on an input that the old default handled.
- A regression test claims to prove the new path but its primary and fallback cases resolve to the same observable result.

Do not use this entry when the intended requirement is a breaking removal of the old behavior. In that case, migrate or remove each supported caller in the same change and record the breaking contract.

## Verified Workflow

### Quick Reference

```text
Before the change:
  inventory every caller of the shared helper
  record the behavior of callers that omit the new option
  preserve the old fallback for each supported caller
  opt in only the caller that needs the strict path
  test the new path and the omitted-option caller separately
```

### Suggested Approach

1. **Read the merge-base contract.** Open the helper implementation and its call sites at the merge-base commit. Record which failures or inputs reached the fallback. Do not use a docstring, a PR statement, or the new implementation as evidence of the previous default.
2. **Inventory every caller.** Search by the helper symbol, not only by the new option name. Classify each caller as the intended opt-in caller, a supported caller that inherits the default, or obsolete code. Include callers reached through legacy dispatch or queued work.
3. **Preserve the inherited default.** For every supported caller that omits the new option, keep the old outcome. Either make the new default preserve the old behavior or pass the compatibility option at each inherited caller. Use explicit opt-in at the caller that needs the strict path.
4. **Keep strictness local to the new path.** The new option can suppress an expected failure or select a stricter branch only for the caller that requests it. Do not change the shared default unless all supported callers move in the same change.
5. **Test each caller branch at the real boundary.** Use a fixture that executes the helper, not only a mock that records arguments. Assert that the opt-in caller gets its new result and that a caller which omits the option gets the previous fallback.
6. **Make the two outcomes distinguishable.** Give the primary path and fallback path different observable values, such as different revisions, records, or targets. If both paths produce the same value, a checkout or equality assertion can pass through the wrong path. Do not rely only on a log message to prove path selection.
7. **Compare the final diff with the baseline claim.** If the change says that other callers retain or lose behavior, verify that statement against the merge-base call sites. Add a regression for each supported compatibility caller that the implementation keeps.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Make the fallback opt-in with a new default-off option | Added a Boolean option with a strict default and passed it at the target caller only | A supported legacy caller omitted the option and failed with the same missing-input error that the old fallback prevented | Compare the new default with every caller that omits the option; preserve their old outcome |
| State that other callers still fail hard | Described the new strict default as existing behavior without a caller check at the merge base | The merge-base helper caught the failure and used the fallback for all callers | Verify behavior claims against merge-base source and call sites, not the intended new design |
| Test only the target path | Added real-process tests with the new option enabled | The tests proved the strict path but did not exercise the supported caller that omitted the option | Test the opt-in caller and each compatibility caller that relies on the inherited default |
| Use a fixture where primary and fallback results are equal | Set the target branch head equal to the base head | An assertion on the resulting checkout accepted either path, so only a log-string assertion distinguished them | Choose distinct observable results for the primary and fallback branches and assert them directly |
| Depend on a later stage to replace the wrong result | Noted that downstream synchronization would repair the checkout | The helper failed before the downstream stage could run, so the legacy caller never reached the repair | Keep the creation fallback when a later stage can only repair an already-created object |

## Results & Parameters

### Configuration

| Situation | Required behavior |
| --------- | ----------------- |
| Supported caller omits the new option | Keep its merge-base behavior and fallback path. |
| Caller requests the strict path | The caller passes the option explicitly. |
| Old fallback is intentionally removed | Migrate or remove every supported caller in the same change and record the break. |
| Primary and fallback test cases | Produce different observable results and assert each case. |
| Review claim about other callers | Compare it with the merge-base implementation and a test for an omitted-option caller. |

### Expected Output

- The target caller gets the new strict behavior.
- Each supported caller that omits the option keeps the previous fallback.
- A fresh or missing-input case on the compatibility path creates the fallback result instead of an early failure.
- The regression fails if the compatibility caller loses its fallback or if the primary path silently takes the fallback.
- The change description matches the measured merge-base and final behavior.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation repository | Shared detached-checkout helper with a deterministic review lane and a legacy isolated-review caller | Independent review reproduced the omitted-caller failure with a real repository fixture. The repair preserved the legacy fallback, kept the deterministic path strict, and passed 123 focused tests and required checks. See [notes](fallback-default-opt-in-caller-audit.notes.md). |

## References

- [CLI output fallback](cli-format-output-pola-silent-fallback.md) — audit production call sites before a fallback becomes a rejection.
- [Optional-dependency error consistency](error-message-consistency-optional-dependency-pola.md) — a tested fallback is contract evidence and caller handlers constrain scope changes.
- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md) — choose fixture values where the guarded branches produce different results.
- [Shared default fallback](shared-default-fallback-single-source.md) — keep one source for a fallback value; this entry covers preservation of each caller's behavior when a fallback becomes conditional.
