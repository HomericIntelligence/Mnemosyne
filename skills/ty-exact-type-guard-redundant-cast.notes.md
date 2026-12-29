# Notes: ty-exact-type-guard-redundant-cast

Supporting evidence for the main entry. Privacy-safe: no repository,
organization, host path, issue, or proprietary code identifiers.

## Source evidence

- A new adapter method narrowed a stored capability value with an exact-type
  guard: `if type(capabilities) is not self._CAPABILITIES: return ...`. After
  the guard, a local variable used `cast(CapabilityBase, capabilities)` to name
  the narrowed base type for attribute access.
- Validation reported two findings on the same line:
  - `ruff check` TC006 at the cast type argument: the type expression of a
    runtime `typing.cast` must be quoted.
  - The type checker reported `redundant-cast` on the cast value: the value is
    already of the narrowed type after the exact-type guard.
- Direct repair: replace the cast with a direct assignment to the value and
  remove `cast` from the `typing` import. The linter and the type checker both
  reported no findings after the edit. The formatter then collapsed lines
  around the edit, and no test content changed.

## Tool notes

- The type checker narrows `type(value) is ExactType` guards. It does not
  require a cast to expose the narrowed type after the guard.
- `typing.cast` returns its argument unchanged at runtime, so deleting a
  redundant cast cannot change behavior.
- Sibling entries:
  - `mypy-narrow-cast-not-assert-ruff-s101` tells when a cast is necessary in
    production code under mypy with ruff S101.
  - `ty-classmethod-isinstance-cls-no-narrow` covers a guard form that does not
    narrow (`isinstance(value, cls)` in a classmethod).

## Limits

- verified-local; one `ty` release and one `ruff` release observed. Later
  releases may change narrowing or cast rules.
- The finding pair applies to configurations that select Ruff TC006 and enable
  the type checker's redundant-cast diagnostic.
