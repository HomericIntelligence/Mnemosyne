# Notes: Shared-Host Test Environment Pinning and Failure Baseline

Supporting evidence for `testing-shared-host-env-pinning-and-baseline.md`. Host paths,
usernames, and job identifiers are omitted; substitute site values.

## Host facts (probed 2026-10-08)

| Probe | Result |
| ----- | ------ |
| Login-shell `umask` on the shared compute/login host | `0002` (group-write on created trees) |
| Site scratch filesystem under the default job/local `TMPDIR` | `listxattr`/`setxattr` unsupported → `OSError: [Errno 95]` in ACL-checking tests |
| `/tmp` on the same host | xattrs supported |
| Repository tool binaries (`pre-commit`, linters) location | Repository virtual environment only; not on the login PATH |
| `uv run`-style one-shot opener | Rebuilds the execution `PATH`; results diverge from direct runs that reuse an exported `PATH` |

## Measured effect of the pin

| Run context | Environment | Result |
| ----------- | ----------- | ------ |
| Branch suite, login defaults | umask `0002`, scratch `TMPDIR` | 15 failures in permission/ACL-sensitive tests |
| Branch suite, pinned | umask `022`, `TMPDIR=/tmp`, repo env `PATH` | 59/59 passed; 61/61 after the final commit |
| Clean-HEAD baseline, pinned, same subset | same | Baseline failures reproduced and counted; the change's delta was zero environment failures |
| Hosted PR checks | — | Green throughout |

Two independent parallel sessions on the same host produced the same phantom set and the
same recovery, confirming environment causation rather than a code defect or a flaky suite.

## Skew observed between tool contexts

- A one-shot opener reported a green suite while direct runs in the exported-`PATH` shell were
  still red, and collected-set sizes differed (truncated versus full collection). Aligning
  `PATH` and the run directory made the contexts agree.
- Plain `git commit` from an unactivated login shell aborted inside the hook with a
  tool-resolution error; `PATH="$PWD/.venv/bin:$PATH" git commit ...` succeeded with hooks
  running.

## Second host measurement (2026-10-13)

Same class, second site, reached through a commit gate rather than a manual suite run.

| Probe | Result |
| ----- | ------ |
| Filesystem type under the default work root | `fuseblk` |
| `umask` | `0002` |
| Mode of a fresh file, `umask 0002` | `664` — group-write set |
| Mode of a fresh file, `umask 0022` | `644` — clear |
| Mode of a fresh file, `umask 0077` | `600` — clear |
| Mode of the resolved interpreter | `775` — group-write set on a pre-existing file |

The first table resolves a question the pin set alone could not. A FUSE work root
**honours the umask**; it does not force the group-write bit. Two independent
verification runs disagreed on this — one measured the lock failures clearing under
`umask 0022`, the other measured a fresh file as group-writable under the default
umask. A direct three-way probe settled it in favour of the first reading.

Measure the mechanism instead of inheriting either claim. Three `stat` calls under
different umasks cost less than one full-suite retry.

## The two blockers, separated

| Blocker | Created by | Cleared by `umask 022` |
| --- | --- | --- |
| Writer-lock files rejected for group-write | The process umask, at creation time | Yes |
| Attachment-program rejected for group-write | An existing file's mode on disk | No |

22 failures in the first class, 15 failures and 26 errors in the second. Only the
first is a pin problem. Reporting them as one "umask" cause sends the next reader
after a fix that cannot work.

## Gate observations

- Two unrelated changes on two branches were blocked by the same required hook in the
  same session. Neither touched a module in the failing files. The hook runs the suite,
  so one host-environment class blocked all commits.
- The lock class is what a test-only repair addresses, and a pre-commit hook evaluates
  the **working tree**. A staged test repair therefore unblocks its own gate even while
  the committed tree is still red. The apparent deadlock is not one.
- Hook runtimes degraded across attempts: the first took minutes, later attempts took
  far longer because concurrent suites from several sessions had saturated the host.
  Nothing about the gate changed between those attempts.

In a repository with concurrent sessions, `git stash` entries live in one repo-global
namespace shared by every worktree. A `stash pop` after a failed push applied another
session's stash (`stash@{0}` authored hours earlier on a different branch), and clean-merge
files landed silently in the worktree. A detached worktree from verified `origin/main`
(`git worktree add --detach <path> origin/main`) carries no such coupling and gives a
citable baseline commit for the PR record.

## Third host measurement: cross-checkout environment identity (2026-10-14)

