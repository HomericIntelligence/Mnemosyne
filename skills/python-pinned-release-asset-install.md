---
name: python-pinned-release-asset-install
description: "Install an exact Python release version from the configured index with a compatible interpreter, or from authoritative release assets when the index truly lacks that version or the bare package name is ambiguous. Use when a pinned install must come from a verified wheel, when the import name differs from the distribution name, when an index listing hides a release whose requires-python excludes the running interpreter, or when a publisher attestation cannot be checked through the forge API."
category: tooling
date: 2026-12-29
version: "1.2.0"
user-invocable: false
tags:
  - python-install
  - pinned-version
  - release-asset
  - wheel
  - attestation
  - requires-python
  - extras
  - version-verification
  - uv-tool
  - interpreter-selection
---

# Pinned Python Release Install From Authoritative Assets

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-11-23 |
| **Objective** | Install the exact requested release of a Python distribution and prove the source, the version, and the runtime surface. |
| **Outcome** | Successful in one local session; the pinned wheel was installed in an isolated environment and verified. CI consumption is pending. |

An exact-version request is not a newest-version request. The configured index
can omit the requested version, and a short package name can belong to an
unrelated distribution. Treat the project's own install documentation and its
official release assets as the source of truth.

## When to Use

Use this skill when one or more of these conditions applies:

- A user requests an exact release version that the configured package index does not list.
- The distribution name differs from the import name, or a search for the short name finds an unrelated distribution.
- A resolver listing of the configured index omits the requested version or reports a lower newest version because the running interpreter is outside a candidate release's `requires-python` range.
- A release wheel ships with a publisher attestation that the forge attestation API cannot verify.
- The default interpreter on the host does not satisfy the distribution's `requires-python` range.

Do not use this skill to choose a newer version or to consolidate copies across
environments. For that intent, use
[python-multi-env-install-consolidation](python-multi-env-install-consolidation.md).

## Verified Workflow

### Quick Reference

```bash
DIST="distribution-name-from-project-docs"; VERSION="X.Y.Z"; PKG="import-name"

# 1. Confirm the exact tag and its release assets from the official release.
forge release view "v${VERSION}" --repo OWNER/REPO --json assets

# 1a. When an index listing omits VERSION, check the release metadata before a
#     release-asset fallback. A listing from an incompatible interpreter hides
#     releases whose requires-python excludes that interpreter.
curl -fsSL "https://pypi.org/pypi/${DIST}/json" | python3 -c "import json, sys; \
  d = json.load(sys.stdin); print(d['info']['version'], \
  [f['filename'] for f in d['releases'].get(sys.argv[1], [])])" "${VERSION}"

# 2. If VERSION exists, install it from the index with a compatible
#    interpreter. A CLI-only tool can use a uv tool isolate (extras inline):
uv tool install --python COMPATIBLE_VERSION "${DIST}[EXTRA]==${VERSION}"

# 3. Otherwise, create an isolated venv with a compatible interpreter and
#    download the wheel and its attestation from that exact release.
uv venv --python COMPATIBLE_VERSION ./venv
forge release download "v${VERSION}" --repo OWNER/REPO \
  -p "*${VERSION}-py3-none-any.whl" -p "*.attestation"

# 4. Verify the wheel digest against the attestation subject digest. The
#    attestation is a sigstore bundle: decode the base64 statement at
#    envelope.statement, then compare subject[].digest.sha256.
ATTEST="wheel-${VERSION}-py3-none-any.whl.publish.attestation"
python3 -c "import base64, json, sys; b = json.load(open(sys.argv[1])); \
  s = json.loads(base64.b64decode(b['envelope']['statement'])); \
  print(s['subject'][0]['digest']['sha256'])" "$ATTEST"
sha256sum "wheel-${VERSION}-py3-none-any.whl"

# 5. Install with the required extras from the local wheel path.
uv pip install --python ./venv/bin/python "./wheel-${VERSION}-py3-none-any.whl[EXTRA]"

# 6. Verify the exact version and one real command. For a uv tool isolate, use
#    "$(uv tool dir)/DIST/bin/python" and "$(uv tool dir)/DIST/bin/console-script".
./venv/bin/python -c "import ${PKG}, importlib.metadata as m; \
  print(${PKG}.__version__, m.version('${DIST}'))"
./venv/bin/console-script --help
```

Replace `forge`, `OWNER/REPO`, `DIST`, `PKG`, `VERSION`, `EXTRA`, and the script
name with values from the project's own documentation.

### Suggested Approach

1. **Resolve identity from project-authored material.** Read the distribution
   name, import name, and install command from the project's own install
   documentation. An index lookup by the short name can return an unrelated
   distribution whose versions look plausible. Compare the index result with
   the requested version before any install.
2. **Check availability before you select the source.** Read the release
   metadata from the index JSON API: `info.version`, the files in
   `releases[VERSION]`, and each file's `requires-python`. A resolver listing
   run under an interpreter outside a release's `requires-python` range hides
   that release. It can then report an older newest version and omit the
   requested version, although the index has it. A verbose resolver run shows
   the skipped links with a message such as `Link requires a different Python`.
   Do not start a release-asset fallback until the metadata shows that the
   version is absent from the index.
3. **Select the source and install form.** When the version exists and only
   the host default interpreter is outside its `requires-python` range, use a
   compatible interpreter and install from the index. For a CLI-only tool,
   `uv tool install --python COMPATIBLE_VERSION 'DIST[EXTRA]==VERSION'` selects
   or downloads a managed interpreter and installs the console scripts in one
   isolate. For a library environment, create a dedicated venv
   (`uv venv --python COMPATIBLE_VERSION ./venv`). When the index truly omits
   the version, use the wheel attached to the exact release tag. Do not
   substitute a branch tip, a local source checkout, or a nearby version. If no
   asset matches the tag, report the limit and ask for direction before a
   source build.
