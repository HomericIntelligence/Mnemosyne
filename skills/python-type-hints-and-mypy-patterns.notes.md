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
