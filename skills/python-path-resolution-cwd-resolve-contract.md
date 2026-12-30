---
name: python-path-resolution-cwd-resolve-contract
license: BSD-3-Clause
description: "Preserve resolved-path contracts when repository-root helpers, expected test paths, or canonical-path validators cross symlinked or aliased directories. Use when: (1) implementing path-returning helpers, (2) writing tests for functions that return resolved paths, (3) diagnosing symlink-fragile test failures or a canonical-path validator that rejects a fixture path before the assertion."
category: testing
date: 2026-06-13
version: "1.4.0"
user-invocable: false
verification: verified-local
tags: []
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/python-path-resolution-cwd-resolve-contract.history"
history-cleanup-date: "2026-09-20"
---

# Python Path Resolution: CWD Resolve Contract

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-06-13 |
| **Objective** | Preserve resolved-path contracts for path-returning helpers, expected test paths, and canonical-path validators. |
| **Outcome** | Successful — single-line fix plus assertion fixes; a later case reproduced a fail-closed canonical-path rejection alone before the target assertion. |
| **Verification** | verified-local |

## When to Use

- Implementing any helper that returns a `Path` and has a `Path.cwd()` fallback
- Writing tests that compare `result == some_path` where the function under test calls `.resolve()`
- Diagnosing intermittent test failures on macOS where `$TMPDIR` is a symlink through `/private/`
- Planning code reviews for path-returning utilities
- When writing a TDD regression guard for a path-returning helper — the test must assert `is_absolute()`, not just `isinstance(Path)`
- A test fails in a fail-closed canonical-path validator with `must be a canonical absolute path` before the assertion under test
- You must decide whether a single test failure is test-order contamination or a stable fixture or host path precondition

## Verified Workflow

### Quick Reference

```python
# CORRECT: both branches resolve
start_path = Path.cwd().resolve() if start_path is None else Path(start_path).resolve()

# WRONG: cwd() branch unresolved — fallback returns inconsistent type
start_path = Path.cwd() if start_path is None else Path(start_path).resolve()

# CORRECT test assertion for resolved-path functions
assert result == mock_git_repo.resolve()

# FRAGILE test assertion — fails on macOS where $TMPDIR is a symlink
assert result == mock_git_repo

# Canonical-path validator probe: evaluate these conditions read-only before changing the input.
path = Path(value)
print(path.is_absolute(), str(path) == value, path.resolve(strict=False) == path, path.resolve(strict=False))
```

```text
Failed node fails alone with the same pre-assertion error -> stable code, fixture, or host precondition.
Failed node passes alone under the same environment       -> shared-state, test-order, or concurrency candidate.
```

### Detailed Steps

1. When writing a helper that returns a resolved `Path`, ensure ALL branches call `.resolve()` — including the `Path.cwd()` fallback case.
2. Document the return contract in the docstring: "Returns an absolute, resolved Path."
3. For helpers whose contract returns resolved paths, call `.resolve()` on expected values
   in equality assertions. Preserve lexical paths when that is the actual API contract.
4. To find existing fragile assertions: `grep -n "assert result ==" <test-file>` and check if the expected value calls `.resolve()`.
5. Add an explicit `is_absolute()` check to the `None`/fallback test case: `assert get_repo_root(None).is_absolute()`.
6. Reproduce a failed node alone under the same pinned environment before you name test order or shared state. If it passes alone, compare environment identity and treat shared state, test order, or concurrency as candidates. If it fails alone with the same error before the assertion, classify a stable code, fixture, or host precondition.
7. For a fail-closed canonical-path validator, evaluate all three conditions (`path.is_absolute()`, `str(path) == value`, and `path.resolve(strict=False) == path`) and report the resolved difference. When a fixture supplies a host-bound path outside the test root, stage a test-owned canonical path under a resolved root. Do not weaken the validator to accept a noncanonical or host-bound path.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| isinstance-only regression guard | Used `assert isinstance(result, Path)` as the sole test for the `Path.cwd().resolve()` fix | Passes before AND after the fix on Linux — `Path.cwd()` is already absolute, so zero coverage | Fallback tests for resolved-path helpers MUST assert `is_absolute()` — isinstance proves type only |
| Relying on `isinstance(result, Path)` in fallback test | `test_uses_cwd_when_none` only checks `isinstance` | Does not verify the path is resolved/absolute — a symlink path is still a `Path` | Fallback tests must also assert `is_absolute()` to prove the resolve contract |
| Skipping `.resolve()` on `Path.cwd()` | `Path.cwd() if ... else Path(start_path).resolve()` | Returns unresolved path on fallback code path — inconsistent return type | Both branches of a ternary path assignment must call `.resolve()` |
| Comparing `result == tmp_path` in test | `assert result == mock_git_repo` | Fails on macOS where `tmp_path` is under `/var/folders/...` which is a symlink to `/private/var/...`; `get_repo_root` resolves through the symlink but `tmp_path` does not | Always call `.resolve()` on expected path values in test equality checks |
| Check only that a fixture path exists and is absolute | A host path existed and started with `/`, but a fail-closed canonical-path validator rejected it with `ValueError` before the assertion | Existence and an absolute prefix do not prove the raw string equals `str(Path(value))` and `Path(value).resolve(strict=False)` | Probe all three validator conditions, report the resolved difference, and stage a test-owned canonical path instead of weakening the validator |

## Results & Parameters

**Pattern: Path-returning helper with fallback**
```python
def get_something(start_path: str | Path | None = None) -> Path:
    # Always resolve both branches
    start_path = Path.cwd().resolve() if start_path is None else Path(start_path).resolve()
    # ... logic ...
    return start_path  # guaranteed to be resolved on all code paths
```

**Pattern: Test assertion for resolved-path function**
```python
# After: pytest fixture mock_git_repo = tmp_path / "repo"
result = get_repo_root(mock_git_repo)
assert result == mock_git_repo.resolve()  # not: == mock_git_repo
```

**Pattern: Fallback test with resolve-contract assertion**
```python
def test_uses_cwd_when_none():
    result = get_repo_root(None)
    assert isinstance(result, Path)
    assert result.is_absolute()  # proves the resolve contract
```

**TDD regression guard — insufficient vs required:**
```python
# INSUFFICIENT — passes before and after fix on Linux:
assert isinstance(result, Path)

# REQUIRED regression guard — fails before fix on symlinked $TMPDIR, passes after:
assert result.is_absolute()
```

**Audit command to find fragile assertions:**
```bash
grep -n "assert result ==" <test-file>
# Check each one: does the RHS call .resolve()?
```

**Canonical-path validator probe**
```python
path = Path(value)
conditions = {
    "is_absolute": path.is_absolute(),
    "str_equal": str(path) == value,
    "resolve_equal": path.resolve(strict=False) == path,
}
print(conditions, path.resolve(strict=False))
```

| Observation | Classification | Action |
|-------------|----------------|--------|
| A failed node also fails alone with the same error before the assertion | Stable code, fixture, or host precondition | Report the pre-assertion failure and correct the input or precondition; do not name test order or shared state |
| A failed node passes alone under the same environment | Shared-state, test-order, or concurrency candidate | Compare environment identity, then isolate the shared input or race |
| A canonical-path validator rejects an existing absolute path | Noncanonical or aliased path input | Compare the three validator conditions, report the resolved difference, and stage a test-owned canonical path under a resolved root |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A Python repository | Path-helper fallback and symlink test assertions | Focused helper tests and the unit suite passed in the source session. |
| A Python repository | Focused test selection and single-node isolation rerun on a shared host | One node failed in a canonical-path validator before the assertion in both runs while four sibling nodes passed. |