4. **Bind the environment to the project constraint.** Read `requires-python`
   from the project metadata. When the host default interpreter is outside
   that range, select a compatible interpreter for both the listing and the
   install. `uv venv --python` and `uv tool install --python` select an installed
   compatible interpreter or download a managed one. Do not change a shared
   environment to satisfy one install request.
5. **Verify provenance at the download boundary.** For the release-asset path,
   compute the wheel SHA-256 and compare it with the digest in the attestation
   statement subject. A
   publish-attestation asset is a sigstore bundle with top-level keys
   `version`, `verification_material`, and `envelope`. It has no top-level
   `subject` key and no `envelope.payload` key. The in-toto statement is
   base64-encoded JSON at `envelope.statement`; read the subject digest from
   the decoded statement. When
   the forge attestation API returns 404 for a publisher attestation, report
   that signature verification is unverified and keep the digest comparison.
   A 404 of this kind is a verification limit, not a tampering finding. Do not
   claim a verified signature from a digest match alone.
6. **Carry the extras into the install.** Quote the local wheel path with its
   extras so the shell does not expand the brackets. Omitting an extra can
   install the right version and still leave a console script unusable. When
   you use `uv tool install`, put the extras inside the quoted requirement
   (`'DIST[EXTRA]==VERSION'`); the `tool install` subcommand in uv 0.13.x does
   not accept `--all-extras`.
7. **Verify closure.** Require the import version and the installed metadata
   version to equal the requested version exactly; a shared prefix is not a
   match. Run one real console-script smoke command. A successful import alone
   does not prove the product surface is usable. For a uv tool isolate, use the
   isolate's interpreter and bin directory.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | Look up the requested package by its short name on the configured index. | The short name belonged to an unrelated distribution, and the index did not list the requested version. | Confirm the distribution name from project-authored documentation and compare available versions before installation. |
| 2 | Rely on the configured index for the pinned release. | The index did not list the requested version. | Confirm absence from the release metadata. When the index truly lacks the version, use the wheel from the exact official release tag. |
| 3 | Check the release attestation through the forge attestation API. | The API returned 404 for a publisher attestation that was shipped as a release asset. | Compare the wheel digest with the attestation subject digest and report signature verification as unverified. |
| 4 | Read the subject digest from `envelope['payload']`, and scan the attestation for a top-level `subject` key. | The DSSE bundle carries the statement base64-encoded at `envelope.statement`; it has neither a `payload` key nor a top-level `subject` key. | Decode `envelope.statement`, then read `subject[].digest.sha256` from the decoded statement. |
| 5 | List the requested release with the configured index under the host default interpreter. | The interpreter was outside the release's `requires-python` range. The listing reported an older newest release and omitted the requested version; verbose output showed `Link requires a different Python`. The release existed on the index and installed normally with a compatible interpreter. | Read the release metadata from the index JSON API before you conclude that the index lacks the version. Select a compatible interpreter for the listing and the install. |
| 6 | Pass `--all-extras` to `uv tool install`. | uv 0.13.x rejected the option as an unexpected argument. | Put the extras in the quoted requirement string: `uv tool install --python X.Y 'DIST[all]==VERSION'`. |

## Results & Parameters

### Configuration

```yaml
source_selection:
  identity: "distribution and import names from project install documentation"
  release: "exact tag that matches the requested version"
availability:
  metadata: "index JSON API info.version, releases[].requires_python, and release files"
  filter_limit: "a resolver listing hides releases whose requires-python excludes the running interpreter"
  decision: "install from the index with a compatible interpreter when the version exists; use release assets only when the index truly lacks the version"
environment:
  interpreter: "compatible with requires-python from project metadata"
  isolation: "uv tool isolate for a CLI-only tool; dedicated virtual environment for a library"
provenance:
  wheel_digest: "sha256 of the downloaded wheel"
  attestation_subject: "subject[].digest.sha256 inside the base64 statement at envelope.statement"
  forge_api_result: "a 404 for a publisher attestation is a verification limit"
install:
  index_form: "uv tool install --python COMPATIBLE_VERSION 'DIST[EXTRA]==VERSION'"
  release_asset_form: "local wheel path with required extras, quoted"
verification:
  version: "import version and installed metadata version equal the request exactly"
  runtime: "one console-script --help or --version run exits zero"
```

### Expected Output

- The wheel digest equals the attestation subject digest.
- The import version and the installed metadata version both equal the requested version.
- A required console script runs and exits zero.
- An index install with a compatible interpreter shows the exact version and a working command surface without a release-asset download.
- Any unverifiable signature check is reported as a limit, not as success.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Public open-source Python distribution with an organization-prefixed name | Developer workstation, pinned release install | One local session produced the workflow; see [notes](python-pinned-release-asset-install.notes.md). |
| Public open-source Python distribution with an organization-prefixed name | Developer workstation, pinned release install with the host default interpreter outside `requires-python` | The configured index listing hid the requested release because the running interpreter was outside its `requires-python` range; a uv tool isolate with a compatible interpreter installed the exact release from the index; see [notes](python-pinned-release-asset-install.notes.md). |

## References

- [pip install documentation](https://pip.pypa.io/en/stable/cli/pip_install/)
- [uv documentation](https://docs.astral.sh/uv/)
- [PyPI attestations](https://docs.pypi.org/attestations/)
- [in-toto attestation framework](https://in-toto.io/attestation/)
- Related: [python-multi-env-install-consolidation](python-multi-env-install-consolidation.md)
- Related: [release-version-verification-tag-wheel-exact-match](release-version-verification-tag-wheel-exact-match.md)
