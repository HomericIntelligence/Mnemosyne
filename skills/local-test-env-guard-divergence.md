---
name: local-test-env-guard-divergence
description: "Attribute environment-sensitive validation failures to the shell before you search for a code regression. Use when an ownership-, mode-, or ancestor-permission-sensitive check is red in a developer shell but green in CI (or the inverse): a divergent umask, a shared or group-writable TMPDIR, an unsynchronized virtual environment, or an ambient environment variable is a first-class suspect. Also use it when a local test run is red for a host reason: a fixed runner uid, a host-only path, an ignored temporary root, a linked-worktree layout, or load flakes can each explain a red test without a code defect. Include a failing classification assertion — for example a user-vs-service-principal check — when the test runner account equals the identity the assertion speaks about. Also use it when a rendered-launcher test aborts with a conflict message because the developer shell exports a run-configuration variable that the rendered script validates, or when a mutation guard rejects the effective uid or a mode check ignores a fixture record and falls back."
category: debugging
date: 2026-10-29
version: "1.4.0"
user-invocable: false
tags: [ci-parity, umask, tmpdir, permissions, test-environment, attribution, venv, user-namespace, run-configuration, rendered-fixture, mutation-identity, fallback-guard]
---

# Local Test Environment Guard Divergence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-29 |
| **Objective** | Separate shell-environment artifacts from real code regressions when permission-sensitive validation fails only in a developer shell. |
| **Outcome** | Operational: the developer reaches the correct attribution in one bounded check before any code bisect. |

## When to Use

Use this skill when a test or a guard fails in a developer shell and:

- the same check passes in CI, in a container, or on another host;
- the failing message cites ownership, uid/gid, mode bits, link counts, sticky
  bits, or write bits on an ancestor directory;
- the test uses files or directories that it creates itself through the usual
  file API, so the creator identity is the current account but the mode is not
  controlled;
- the run relied on an implicitly selected interpreter, a tool runner, or an
  inherited temporary directory; or
- an assertion classifies the fixture account — user versus service principal —
  and the test runner account equals the identity it speaks about; or
- the failure message names a run-configuration variable that conflicts with a
  rendered script (for example a deployment or root variable that the developer
  shell exports), and no product step has run; or
- a mutation or deployment guard rejects the effective uid because it does not
  equal the configured service uid; or
- a captured warning says that a fixture record was ignored for an unsafe mode,
  and later assertions fail on fallback paths or verdicts; or
- the failure appears after a runner or sync change, and imports report
  `ModuleNotFoundError` for code that is present in the tree.

## Verified Workflow

### Quick Reference

Run permission-sensitive local verification under a CI-equivalent environment
before you attribute a failure to code:

```bash
umask 022                              # match the CI process umask
export TMPDIR=$(mktemp -d)            # private, owner-only temporary root
                                      # (not when a child ignores TMPDIR: see below)
chmod 700 "$TMPDIR"
env -i PATH=... HOME="$HOME" bash -c '<test command>'
```

Confirm each suspect with one read-only probe:

```bash
umask                                 # observe the shell umask
stat -c '%a %U:%G %n' <file-or-dir>   # compare mode and owner with the guard
stat -c '%a %u' <ancestor>            # examine writable bits on the chain
```

### Suggested Approach

1. Read the guard. A permission-sensitive check usually names its violation:
   the check class (`ancestor-group`, `unsafe identity`), the expected state,
   and the observed octal mode. Convert the error fields into a short list of
   `stat` probes.
2. Examine the resource that the message names. If the probe matches the
   guard's expectation, the message describes an artifact of the environment
   that produced the file, not the file itself.
3. Match the producer. Recreate the file exactly as the test creates it and
   compare the mode. `open` and `Path.write_text` honor the process umask;
   only an explicit `chmod` or creation-mode argument controls the bits.
4. If a created file is wider than the guard permits, suspect the umask
   first. If an ancestor is wider than the guard permits, suspect an
   inherited or shared temporary root, such as a network mount that is
   group-writable for a team.
5. Current checkout locality matters: a tool runner that silently falls back
   to a global interpreter can import none of the project and emit
   `ModuleNotFoundError`. Sync the project environment explicitly and call
   the interpreter through the project, not through a bare name.
