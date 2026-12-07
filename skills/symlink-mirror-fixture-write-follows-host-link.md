---
name: symlink-mirror-fixture-write-follows-host-link
license: BSD-3-Clause
description: "Exclude names a fixture later writes when mirroring an external tree through symlinks; a write that follows the link opens the host file and fails or mutates it."
category: testing
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [python, pytest, fixtures, symlink, environment-composition, write-follows-link, eacces, stdlib]
---

# Symlink-Mirrored Fixture Trees Make Later Writes Open Host Files

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-07 |
| **Objective** | Keep a test fixture that mirrors an external directory (for example the host standard library) into a fresh prefix writable by the test, when a later fixture step writes a file by name into that prefix. |
| **Outcome** | A fixture that mirrors external entries as symlinks and later writes a mirrored name follows the link: the write opens the host file under the test identity. A root-owned host entry fails with `EACCES` (deterministic on hosts that ship the entry); a writable host entry is silently mutated. Excluding the written name from the mirror loop, or copying instead of linking the entries the fixture mutates, keeps every assertion intact and makes the fixture independent of host environment composition. |
| **Verification** | verified-local — mechanism reproduced with a safe probe (mirror loop with a symlink to an unwritable file, then a by-name write through `pathlib` fails with `errno 13`; with the name excluded, the write creates a fresh regular file and succeeds). Correlated with three consecutive scheduled-CI failures of one fixture that wrote a name the host ships as a root-owned file, across different runners. |
| **Boundary** | Do not use for dangling-symlink `ENOENT`/`EEXIST` diagnosis (see References) or for concurrent-writer/publish-visibility problems. |

## When to Use

- A fixture populates a fresh prefix by iterating an external tree (host standard library, system directories, toolhome) and creating one symlink per entry.
- A later fixture step writes a file into the prefix by a name that may exist in the external tree (startup hooks, `.pth` files, `sitecustomize`-style import selectors, config stubs).
- The failure appears only on some hosts or only in CI profiles that use the system interpreter: `PermissionError: [Errno 13]` on a path inside the prefix whose target is outside the prefix, or unexplained host-state changes.
- You control the mirror loop and need a minimal, coverage-preserving fix.

## Verified Workflow

1. Inventory the mirror loop: which tree it iterates, which names it excludes, and which entries the fixture later writes or mutates by name.
2. For each written name, check whether it can exist in the source tree on any supported host. System interpreters may ship root-owned startup files; tool homes may contain config stubs.
3. Fix at the loop: exclude the written names from mirroring (alongside any existing exclusions), so the later write creates a fresh regular file in the prefix — the fixture's intended behavior. Alternatively copy (instead of link) exactly the entries the fixture mutates, so the write lands on the fixture's own inode.
4. Do not chown through symlinks and assume the tree is now writable: ownership fixes that skip symlinks leave the link pointed at the untouched host file.
5. Do not unlink the link before writing as a "fix": it masks genuine collisions between the mirrored tree and the fixture's own files.
6. Prove the mechanism, not the whole fixture: a probe that builds the loop output for one hostile name and performs the by-name write isolates the failure in seconds and stays off privileged identities.
7. Keep the host-composition fact in the fixture comment or notes: the mirror loop's outcome depends on what the host interpreter ships, so a fixture that "works in dev" may be exercising a different host file in CI.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Blame the identity | Treat the `EACCES` as a uid/gid problem and chase chown coverage | The chown loop skipped symlinks; the write still followed the link to the root-owned host file | Audit what the write actually opens before blaming identities |
| Write before the mirror loop | Create the fixture-owned file before mirroring starts | The mirror loop then fails creating its own symlink (`FileExistsError`) on hosts without the entry, and the collision just moves | Order changes do not remove the name conflict |
| Unlink the symlink defensively | Remove the mirrored link just before the write | Masks real collisions between the mirrored tree and fixture-owned files | A name the fixture mirrors and later writes is a design conflict, not a race |
| Capability skip | Skip the test when the host ships the entry | Loses the CI coverage the fixture exists for | Excluding the written name from the mirror keeps all assertions |


## Results & Parameters

- Failure signature: `PermissionError: [Errno 13] Permission denied: '<prefix>/<name>'` where `<prefix>/<name>` resolves outside the prefix (`os.path.realpath` on the failing path shows the host target).
- Determinism source: environment composition, not flakiness — the host either ships the entry (always fails) or does not (always passes).
- Fix size: one exclusion per written name in the mirror loop; assertion set unchanged.

## Verified On

A Python serving control-plane test suite whose release-publisher fixture mirrors the host standard library into a per-test prefix; reproduced with a standalone mechanism probe against symlinked and excluded variants.

## References

- `debugging-dangling-symlink-file-exists-no-such-file` — dangling-link existence races; explicitly out of scope for `EACCES` follow-a-link writes.
- `python-tarfile-secure-restore-canonical-members` — write-through-symlink redirection hazard from the restore side.
- `per-user-writable-path-under-closed-root` — prefix writability constraints.
