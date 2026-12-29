# Notes: Address-Review Pre-Existing / Unrelated Local Gate Failure

Supporting evidence for `address-review-preexisting-unrelated-precommit-failure.md`.
No hostnames, internal paths, or tokens appear in this file; substitute site values.

## Zero-mutation archive-baseline evidence (v1.6.0)

Context: a checkout on a shared-storage cluster host. A staged change set waited in the
index (a commit attempt had been interrupted mid-hook), and the repository's commit hook
ran a shared fast-test selection of about 12 minutes. The hook failed on files the diff
never touched.

### Commands

```bash
# 1. Extract the pristine base revision without touching the repo tree or index
mkdir -p <scratch>/baseline
git -C <repo> archive <base-sha> | tar -x -C <scratch>/baseline

# 2. First attempt failed at build: an archive has no .git, so the VCS-based
#    packaging version resolver (hatch-vcs / setuptools-scm) raised LookupError.
#    Environment-only fix: pretend the base revision's tag.
cd <scratch>/baseline
SETUPTOOLS_SCM_PRETEND_VERSION=<tag-at-base> \
  uv run --locked pytest <the failing files> --override-ini="addopts=" -q --strict-markers
```

Find the tag with `git describe --tags --abbrev=0 <base-sha>`.

### Observed comparison (same host, same day)

| Side | Command | Result |
| ---- | ------- | ------ |
| Working head (in-flight change) | shared fast-test hook selection | 3876 passed, 6 skipped, 38 failed, 26 errors |
| Pristine base (archive copy) | the three failing files only | 63 passed, 38 failed, 26 errors |

Same failing node IDs, same counts, same signature classes on both sides: the failure
set pre-existed the change. The archive copy got its own dependency environment on the
first `uv run --locked` (one-time install from the lockfile).

### Host-debt signature classes (all absent from the change diff)

| Count | Signature | Cause |
| ----- | --------- | ----- |
| 41 | `runtime_attachment_program_untrusted` | The interpreter file presents mode 0775 (group-write) on the shared filesystem; the trust check rejects group/world-writable process images |
| 22 | `invalid_worker_journal_lock` | Lock/state files are created 0664 under umask 0002 and trip the same trust check |
| 1 | integration readiness assertion bound to `[::1]` | The host has no IPv6 loopback |

Diagnostics used: `stat -c '%a' "$(readlink -f "$(command -v python3)")"` for the
interpreter mode; `stat -c '%a'` on each lock/state path named in a failure; `ip -6 addr
show lo`; `umask`.

### Changed-files verification on the same head (must still pass)

- The 5 new/affected focused tests passed.
- The two affected test files: 418 passed, 6 skipped, 0 failed (424 collected).
- `ruff check`, `ruff format --check`, and `mypy` over the repository: exit 0.

### Policy note

The recorded session predates the current no-bypass policy. Under the current policy
the classification evidence is the deliverable: on a host where the hook cannot pass,
stop and report the exact command and block, or use a supported host path where the
hook passes. Do not bypass the hook.

## Stash-verify vs archive baseline (decision aid)

| Situation | Prefer |
| --------- | ------ |
| Short single-hook failure, clean single-file change | stash-verify (`git stash push <file>`; re-run hook; `git stash pop`) |
| Hook pass takes many minutes and the tree holds staged or fragile state | archive baseline (zero mutation; reusable evidence copy) |
| You need the baseline to outlive the session as an on-disk artifact | archive baseline |
| Build/tooling needs a git repository for version resolution | archive baseline plus `SETUPTOOLS_SCM_PRETEND_VERSION` |
