---
name: pre-activation-installed-asset-proof
description: "Prove that a newly installed package can resolve required runtime assets before its activation pointer exists. Use when: (1) publication verifies an installed package before selection, (2) a projection or byte scan excludes data that a shipped command reads, (3) a normal command proof needs activation or live service state, or (4) empty installed discovery passes source-tree tests."
category: testing
date: 2026-12-22
version: "1.0.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-ci
tags:
  - package-data
  - pre-activation
  - installed-artifact
  - publication-verification
  - exact-path-guard
  - isolated-proof
  - wheel-projection
  - proof-nonvacuity
---

# Pre-Activation Installed Asset Proof

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Prove that an installed package resolves required runtime data before publication selects it, while a strict path guard still protects all other files. |
| **Outcome** | Successful in a publication-verification change. Focused tests, a real projected-artifact proof, static checks, and required CI checks passed. |
| **Verification** | `verified-ci` for the source change; the proof executed against the extracted projected package and asserted source, installed path, and raw bytes. |

A package can pass source-tree tests and fail after installation when a packaging
projection removes data that a later feature reads. A second failure often follows:
the installer's integrity scan rejects the restored data because the data contains
external paths. The repair must retain the data, narrow the guard to an exact
installed path and file type, and prove the installed resolver actually reads it.

## When to Use

- An installed command reports an empty data set while the source checkout works.
- A package projection removes or rewrites package data after the build.
- A publication check runs before an activation pointer, selector, or service
  snapshot exists.
- A byte or denylist scan rejects paths that legitimate runtime data must carry.
- A proof runs the normal command-line wrapper and fails from missing deployment
  state instead of proving package content.
- A verifier succeeds without proving which source, path, or bytes supplied the
  result.

## Verified Workflow

### Quick Reference

```python
# Run with the installed interpreter in isolated mode and an empty config root.
selected = resolve_installed_asset(model, config_root=empty_config_root)
assert selected.source == "package"
assert selected.path.resolve() == expected_installed_path.resolve()
assert selected.text == expected_installed_path.read_bytes().decode("utf-8")
```

Use this proof during publication **before** selection or activation. Require at
least one valid installed asset so an empty selection cannot pass.

### Suggested Approach

1. **Trace empty discovery back through the packaging projection.** Start at the
   installed reader and follow its configured package path. Compare the source
   tree, full distribution, and projected or public distribution. When one stage
   removes the directory, treat data read by a shipped command as runtime package
   data. Do not redirect the reader to a nearby policy-data directory with a
   different schema or purpose.

2. **Retain the asset and its integrity records.** Remove the exclusion from the
   projection. Keep byte equality and every manifest or `RECORD` digest and size.
   Keep tolerance for old installed versions that lack the directory, but make a
   new publication refuse a missing required seed or asset set.

3. **Narrow any conflicting path guard by exact location and type.** If external
   path values are valid only in declared data files, permit them only when the
   installed relative path has the exact parent, allowed suffix, and valid direct
   filename grammar. Do not exempt an entire directory prefix, a sibling name, or
   arbitrary content. Apply the same predicate to scanning and proof selection.
   Keep negative tests for ordinary code, nested files, wrong suffixes, and a
   sibling directory with the same prefix.

4. **Prove package resolution without activation state.** Invoke the installed
   interpreter directly against the installed package's core resolver or loader.
   Supply a newly created empty configuration or state root. Do not invoke a
   normal command wrapper that reads an activation pointer, service snapshot, or
   deployment context before it reaches the packaged reader. Production proof
   selection can use the sorted-first valid asset; use a named representative in
   a focused fixture and in release validation so production does not depend on a
   mutable catalog.

5. **Assert provenance, path, and bytes, not only exit status.** Assert that the
   result source is the package, its resolved path equals the expected installed
   path below the package prefix, and its content equals the installed raw bytes.
   Decode raw bytes explicitly when text must equal file bytes; avoid helpers that
   normalize line endings. A failed assertion must exit nonzero. Discarded output
   is sufficient only when the proof process fails on assertion and the caller
   preserves that failure.

