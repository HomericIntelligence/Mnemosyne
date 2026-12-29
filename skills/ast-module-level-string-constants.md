---
name: ast-module-level-string-constants
license: BSD-3-Clause
description: "Build repository-wide string-constant tables only from module-level assignments. Use when an AST checker resolves dynamic environment reads, configuration names, or literals across modules, so a function-local assignment cannot change an unrelated check or allowlist entry."
category: testing
date: 2026-12-24
version: "1.0.0"
user-invocable: false
tags: [ast, static-analysis, constants, environment-surface, allowlist, regression-test]
---

# Module-Level String Constants for AST Checks

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-24 |
| **Objective** | Keep function-local assignments out of a repository-wide string-constant table so that unrelated dynamic reads and allowlist entries stay correct. |
| **Outcome** | Verified local: a regression fixture caught a local-name collision, the focused checker tests passed, and the full checker invocation passed. |

## When to Use

- An AST walk builds a shared table of string constants for environment-variable,
  configuration, or literal-surface checks.
- A check must resolve a dynamic read, such as `if key in os.environ`, through a shared
  name or constant table.
- A refactor removes or renames function-local variables and an unrelated check or
  allowlist entry changes unexpectedly.
- Test files and production files share simple names such as `key`, `name`, or `value`.

## Verified Workflow

### Quick Reference

Collect only module-level assignments. A local assignment inside a function, method,
lambda, or nested block is not a module constant.

```python
for tree in trees.values():
    for node in tree.body:  # module level only, not ast.walk(tree)
        if isinstance(node, ast.Assign):
            targets, value = node.targets, node.value
        elif isinstance(node, ast.AnnAssign) and node.value is not None:
            targets, value = [node.target], node.value
        else:
            continue
        if not (isinstance(value, ast.Constant) and isinstance(value.value, str)):
            continue
        for target in targets:
            if isinstance(target, ast.Name):
                seen.setdefault(target.id, set()).add(value.value)
constants = {
    name: next(iter(values)) for name, values in seen.items() if len(values) == 1
}
```

### Suggested Approach

1. Bind only `Assign` and `AnnAssign` nodes in `tree.body`. Do not descend into function,
   method, lambda, class, or nested-block bodies for the constant table.
2. Keep a name only when every module-level assignment gives it one unique string value.
   Drop a name with two different values so a dynamic read stays unresolved rather than
   resolving to the wrong literal.
3. Treat a name that the table cannot resolve as dynamic. Require the documented dynamic
   allowlist row; do not let an unrelated local assignment turn it into a named read that
   a rule can silently ignore.
4. Add a regression fixture with a function-local string assignment in one file and a
   dynamic read in another. Assert that the dynamic read is still reported. The fixture
   fails if a local assignment resolves the other file's key.
5. When a checker result changes after a refactor, compare the constant table before and
   after the change. Look for a removed or renamed local assignment that made a shared
   name unique by accident. Do not fix the symptom by deleting the allowlist row; fix the
   table's scope rule.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Walk every `Assign` in the tree | Included function-local assignments in the shared constant table | Removing local test assignments changed an unrelated dynamic read into an ignored non-matching literal, leaving a stale allowlist row | Only module-level assignments define shared constants |
| Delete the stale allowlist row | Treated the checker report as an obsolete entry | The real dynamic read still exists; deleting the row hides it instead of correcting the analysis | Keep the row and correct the table's scope rule |
| Rename locals without a regression fixture | Assumed a name is harmless because it appears only in tests | A local `key = "..."` can collide with another module's `key` read and silently change the result | Always include a local-name collision fixture |

## Results & Parameters

### Configuration

```yaml
constant_table:
  include: [ast.Assign, ast.AnnAssign]
  scope: tree.body_only
  name_resolution: unique_module_level_string_only
  ambiguous_names: drop
  unresolved_reads: dynamic_allowlist_required
  regression_fixture: local_assignment_in_one_file_and_dynamic_read_in_another
```

### Expected Output

- A function-local assignment cannot resolve an unrelated dynamic read as a named literal.
- Dynamic reads that need an allowlist row remain visible to the checker.
- The regression fixture and the checker's focused tests pass, and the full checker
  invocation reports no stale allowlist entry.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Local AST environment-surface checker | Regression fixture plus checker invocation | The fixture reports the dynamic read; the focused suite passed 26 tests and the checker invocation passed. |

## References

- [Supporting evidence and sanitized fixture](ast-module-level-string-constants.notes.md)
- [Source literal census before profile-enforced configuration](source-literal-census-profile-enforced.md)