Two checkouts of one repository, one host, one commit, minutes apart. The guard suite passed
in one checkout and failed in the other.

| Checkout | Base interpreter | Mode |
| --------- | ---------------- | ---- |
| Primary environment | Tool-managed interpreter | `755` |
| Worktree environment | System interpreter found first on the search path | `775` |

The worktree environment did not exist at the start of the session. The tool created it and
selected its base interpreter from the first entry on the search path. The primary
environment had been created earlier against a different interpreter. No pin explains this,
because the differing object is a pre-existing file on disk, not a created tree.

| Run | Base mode | Result |
| --- | --------- | ------ |
| Guard suite, primary checkout | `755` | passed |
| Guard suite, same file, worktree checkout | `775` | failed: the attachment program was rejected as untrusted |
| First bisect half, worktree checkout | `775` | reproduced |
| Second bisect half, worktree checkout | `775` | reproduced |
| Guard suite, worktree after rebuild against the `755` base | `755` | passed |

Both bisect halves reproduced, so the split looked like order-dependent test pollution. The
isolation run that passed had run in the other checkout. The variable was the environment
identity, not the order and not a fixture.

Repair:

```bash
uv sync --python <path-to-the-private-mode-interpreter>
```

The mode of the resolved base interpreter, measured per checkout:

```bash
stat -c '%a %n' "$(readlink -f .venv/bin/python3)"
```

Measure this in every checkout that you compare. Two `stat` calls cost less than a full
bisect, and the bisect answers the wrong question when the two runs never shared an
environment.

One earlier report in this file stated that a group-writable interpreter caused the failure
and that the failure did not reproduce. Both statements came from runs in different
checkouts. The cause was real, and the reproduction check was invalid.

## Fourth host measurement: index-recorded-mode drift in a fresh worktree (2026-10-18)

A session harness created two task worktrees on one shared host during one effort. The host
login `umask` was `0002`, and each harness-created checkout landed every tracked file
group-writable (`0775`/`0664`) while the index recorded `0755`/`0644`. The session pin could
not prevent it: the checkouts were created before the session ran.

| Observation | Result |
| ----------- | ------ |
| Reviewed-program gate on the harness-created worktree | failed: "mode is not reviewed" across the reviewed set |
| Hosted PR checks in the same window | green (local-only divergence) |
| Gate re-run after normalizing modes to the `git ls-files -s` values | passed |
| `git status` after normalization | clean; the repair is filesystem-only, zero content change |

Recovery used on both occurrences:

```bash
git ls-files -s | awk '$1=="100755"{print $4}' | while IFS= read -r f; do chmod 0755 "$f"; done
git ls-files -s | awk '$1=="100644"{print $4}' | while IFS= read -r f; do chmod 0644 "$f"; done
```

Recreating a worktree under `umask 022` also produces the recorded modes. Do not commit the
drifted modes: the index already records the correct values, and a checkout under the pinned
`umask` reproduces them.

## Fifth host measurement: TMPDIR ancestor-chain relocation (2026-10-27)

Same class, third site: a shared host on a networked filesystem, found during a
release-candidate interface suite run.

| Probe | Result |
| ----- | ------ |
| Login `umask` | `0002` |
| Ambient `TMPDIR` inherited by the test runner | per-user dot directory under `HOME`, mode `1775` (group-write set), populated by a session harness |
| Host-local `/tmp` | owner-only, mode `0700` (site-specific; do not rely on it) |
| Relocated `TMPDIR` | dedicated `0700` directory under an owner-only `HOME`; chain verified `750`/`755` to `/` with no group/other write bits |

| Observation | Result |
| ----------- | ------ |
| First suite pass, ambient `TMPDIR` | 2 deployment-staging tests refused: "deployment root ancestor has unsafe shared-write bits" |
| Same tests, `TMPDIR` relocated to the `0700` root, umask unchanged | passed |
| Document-identity tests, login `umask 0002`, relocated `TMPDIR` | refused their own mode-`664` fixtures as an "unsafe identity" |
| Same tests, `umask 022`, same relocated `TMPDIR` | passed |

The two mechanisms are independent and coexist on one host: the ancestor guard reads the
pre-existing chain, and the identity guard reads the created files. One pin covers only one
of them. `chmod g-w` on the `1775` directory was available (the account owned it) and was
not used: the directory is shared infrastructure that concurrent sessions populate, so
mutating it trades a local fix for an unowned regression elsewhere.