6. Re-run the same test under the CI-equivalent environment from the quick
   reference. A red-to-green flip marks the environment as the cause and the
   code as unchanged. A persistent red under the controlled environment
   proceeds to a code bisect with the artifact excluded. If the guarded
   ancestor is outside your writable scope, use
   [`local-test-env-involuntary-ancestor`](./local-test-env-involuntary-ancestor.md).

### Emulate CI when the host differs

Use this branch when a local profile has red tests
for a host reason that the quick reference does not remove.

1. Run the whole profile once in the plain environment. List the failing test
   identifiers. Rerun each failing test alone at the unmodified base revision.
   A failure that also fails there is a host or base failure, not a regression.
2. Rerun only the failing files, one file group at a time, in an unprivileged
   private namespace. The namespace changes only that process tree.

```bash
# a test asserts a fixed runner uid/gid (for example 1001 on hosted runners)
unshare --user --map-user=1001 --map-group=1001 -- <test command>

# a test reads a path that only this host has (a shared mount CI lacks)
unshare -Urm bash -c 'mount -t tmpfs none <host-only-path> && \
  exec unshare --user --map-user=1001 --map-group=1001 -- <test command>'
```

3. Keep the default `TMPDIR` for code that starts a child with a fixed
   environment. That child ignores `TMPDIR`, rebuilds its paths under the
   default, and exits non-zero without output. A custom `TMPDIR` then makes
   dozens of unrelated tests fail. Use a short `TMPDIR` only for a failure that
   names a socket path longer than the platform limit (about 100 bytes).
4. Code that walks parent directories for a repository marker directory fails
   in a linked worktree placed outside the repository tree, because the marker
   is a file there. Test from a real clone, or a worktree under the repository.
5. A test with a deadline or a staging build can fail at 8 parallel shards on one
   small node and pass at 4. Lower the parallelism and rerun the failing shard
   alone once before you count a failure.
6. An assertion that classifies the fixture account — a user-vs-service-principal
   label, a service-owned filename, or an owner-of-record check — fails when the
   test runner account bears the same identity. That failure is environmental.
   Do not weaken the assertion to make the shell green. Run the failing tests
   under a namespace that changes the identity (for example
   `unshare --user --map-user=<non-service uid>`) or under a CI-equivalent runner
   account. Passing with the same account is not evidence for the code; the same
   assertion passing under the CI-equivalent identity is.
7. Do not map only the primary uid and keep the process privileged when a
   group-sensitive test must pass in the namespace. `unshare --user --map-user=<uid> --map-group=<gid> --keep-caps` preserves the primary uid/gid but drops the supplementary groups, so a group-owned-assertion then fails in a new way; and `unshare -Ur` (root) collapses everything to root and falsifies identity checks. Neither is a faithful CI. Run either the failing tests only, or all of them under the CI-equivalent identity.
8. `unshare -Urm bash -c 'mount -t tmpfs none <host-only-path> && \
  exec unshare --user --map-user=<uid> --map-group=<gid> -- <test command>'` hides a host-only path (a shared mount the test expects absent) but does not preserve supplementary groups. For a suite whose facts come from host-only deployment records (for example a cluster-facts record that a test fixture depends on), bind or tmpfs-mount only the file or service directory that CI lacks; do not hide the entire admin root, and do not write group files under the bind. Verify the failing file passes with the fact file hidden and the rest of the root left intact.
9. Test the exact tree that you promote. A merge commit whose tree equals the
   promoted head is enough. Record the command, the source revision, the
   per-shard counts, and every host-only failure with its passing rerun on the
   review record.

### Unset exported run-configuration variables in rendered-fixture tests

A test can render or execute a launcher script whose startup guard reads inherited
environment variables and refuses a conflict before any fixture behavior runs. An
operator shell that exports those variables (a deployment root, a cluster
identity, or another run-configuration name) reddens the test on an unchanged
source revision.

1. Read the failure message. It names the conflicting variable and the rendered
   expectation.
2. Find the variable set. Read the rendered guard or the repository's
   environment allowlist. Do not guess the names.
3. Rerun the exact node with only the application variables removed:

   ```bash
   env -u <APP_VAR_1> -u <APP_VAR_2> <test command>
   ```

   Keep `PATH`, `HOME`, and the tool-runner environment. Unlike `env -i`, a
   targeted removal does not break a project tool runner.
4. Record the sanitized environment with the result: the variables removed and
   the exact command. A red result from the unsanitized shell is an
   operator-environment artifact, not a base failure or a regression. Do not
   report it as evidence that a test fails at the base revision.

