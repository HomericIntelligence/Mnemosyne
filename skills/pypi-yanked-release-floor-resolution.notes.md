# Notes: pypi-yanked-release-floor-resolution

Supporting evidence for the main entry. Generalized; no internal identifiers.

## Source context

An issue-plan review checked a plan that added a pytest plugin as a dev dependency with a
`>=` floor and cited the next release as context. The review verified the plan claims
against the public package index and the resolved distribution before it selected the
verdict.

## Public index facts observed on 2026-12-29

- `pytest-timeout` 2.5.0: published 2026-08-16, yanked 2026-08-17 with reason
  "accidental breaking change (probably)".
- `pytest-timeout` 2.4.0: published 2025-05-05, Python requirement `>=3.7`.
- `pytest-timeout` 2.4.0 wheel:
  `https://files.pythonhosted.org/packages/fa/b6/3127540ecdf1464a00e5a01ee60a1b09175f6913f0644ac748494d9c4b21/pytest_timeout-2.4.0-py3-none-any.whl`
  with sha256
  `c42667e5cdadb151aeb5b26d114aff6bdf5a907f176a007a30b940d3d865b5c2`.
  The downloaded file hash matched the index record.
- The PyPI project page release history lists 2.5.0 with the "Yanked" marker and the yank
  reason. The release is not deleted.

## Resolution effect

The plan floor was `pytest-timeout>=2.4`. Because 2.5.0 is yanked, a fresh resolution
under the floor selects 2.4.0. The rationale sentence that described 2.5.0 as a live
release with a newer Python requirement was stale context. The constraint and the resolved
version stayed valid, so the review recorded one FYI finding and no required finding.

## Plugin source facts verified from the 2.4.0 wheel

- `pytest_timeout.py` line 26-30: `HAVE_SIGALRM = hasattr(signal, "SIGALRM")`;
  `DEFAULT_METHOD = "signal"` when available, otherwise `"thread"`.
- `pytest_timeout.py` `pytest_configure` adds the `timeout` marker with
  `config.addinivalue_line`, so `--strict-markers` accepts the mark.
- The plugin sets no timeout without explicit configuration (PyPI README and source).

## Verification commands used

```bash
# Index release history and yank flag
# Public project page: https://pypi.org/project/pytest-timeout/#history
# Or the JSON API:
curl -sS https://pypi.org/pypi/pytest-timeout/json | python3 -c '
import json, sys
d = json.load(sys.stdin)
for v, files in d["releases"].items():
    print(v, [(f.get("yanked"), f.get("yanked_reason")) for f in files])
'

# Resolved artifact check
curl -sSLo pytest_timeout-2.4.0-py3-none-any.whl <wheel-url>
sha256sum pytest_timeout-2.4.0-py3-none-any.whl
python3 -c 'import zipfile; print(zipfile.ZipFile("pytest_timeout-2.4.0-py3-none-any.whl").read("pytest_timeout.py").decode())'
```

## Disposition boundary

- The stale rationale alone did not justify a NO-GO. The finding named the exact yank
  fact and kept the constraint and schedule as correct.
- A blocking finding applies when the floor itself is wrong: for example, the resolved
  non-yanked version lacks a required feature or a required Python requirement, or the
  lock still pins the yanked version.
