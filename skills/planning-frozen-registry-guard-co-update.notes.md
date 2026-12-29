# Notes: planning-frozen-registry-guard-co-update

Supporting evidence for the 2026-10-31 "new consumer" instance and the 2026-12-24
wrapped seam-call instance. Generalized; no source-project identifiers.

## Guard shape observed

- The guard is a pytest module that walks the package source tree.
- Two tables: a routed-module table (each entry a module path plus a purpose phrase) and an
  exclusion table (module path plus a short rationale).
- For routed modules, every guarded call site must show the resolution seam inside a joined
  7-line window (the load line plus six preceding lines): either the seam wraps the call, or
  a `path =`/`cb_path =` assignment from the seam appears in that window.
- The tree-wide scan skips tabled modules and lines that start a definition, comment, import,
  or docstring; it fails on any other line that matches the guarded call patterns.
- Module keys in the exclusion table can carry a `#function` suffix; the scan's covered set
  splits on `#`, so the suffix documents the reason while the whole module is covered.

## Decision evidence

- The failing scan message named the new consumer module and the matched line, which made the
  classification mechanical: the module was absent from both tables.
- The consumer's deployment-facing entry point resolved the resource through the shared seam;
  only an internal cache helper read the caller-resolved path.
- Re-resolving inside the reading helper would break a cache test that injects arbitrary
  paths (tmp-directory files) and monkeypatches only the loader — the approved design's
  contract. This is the concrete reason exclusion beat restructuring.
- The fix was a five-line table registration with an at-site comment; no production code
  changed.

## Verification record

- Guard suite after the registration: 19 passed locally in under a second.
- Focused consumer suites after the registration: 124 passed, and 3 passed (cache and route
  tests).
- Project CI at the fixed head: all required checks green; the change merged the same day.
- The registration commit was the only delta between the failing head and the merged head,
  so the guard suite is the decisive evidence.

## Wrapped seam-call false positive (2026-12-24)

### Observed guard shape

- The tree-wide scan uses a regex with optional whitespace before a negative lookahead. It
  scans modules outside the routed and exclusion tables.
- Routed modules use a joined 7-line window (the load line plus six preceding lines). The
  window accepts a seam call that wraps the load or a `path =` assignment from the seam.

### Failure mode

- A change added a keyword argument to existing guarded calls and wrapped them over lines.
  The calls still passed the seam call as their first argument. The tree-wide scan matched
  them anyway because `\s*` can match zero characters before a newline. The negative lookahead
  then sees the newline instead of the seam call.
- One module was absent from both tables. A dead seam probe restored by conflict resolution
  was in the same position. The target branch had already removed that probe.
- In a routed module, an early `if path is None: return ...` pushed the
  `path = seam(...)` assignment above the 7-line window.
- An early path check must narrow the optional type and keep the seam assignment inside the
  window. Put the assignment directly before `if path is None: raise ...`, then load the path
  inside the `try` block.

### Reproduction

```python
import re

call = re.compile(r"load\(\s*(?!seam\()")
fixed = re.compile(r"load\(\s*(?!\s*seam\()")
wrapped = "load(\n    seam('path'),\n    tolerant=True,\n)"
true_bypass = "load(raw_path, tolerant=True)"

assert call.search(wrapped)
assert not fixed.search(wrapped)
assert fixed.search(true_bypass)
```

Observed results: the old pattern matched `wrapped` and `true_bypass`, and rejected the inline
seam call. The fixed pattern rejected `wrapped` and the inline seam call, and matched
`true_bypass`.

### Resolution and verification

- Live deployment-facing consumers were registered in the routed table with a one-line reason.
- The dead probe was removed instead of registered.
- The routed module kept its seam assignment directly before the optional-path check and loaded
  the path inside the `try` block.
- Verification: focused guard and recipe suites passed (251 tests); a broader affected-suite
  run passed (403 tests); the generated command-reference check, `ruff check`,
  `ruff format --check`, and `ty check` passed. All required CI checks passed at the fixed
  head, and the change merged.