### Separate effective identity from a mode-check fallback

A mutation guard can require the effective uid to equal the configured service
uid. The refusal names both values, for example:

```text
mutation identity rejected: effective UID <runner uid> does not match service UID <service uid>
```

An ordinary developer account is not the service identity. Changes to `umask` or
`TMPDIR` do not change the effective uid and do not clear this refusal. Confirm
the process identity with `id -u`. Do not weaken the guard. Run the failing tests
under the configured service identity or a CI-equivalent account. If that
identity is not available, report the red tests as host-identity failures, not
as code regressions.

A permission guard can also log a rejected record and continue with fallback
paths instead of failing at the guard. Later assertions then fail on a wrong
verdict or destination, and the assertion message does not name the permission.
Search the captured warnings for an ignored fixture record. If the shell `umask`
created the record with a group-write bit, pin `umask 022` and rerun the same node
to confirm the verdict changes. For example, a record with mode `0664` fails a
`mode & 0o022` check under `umask 002`, and the consumer falls back to a
different root.

Do not change a guard to make an environment-conformant failure silent, and do
not commit a code change that an environment artifact produced. Keep the
environment fix in the run wrapper, not in the product, unless the repository
itself documents such a wrapper.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Attributed a locally red guard test to a recent code change and prepared a code bisect. | The test was red at the pristine base revision in the same shell; CI was green at the same revision. | Establish the local baseline first: re-run the failing test at the unmodified base before any bisect, so the environment and the code side are separated by evidence. |
| Attempt 2 | Ran the test with the repository's tool runner and expected the project environment. | The runner fell back to a global executable in a fresh tree; the import of the project failed with `ModuleNotFoundError`. | Sync the project environment explicitly the first time, then call the runner with sync disabled; verify the interpreter reports the project path. |
| Attempt 3 | Set a short custom temporary root for a whole database test suite. | The staging child used a fixed environment, ignored the variable, and exited silently; 74 tests failed with no message. | Keep the default `TMPDIR` for suites that spawn such children. Read the child's output before you blame the code. |
| Attempt 4 | Ran the whole profile in a user namespace with a replaced account database. | About 15 new mode and group failures appeared in every shard; the namespace was not a faithful CI. | Run the plain profile first. Use a namespace only for the failing files, and never replace the account files for a whole run. |
| Attempt 5 | Tested a candidate from a linked worktree under a scratch directory. | A command that searches parents for a repository directory found none; four tests failed with a non-JSON message. | Test from a real clone, then rerun the failing tests. |
| Attempt 6 | Ran 8 database shards at once on a small allocation. | Six staging tests failed on deadlines and passed alone; 4 shards at once had no failure. | Lower the parallelism before you investigate the code. |
| Attempt 7 | Mapped the local account into a namespace with its same uid and kept privileges, expecting group-sensitive tests to pass. | Supplementary groups were dropped; group-owned tests failed with `EPERM` and new mode/group errors. | Map a different identity, or do not map at all. Run group-sensitive tests under a faithful identity; do not expect a uid-preserving namespace to preserve the group set. |
| Attempt 8 | Hidden the whole deployment root to remove a host-only facts file, expecting the failing file to pass. | Group-owned checks then failed in a new way and identity checks falsified. | Hide only the host-only file or directory that CI lacks. Verify the failing file passes with the rest of the root intact. |
| Attempt 9 | Recorded a rendered-launcher behavior test as a base failure from an operator shell. | The shell exported a run-configuration root variable that the rendered script validates; the script aborted with a conflict message before any fixture step. | Remove the named application variables with `env -u` (keep the tool-runner environment), rerun at the same revision, and record the sanitized command. |
| Attempt 10 | Read only the failing assertion after a storage or routing record was rejected. | The permission guard logged a warning and used fallback paths; the test then failed on an unrelated verdict or stage assertion. | Search captured warnings for ignored records before you attribute downstream mismatches to code; pin `umask 022` and rerun, or record the limit if a rerun is not authorized. |
| Attempt 11 | Treated a failed mutation authorization as behavior of the changed code. | The guard refused the effective uid before product behavior ran; the refusal named the runner uid and the configured service uid. | Compare `id -u` with the configured service uid. Use the service or CI-equivalent identity, or report a host-identity failure when that identity is not available. |

## Results & Parameters

### Configuration

