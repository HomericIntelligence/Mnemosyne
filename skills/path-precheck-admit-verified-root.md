---
name: path-precheck-admit-verified-root
license: BSD-3-Clause
description: "Admit the verified root that a read-site check requires in a startup path pre-check, without widening the read boundary. Use when: (1) a process fails on every start because a path pre-check rejects a path that the enforcing check accepts, (2) a legitimate telemetry or status file lives in a per-allocation directory outside the configured roots, (3) a change admits a new root in a path allowlist and must keep foreign paths, parent directories, and siblings refused, or (4) a path pre-check uses a lexical prefix test and you must decide where the traversal and symbolic-link confinement lives."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - fail-closed
  - path-validation
  - allowlist
  - pre-check
  - confinement
  - lexical-path
  - symbolic-link
  - verified-directory
  - exact-equality
  - startup-check
---

# Admit the Verified Root in a Path Pre-Check Without Widening the Read Boundary

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Let a startup path pre-check accept a valid file under a verified directory without weakening the read-site confinement. |
| **Outcome** | Successful. A monitor failed on every start because a path pre-check admitted only two roots while the read site required a file in a per-allocation verified directory. The fix resolved the same verified handle at the pre-check call site and admitted its root or a descendant. The read-site exact-equality check did not change. |
| **Verification** | verified-local: the merged fix was reviewed at the exact head, CI was green, and the five new tests passed locally. The caller-wiring gap below was found by static review and was not executed as a mutation. |

A path allowlist often has two layers. A startup pre-check refuses paths outside a set of
roots with a clear error. The read site requires one exact file or one exact parent
directory. When the pre-check does not admit a root that the read site resolves, a valid
input fails closed at startup. Do not widen the read site. Resolve the same verified handle
at the call site that runs the pre-check and admit its root there.

## When to Use

- A process fails on every start, or a supervisor restarts it in a loop, with a path-check error while the path is the exact file that the read site requires.
- A legitimate telemetry, status, or state file lives in a per-run, per-allocation, or derived directory outside the configured deployment or temporary roots.
- You review a change that adds a root to a path allowlist and must keep foreign paths, the parent of the verified root, and sibling paths refused.
- A path pre-check uses a lexical prefix test such as `Path.is_relative_to`, and you must decide where the traversal and symbolic-link confinement lives.

## Verified Workflow

### Quick Reference

```text
A startup path pre-check rejects a path that the read site accepts?

1. Name the enforcing check at the read site and the exact path it requires.
2. Resolve the same verified handle at the call site that runs the pre-check.
3. Admit that handle's root or a descendant in the pre-check only.
4. Do not admit the parent of the verified root, and do not weaken the read site.
5. Keep exact un-normalized path equality at the read site; a lexical prefix
   check does not collapse ".." and does not resolve symbolic links.
6. Test the call-site wiring: revert the caller hunk and expect a test to fail.
```

### Suggested Approach

1. **Name the two layers before you change a check.** The startup pre-check is a coarse
   namespace gate. It refuses paths outside the admitted roots early and states the
   contract in its error. The read site is the enforcement point: it requires one exact
   file name or one exact parent directory and performs the identity or manifest check.
   When the pre-check refuses a valid input, the defect is the mismatch between the roots
   it admits and the root the read site resolves. Do not delete the pre-check, and do not
   relax the read site.

2. **Resolve the same verified handle in the pre-check call site.** Use the same
   constructor and validation that the read site uses to resolve the directory: the
   identity-bound, no-follow open that checks the directory device, inode, owner, mode,
   and link count, and binds it to the inherited job and cluster identity. Pass its root
   to the pre-check. Do not take the admitted root from a raw path string in an
   environment variable. A raw string is not an identity proof, and a symbolic link or a
   replaced directory at that path would pass the pre-check unchecked.