`pytest` derives `tmp_path` from `TMPDIR`, so the relocation reaches every fixture tree in
one variable. Verify the location the runner resolves
(`python -c 'import tempfile; print(tempfile.gettempdir())'`) rather than assuming a
default: an ambient `TMPDIR` overrides the platform default in both Python and pytest.

## Sixth host measurement: batch candidate validation (2026-11-28)

Three unrelated candidate heads ran the same full profile under one shared-host harness. Each produced exactly 156 non-passing outcomes (87 failed + 69 errors) out of about 11,850 tests. The identical set was the signal: no candidate had a distinct failure. The shared causes were a long temp root that forced a fallback, a group-writable root from `umask 0002`, a partial clone whose secret-scan setup failed, an absent systemd user database, an inaccessible shared runtime root, a real model path that one test assumed absent, and stale scratch roots from earlier runs.

A complete disposable clone, an 8-character `0700` temp root, and `umask 022` reduced the set to 7 host failures: 6 `PermissionError` cases on the shared runtime root and 1 test that assumed a model path was absent. The candidate-only set was empty. A separate run on a group-writable root had 43 group-writable failures; `umask 022` and a `0700` root cleared them.

The socket path bound was 107 bytes. The fixed suffix was 99 bytes, so 7-, 8-, 9-, and 14-character temp roots produced 106, 107, 108, and 113 bytes. A mode-correct `0700` root with a 14-character path still failed. Use a fresh root for each run; reused roots retained scratch directories and drift logs.

A single-process full profile reached the runner's 5,400-second session limit after 18,532 of 21,083 tests. Two shards selected 10,529 and 10,554 tests; their union was 21,083. The completed run had 43 host failures and no code failure. A shard that stops at the limit is not coverage.

A linked worktree with a `.git` file made checkout tests fail. A partial clone made the secret-scan setup fail. A complete disposable clone removed both classes. The clone also made the full selection and the secret scan repeatable.

The baseline-only set was not candidate evidence. It contained tests that changed between the base and the candidate, stale-base artifacts, and host-only noise. Only the candidate-only set supported attribution.

## Seventh host measurement: silent mode drift and the temp-root limit conflict (2026-12-29)

A shared networked-filesystem worktree carried two host-only failure classes during one
validation of two surviving affected modules under umask `0002` and umask `0077`. The two
masks produced identical failing node IDs and identical count deltas; neither class came
from the source.

| Probe | Result |
| ----- | ------ |
| Checkout creation umask | `0002` (created before the session pin) |
| Tracked paths with disk mode `0664` against index mode `100644` | 1,443 before normalization; 0 after |
| `git status --porcelain` and `git ls-files -m` before normalization | empty (git compares only the executable bit) |
| `git status --porcelain` and `git ls-files -m` after normalization | empty again; the repair is filesystem-only |
| Module guard on one tracked JSONL input | rejected mode `0664` through `mode & 0o022`; passed at `0644` after normalization |
| Owner-only temp root below a deep `HOME` | 40 characters; the fixed suffix was 79 bytes; 40 + 79 = 119 against a 99-byte bound |
| Platform temp root `/tmp` | 4 characters; 4 + 79 = 83 bytes, inside the bound |

The second class came from the long temp root. The module derived a Unix-domain socket
path and, because the root exceeded the bound, logged a documented fallback to the platform
temp directory and continued. Every process added one fallback entry to its event log. Five
assertions compared exact event lists and failed by one (`assert 4 == 3`, `assert 2 == 1`),
and none named `TMPDIR` in its message. A shorter root removed the extra entry without any
test change.

The deep `HOME` made the two temp-root constraints conflict: an owner-only root below it was
still too long for the socket bound. The failing module did not walk the temp ancestors, so
the short shared root `/tmp` was the correct pin for it; modules that do walk those ancestors
need the owner-only root instead and cannot share that pin.

| Run | Result |
| --- | ------ |
| First module, `TMPDIR` below `HOME`, umask `0002` | 302 collected; 5 failed, 296 passed, 1 pre-existing skip |
| Second module, pre-existing disk modes, umask `0002` | 49 collected; 2 failed, 47 passed |
| Both modules after mode normalization and `TMPDIR=/tmp`, umask `0002` | 301 passed + 1 skip; 49 passed |
| Both modules under umask `0077` | 301 passed + 1 skip; 49 passed |

One pre-existing skip remained (a quarantine entry for an unrelated issue). The first
module's socket bound was 99 bytes in the code; the earlier host measurement in these notes
saw 107 bytes. Both bounds are below the fixed suffix values in use, so measure the bound
and the fixed suffix on the host and in the code instead of reusing one number.