| Parameter | Value | Meaning |
| --------- | ----- | ------- |
| `umask` | `022` | Default CI umask: created files are `0644` and directories are `0755`. Common developer shells use `002`, which adds group-write bits (`0664`, `0775`) and trips `mode & 0o022` style guards. |
| `TMPDIR` | `$HOME`-owned or newly-created directory, mode `0700` | A team-shared or network-mounted temporary root can be group-writable (`1775`) or carry an unexpected setgid bit, and trips ancestor chain guards. |
| environment | `env -i` with explicit `PATH`, `HOME`, `TMPDIR` | Prevents inherited variables and runner state from producing a second, hidden divergence. |
| application run-configuration variables | removed with `env -u NAME ...` for the run | The rendered guard accepts its own value; the project tool runner keeps `PATH` and `HOME`. CI exports none of these variables. |
| `unshare --user --map-user=U --map-group=G` | `U`/`G` = the uid/gid that the test asserts | Unprivileged. Makes a test that asserts a fixed runner account pass without a host change. Use per failing file. |
| `unshare -Urm` plus an empty `tmpfs` | over a path that only this host has | Hides host-only state that CI lacks. Needs a nested `--map-user` to return to the runner uid. |
| `unshare --user --map-user=<non-service uid>` | for classification tests | Makes a fixture identity that is not the runner identity. Preserve supplementary groups when the tests need them; root or map-only-primary is not faithful. |
| effective uid vs configured service uid | `id -u` equals the configured service uid for tests that authorize mutation | `umask` and `TMPDIR` pins do not change the process identity. Use the service or CI-equivalent identity, or report a host-identity failure. |
| captured warnings | search for ignored records before code diagnosis | A trust guard can warn and fall back, so the primary assertion shows only the later mismatch. |
| parallel shards per small node | 4 (8 caused deadline failures) | Lower parallelism first; rerun a failing shard alone once before you count it. |

### Verification

- The guard test is green at the same source revision under the CI-equivalent
  environment.
- The guard test was red at the unmodified base revision in the developer
  shell before the fix, so the fix does not hide a real regression.
- The rendered-fixture test is red in the shell that exports the conflicting
  variable and green with the application variables removed at the same source
  revision; the record names each removed variable.
- For an identity refusal or a logged-and-ignored record, record the effective
  uid or umask probe with the red result, then record the identity or mode pin
  that clears it. Without that second run, report the cause as supported by the
  guard evidence and do not claim a green rerun.

## Provenance

Local failure evidence came from a developer shell whose `umask` was `002`
and whose inherited temporary root on a shared Network file system was
group-writable. Two guard classes failed only in that shell: an
operator-document identity check (`st_mode & 0o022`) and an ancestor-group
check on the temporary chain. Both were green in CI at the same source
revision, and the developer shell showed the same red result at the pristine
base revision. Environment-matching removed the divergence without a product
change.

A later amendment came from a full local profile of about 21,000 root tests and
680 database tests. After the
plain run, the 43 root failures and 74 database failures all traced to the host
(runner uid, a host-only mount, an ignored temporary root, a linked-worktree
layout). Each passed in the matching emulation or after the setting was
corrected; six load flakes passed alone. No product change was needed.

An amendment came from a full promotion profile on a shared cluster host. After
a local run and a CI-like rerun of the failures, the remaining two failures
shared one cause: the runner account was the production service principal,
which made every assertion that classifies the fixture account — user-vs-service-principal
labels, owner-of-record checks — classify the fixture as the service principal.
The failing files all passed in a namespace with a different identity. Hide the
host-only deployment-facts file behind a bind or tmpfs mount (not the whole admin
root), run the failing file, and do not weaken the assertion. No product change
was needed.

A later amendment came from a plan-review session that ran a rendered-launch
behavior test in an operator shell. The shell exported a deployment root variable,
and the rendered guard refused the conflict before any fixture step; six cases
failed. Removing the application root and deployment variables for the run passed
all six at the same revision. The earlier result was an environment artifact, not
a base failure.

Another amendment came from a focused test-runner task in a developer shell with
`umask 002`. Seven failures split into two classes. Four deployment authorization
cases stopped before product behavior because the effective uid did not match
the configured service uid. Three cases continued after a storage-record guard
rejected a group-writable fixture record and logged a warning; their assertions
then failed on fallback paths and verdicts. The guard code and a probe of the
shell umask supplied the cause. The task did not authorize a rerun under a pin,
so the report kept the raw counts and did not claim a green result or a code
change.