6. **Execute the real projected artifact.** Unit tests that mock subprocess calls
   can check arguments but not the proof assertions. Build the distribution,
   project it, verify the asset and integrity row, extract or install it, and run
   the proof against that extracted package. Add a fresh-publication test where
   the activation pointer is absent before and after verification.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ----------------- |
| Redirected lookup to an unrelated sibling data directory | Pointed recipe or feature lookup at another packaged directory | That directory held policy data with a different schema and still produced an empty model set | Identify the reader's real package path and retain that data; do not substitute a similar directory |
| Removed the projection exclusion without changing the guard | Restored all data files to the projected package | Publication failed because the strict byte scan rejected external paths required by the data | Retain the data and narrow the guard by exact installed path, suffix, and filename |
| Ran the normal installed CLI before selection | Used the shipped command from the installed launcher as the pre-selection proof | The wrapper required an activation pointer, gateway snapshot, and registered context, so the first publication failed before reading package data | Call the installed core resolver with an isolated empty configuration root |
| Checked only exit status and discarded output | Treated a zero exit as proof of packaged data | A result from another configuration source or fallback could pass without reading the installed asset | Assert source, exact installed path, and raw byte equality inside the installed proof |
| Exempted a directory prefix or all files in the directory | Allowed external path bytes anywhere below the data directory | Ordinary code, nested files, wrong suffixes, and sibling paths bypassed the guard | Require the exact parent, direct child grammar, and suffix; prove every look-alike still fails |
| Relied on source-tree fixtures and mocked subprocess tests | Tested assets in the checkout and asserted proof command arguments only | The projector omitted the asset from the real wheel, and mocked calls never executed the proof assertions | Run the proof against the real extracted projected artifact and include a fresh unselected publication test |

## Results & Parameters

### Configuration

```python
from pathlib import PurePosixPath
import re

ASSET_PARENT = PurePosixPath(
    "python/lib/python3.12/site-packages/<package>/data/<assets>"
)
ASSET_NAME = re.compile(r"[A-Za-z0-9][A-Za-z0-9._-]*")


def is_declared_asset(relative_path):
    path = PurePosixPath(relative_path.as_posix())
    return (
        path.parent == ASSET_PARENT
        and path.suffix == ".yaml"
        and ASSET_NAME.fullmatch(path.stem) is not None
    )


assets = sorted(
    path for path in installed_assets if is_declared_asset(path.relative_to(installed))
)
if not assets:
    raise PermissionError("installed package has no required assets")
```

Use the installed interpreter in isolated mode:

```text
<installed-root>/python/bin/python3.12 -I -B -c <proof-program> <asset-name> <expected-path>
```

### Expected Output

- Projection retains every declared data file and matching integrity rows.
- The strict scan accepts administrative or external paths only in direct files
  at the declared installed data path.
- The scan rejects those bytes in code, scripts, nested files, wrong suffixes,
  and sibling directories.
- Pre-selection proof succeeds without an activation pointer or live service
  record and asserts package source, installed path, and exact bytes.
- A missing or empty installed asset set fails before any execution proof runs.
- The activation pointer remains absent before and after verification.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Internal service package | Publication projection and pre-selection installed verifier | Focused suites, static checks, real projected-wheel proof, and required CI checks passed. Supporting detail is in [notes.md](./pre-activation-installed-asset-proof.notes.md). |

## References

- [Source-package asset contract mirroring](testing-source-package-asset-contract-mirroring.md)
- [Python packaging and editable installs](python-packaging-pyproject-editable-install.md)
- [Local wheel install content tests](testing-local-wheel-install-content-test.md)
- [Verify an artifact is consumed before guarding it](ci-gate-verify-artifact-is-consumed-before-guarding.md)