3. **Admit the handle's root and descendants only.** In the pre-check, accept `path ==
   root` or `path.is_relative_to(root)` for the verified root, in addition to the
   existing roots. Do not admit the parent directory of the verified root: sibling
   allocations share that parent, and a test that passes a sibling file must still fail.
   Keep the handle only for the pre-check call and close it after the check when the read
   site opens its own handle.

4. **Keep exact equality at the read site as the enforcement.** `Path.is_relative_to` is
   lexical. It does not resolve symbolic links, and it does not collapse `..` components.
   A path such as `<verified-root>/../sibling/file` passes a lexical prefix test. The
   pre-check is safe only because the read site compares the un-normalized `Path` for
   exact equality, or compares the exact parent directory, and opens the verified
   directory without following symbolic links. Do not present the lexical prefix test as
   traversal protection. If the read site does not have that exact check, add it before
   you widen the pre-check.

5. **Verify the call-site wiring, not only the helper branch.** The defect is often in
   the caller: the helper gains an optional root argument, and the caller resolves and
   passes it. A test that calls the helper directly with the new argument passes even
   when the caller never passes it. Add a test through the production call path, or revert
   the caller hunk and confirm that a new test fails. Also test the refusal of a foreign
   path, the parent of the verified root, and a sibling file.

6. **Keep the refusal fail-closed.** A path outside the admitted roots stays a launch or
   request refusal with a bounded error. Do not change the pre-check to warn-and-continue
   to clear the startup failure. If a refusal runs after a component has started and stops
   a running service, a different rule applies; see
   [runtime-component-checks-degrade-not-stop](runtime-component-checks-degrade-not-stop.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Check the path only against the static deployment and temporary roots | The pre-check admitted the deployment root and the temporary root, while the read site required a telemetry file under a per-allocation verified directory | The pre-check raised before the enforcing check was reached; the process failed on every start and the supervisor restarted it in a loop | When the error names a path that the read site resolves, compare the admitted roots with the root source that the read site uses |
| Admit the directory named by the environment variable string | Considered, not executed: pass the raw path value from the environment variable to the pre-check without resolving its identity | A raw path string is not an identity proof; a symbolic link or a replaced directory at that path would pass the pre-check | Resolve the same verified handle that the read site opens and admit only its root |
| Test the helper with the new root argument | The added tests called the helper directly with the verified root | Found by static review, not executed: reverting only the caller hunk that resolves and passes the handle left all tests green | Test through the production call site, or mutate the caller hunk and expect a test failure |

## Results & Parameters

### Configuration

```yaml
path_precheck:
  admitted_roots:
    - deployment root: exact root or descendant
    - temporary root: strict descendant
    - verified runtime directory: exact root or descendant
  root_resolution:
    handle: same identity-verified directory handle that the read site opens
    reject:
      - raw environment path
      - parent directory of the verified root
    handle_lifetime: close after the pre-check when the read site opens its own handle
  read_site_enforcement:
    fixed_name_file: exact un-normalized Path equality
    generated_name_file: exact parent directory equality
    directory_open: no-follow open with device, inode, owner, and mode checks
  wiring_test: revert the caller resolution hunk and expect a failure
```

### Expected Output

- The process starts without a path-check error for the file that the read site requires.
- The pre-check still refuses a foreign path, the parent of the verified root, and a sibling allocation file.
- The read site still refuses `..` traversal forms and any path outside the verified directory.
- Reverting the caller resolution hunk fails at least one test.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A Python gateway monitor in a scheduler-managed deployment | Merged path-check fix, reviewed at the exact head; CI green; five new unit tests passed locally | The fix resolved the verified runtime handle in the pre-check call site and admitted its root. The wiring-test gap came from static review. See [notes](path-precheck-admit-verified-root.notes.md). |

## References

- [runtime-component-checks-degrade-not-stop](runtime-component-checks-degrade-not-stop.md) — launch-time trust checks stay fail-closed; post-launch checks degrade.
- [directory-identity-check-stable-stat-fields](directory-identity-check-stable-stat-fields.md) — the verified directory identity check and its stable stat fields.
- [strict-pre-check-breaks-unstubbed-fixtures](strict-pre-check-breaks-unstubbed-fixtures.md) — a different failure of a strict pre-check: fixtures that never bound the resolved seam.
- [testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md) — mutation checks that prove a test fails when the guarded behavior is removed.
- [tooling-command-admission-exact-argv-boundary-enforcement](tooling-command-admission-exact-argv-boundary-enforcement.md) — exact admission at the sink instead of prefix admission.
