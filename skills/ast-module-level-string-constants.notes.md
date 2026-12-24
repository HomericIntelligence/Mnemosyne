# Notes: AST module-level string constants

Supporting evidence for the 2026-12-24 instance. It is sanitized: no project, repository,
issue, host, or secret identifiers are included.

## General fixture

One file assigns a local variable inside a function:

```python
def f():
    key = "not-a-target-name"
    return key
```

Another file performs a dynamic environment read:

```python
import os

for key in ("x",):
    if key in os.environ:
        pass
```

The desired checker result is an unlisted dynamic ambient read. A function-local
assignment must not resolve that read into a named non-target literal and hide it.

## Evidence

- A first implementation walked all `ast.Assign` and `ast.AnnAssign` nodes and added their
  string values to a shared constant table. Removing local assignments from tests changed
  the table and produced a stale dynamic-read allowlist entry.
- Changing the walk to `tree.body` stopped local assignments from entering the table. The
  dynamic read was reported again and the allowlist entry remained valid.
- The regression fixture was added alongside the scope change. The focused checker suite
  passed 26 tests, and the full checker invocation passed with no stale row.
- No other checker behavior was intended to change: module-level constants still resolve
  across modules, and names with conflicting values stay unresolved.

## Boundary

This lesson applies to shared constant resolution for dynamic environment reads or other
literal-surface checks. It does not change the allowlist policy, dynamic-read detection,
or what counts as a real ambient read. It only narrows which assignments may define a
shared constant.
