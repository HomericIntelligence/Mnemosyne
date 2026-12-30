# Notes: python-type-hints-and-mypy-patterns

## Evidence: slotted capability class (2026-12-29)

A capability class rejected direct construction and subclassing, held its state in `__slots__`, and created instances through a classmethod factory:

```python
__slots__ = ("_lease", "_lock", "_proofs", "_state")
```

- `__init__` raised `TypeError`.
- The `_mint` classmethod created the instance with `cls.__new__(cls)` and assigned each slot.
- `__copy__`, `__deepcopy__`, `__reduce__`, and `__reduce_ex__` raised `TypeError`.

The first mypy run on the module reported 22 errors in this class. Representative messages:

```text
"Capability" has no attribute "_proofs"; maybe "proofs"?  [attr-defined]
Cannot determine type of "_state"  [has-type]
Returning Any from function declared to return "Identity"  [no-any-return]
Argument 1 of "__reduce_ex__" is incompatible with supertype "builtins.object"; supertype defines the argument type as "SupportsIndex"  [override]
```

The repair added bare class-level annotations below `__slots__`:

```python
class Capability:
    __slots__ = ("_lease", "_lock", "_proofs", "_state")

    _lease: bytes
    _lock: threading.Lock
    _proofs: Proofs
    _state: str
```

It also changed the `__reduce_ex__` parameter from `int` to `typing.SupportsIndex`.

Verification commands and results:

- `python -m mypy <changed sources>`: `Success: no issues found in 226 source files`
- Focused behavior tests for the change: 531 passed, 6 skipped
- `ruff check` and `ruff format --check`: clean on all changed Python files

Limit: the message text and error count depend on the mypy release and the configured strictness. Confirm the error class against the local mypy output before you apply the change.

## Evidence: dictionary invariance in a new test (2026-12-30)

A new regression test assigned a string-valued dictionary to a local variable and passed it to a helper with a `dict[str, object]` parameter:

```python
pending = {"kind": "review", "scope": "all"}
consume(pending)
```

The focused test suite passed, and `ruff check` passed. The required lint check failed because its pre-commit run includes mypy over the test tree. Mypy reported two `[arg-type]` errors at the calls to the helper: the argument type was `dict[str, str]`, and the expected type was `dict[str, object]`. Mypy added these notes:

```text
note: "dict" is invariant -- see https://mypy.readthedocs.io/en/stable/common_issues.html#variance
note: Consider using "Mapping" instead, which is covariant in the value type
```

The review reproduced the errors locally with `uv run --locked mypy <changed test file>` (2 errors in 1 file). Limit: the fix was not applied in that session; confirm that an explicit `dict[str, object]` annotation or a `Mapping[str, object]` parameter clears the errors with a local mypy run.
