---
name: pypi-yanked-release-floor-resolution
description: "Treat a yanked package release as absent from fresh resolution when you review or set a dependency version floor. Use when (1) a plan or review rationale cites a newer release of a Python dependency as context for a >= floor, (2) a package index shows that a release was yanked after its publication date, or (3) you must decide whether a stale cited version is a blocking finding or a non-blocking correction."
category: ci-cd
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - dependencies
  - version-floor
  - yanked-release
  - pypi
  - resolve
  - uv
  - pip
  - wheel-verification
  - review-disposition
---

# Yanked Release Is Excluded From Version-Floor Resolution

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a dependency version floor and its cited newer release are valid when the package index yanked the cited release. |
| **Outcome** | Operational. A plan review checked the release history, found the cited newer release was yanked, confirmed the floor resolves to the last non-yanked release, and recorded the stale rationale as a non-blocking finding. |

A plan can cite a newer release, its Python requirement, or its behavior as context for a
version floor. A release can be yanked one day after publication. A fresh resolution then
never selects that release under a range specifier. The constraint can stay correct while
the rationale sentence is stale.

## When to Use

- A plan or review rationale cites a newer release of a Python dependency to justify a
  `>=` floor.
- You must state which version a `>=` floor resolves to in a fresh lock.
- You must classify a stale cited release: blocking finding or non-blocking correction.
- A dependency is a pytest plugin, and collection or runtime behavior depends on a marker
  or a default method that the rationale attributes to the cited version.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the yanked flag for every cited release from the index metadata
curl -sS https://pypi.org/pypi/<distribution>/json | python3 -c '
import json, sys
d = json.load(sys.stdin)
for version, files in d["releases"].items():
    print(version, [f.get("yanked") for f in files])
'

# 2. Resolve the floor in a fresh lock and read the selected version
uv lock
grep -A1 '^name = "<distribution>"$' uv.lock

# 3. When behavior matters, verify the resolved artifact, not prose
curl -sSLo <wheel>.whl <release-file-url>
sha256sum <wheel>.whl   # compare with the index record for that file
python3 -c 'import zipfile, sys; z = zipfile.ZipFile(sys.argv[1]); print(z.read("<module>.py").decode())' <wheel>.whl
```

### Suggested Approach

1. **Separate the constraint from the rationale.** The constraint (`>=X.Y`) and the lock
   result are one claim. A sentence that cites a newer release is a second claim. Test each
   claim separately. A correct constraint with a stale rationale takes a non-blocking
   finding, not a NO-GO.
2. **Check every cited version at the package index.** Read the release history or the
   per-file `yanked` metadata from the index JSON API. A yanked release stays in the
   history with its yank date and reason; it is not deleted.
3. **Treat a yanked release as absent from fresh resolution.** pip and uv skip yanked
   releases under range specifiers unless a lock or exact pin already names that version
   (PEP 592). A floor `>=X.Y` selects the highest non-yanked release that satisfies it.
   When each newer release is yanked, resolution selects `X.Y` itself.
4. **Re-derive the runtime claim from the resolved version.** If the rationale used the
   cited release to argue compatibility with the project's Python version or features,
   test the version that resolution selects. Do not transfer the cited release's metadata
   to the resolved version.
5. **Verify behavior claims from the distributed artifact of the resolved version.** When
   the rationale cites plugin behavior, for example the default timeout method or marker
   registration for `--strict-markers`, fetch the wheel or source distribution for the
   resolved version, match its hash to the index record, and read the source constant and
   registration call. Do not rely on memory or on documentation for a newer version.
6. **Record the disposition with evidence.** State the cited version, its yank status and
   date, the version the fresh lock selects, and the consequence for the constraint. Keep
   a stale rationale as an FYI or nit finding when the constraint and lock are correct.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Accept the cited newer release at face value | The rationale named the next release and its Python requirement as context for the floor | The index had yanked that release the day after publication, so a fresh resolution never selects it | Read the release history and the yank flag before you rely on or criticize a cited version |
| Raise a blocking finding because the cited release cannot resolve | The review treated the floor as unsound because the cited newer release was yanked | The floor and lock resolved to the last non-yanked release, which still matched the project Python requirement | Separate the constraint from its rationale; a stale rationale is non-blocking when the constraint and lock are correct |
| Predict resolution from the newest release date | Expected a fresh lock to select the newest release near the floor | Fresh resolution skips yanked releases and stopped at the highest non-yanked release | Read the resolved version from a fresh lock instead of predicting it from release dates |
| Trust plugin behavior from prose | Planned strict-marker acceptance and default timeout behavior from documentation memory | Collection success and signal behavior come from constants and registration calls in the plugin source of the resolved version | Fetch the resolved wheel, match its hash to the index record, and read the source constant and marker registration |

## Results & Parameters

- **Yank semantics:** PEP 592. Yanked releases are excluded from fresh resolution under
  range specifiers. They remain reachable only when a lock file or an exact pin names that
  version.
- **Floor resolution rule:** `>=X.Y` selects the highest non-yanked release that satisfies
  the constraint. When all newer releases are yanked, it selects `X.Y`.
- **Artifact check:** the `sha256` of the downloaded wheel must equal the index record for
  that release file before you trust constants read from its source.
- **Evidence to record:** cited version, yank status and date, resolved version from the
  lock, artifact hash, and the source constant or registration call that settles a
  behavior claim.
- **Review disposition:** stale rationale plus correct constraint and lock is an FYI or
  nit finding. A wrong constraint, a wrong lock, or an unresolved runtime requirement is a
  required finding.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python project | Issue-plan review of a dev-dependency floor | Cited newer plugin release was yanked; fresh lock selected the floor version; plugin default method and marker registration verified from the wheel source. See [notes](pypi-yanked-release-floor-resolution.notes.md). |

## References

- [PEP 592 — Yanking](https://peps.python.org/pep-0592/)
- [PyPI JSON API](https://docs.pypi.org/api/json/)
- [dependency-floor-near-tested-version](dependency-floor-near-tested-version.md)
- [uv-lock-stale-after-constraint-regenerate-verify-marker](uv-lock-stale-after-constraint-regenerate-verify-marker.md)
- [pip-pypi-metadata-floor-conflicts](pip-pypi-metadata-floor-conflicts.md)
