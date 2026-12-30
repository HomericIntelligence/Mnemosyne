---
name: declared-file-allowlist-for-host-mounts
description: "Expose only declared host files and their real parent directories to a container or sandbox. Use when (1) a read-only bind mount of a host directory is proposed, (2) a filename denylist must keep caches, sessions, credentials, or other undeclared descendants from a less trusted process, (3) a host toolchain or helper directory is shared with a container, or (4) a path or executable identity check must resist traversal, aliases, and false exit-status probes."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - containers
  - mounts
  - allowlist
  - disclosure
  - path-validation
  - canonicalization
  - executable-identity
  - least-privilege
---

# Expose Only Declared Host Files to a Container or Sandbox

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table columns
below so the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Let a less trusted process use named files from a host-owned directory without read access to undeclared descendants. |
| **Outcome** | Successful in the source change. A structural allowlist of declared files and their real parent directories replaced a whole-root read-only mount and a filename denylist. Hermetic unit tests covered disclosure, traversal, alias, and executable-identity cases. Real-container execution was not verified. |

A read-only mount controls writes, not disclosure. A directory that contains a declared tool or
file can also contain caches, session state, credentials, and later additions that no filename
list knows about. To keep the disclosure boundary, expose only the exact declared files and the
real parent directories that those files need.

## When to Use

- A container, sandbox, or service user needs to read a host toolchain, runtime, or helper
  directory whose full contents are not safe to disclose.
- A design proposes a read-only bind mount of a whole host directory, or tries to block known
  sensitive files with a filename denylist.
- A value from configuration, environment, or a previous stage becomes a mount source,
  executable path, or retained search path.
- A startup check must prove which executable it runs and which version it accepts.

## Verified Workflow

### Quick Reference

```text
Expose only declared files, not a whole host root:

1. Build a positive allowlist of declared files and the real ancestor directories that reach them.
2. Reject every other descendant, including hidden caches, sessions, and credentials.
3. Validate the raw root and relative paths at each derivation seam before normalization.
4. Reject parent traversal, launcher delimiters, and alias forms before canonicalization.
5. Expose only the allowlisted files and parent directories, read-only.
6. Probe each declared executable with bounded resources and validate structured identity output.
7. Test each refusal with a real outside file or executable, not a missing path.
```

### Suggested Approach

1. **Treat read-only access as an integrity control, not a confidentiality control.** A
   read-only whole-root mount stops writes, but it exposes every descendant to the reader.
   Assume that the tree has undeclared cache, session, credential, or user files. Do not rely
   on the current directory inventory to prove that the tree is safe.

2. **Derive a positive allowlist from declared files.** Take the host root from trusted
   configuration. Take the exposed files from an exact declaration. Add only each declared
   file's real ancestor directories up to, but not including, a free mount of the whole root.
   Accept no undeclared sibling, nested file, hidden entry, or extra directory. Reject a
   declaration that names the root itself or a parent directory outside the root.

3. **Require safe ownership and write access.** Before use, confirm that the root and the
   declared files have the intended owner. Reject group or other write permission on the root
   and on each declared file. A writable directory or executable can change the boundary
   after validation.

4. **Validate raw inputs at every derivation seam before normalization.** Require an absolute
   root. Require each declared relative path to be nonempty and free of parent traversal,
   control characters, newline, and the delimiters that the launcher or configuration format
   uses. Validate the same raw rules on retained values from environment variables or an
   earlier stage. Do this before canonicalization, because normalization collapses `..` and
   `.` components and can hide an alias from an ownership or reservation check.

5. **Resolve each real path and confirm containment.** Resolve every declared file and every
   ancestor to its real path. Confirm that each real path stays below the real root and does
   not equal a protected root. Reject a symbolic link or any path that resolves outside the
   allowlisted tree. Keep the validated real paths for the mount or execution step.

6. **Probe executable identity with structured output.** Invoke the declared absolute path,
   not a name found through an inherited search path. Use a minimal private environment and a
   bounded timeout. Require structured output that names the expected implementation and an
   accepted version. Reject missing, extra, incomplete, or prerelease output when the contract
   permits only a final release. A zero exit status alone does not prove identity: a wrong
   wrapper or substitute executable can also exit zero.

7. **Test every refusal with a reachable fixture.** Create a real outside file or executable
   for the negative case. A test that uses a nonexistent outside path can pass because the
   path is absent, before the containment branch runs. Cover undeclared nested files on a
   read-only exposure, raw and retained traversal, canonical aliases, wrong executable
   identity with exit zero, and accepted structured output. If acceptance requires a real
   container, record that synthetic-engine and stand-in tests do not supply that evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Mount the whole host root read-only | Exposed the directory tree with write access removed | The reader could still disclose undeclared caches, sessions, and credential files below the root | Read-only does not enforce disclosure; allowlist the declared files and their real parents |
| Deny known sensitive filenames | Blocked a list of familiar names below the mounted root | The list missed undeclared cache and credential paths, and any new file would bypass it | Use a positive structural allowlist, not a filename denylist |
| Normalize paths before validation | Canonicalized the configured path and retained search path first | Raw parent traversal was accepted, and a `.` alias collapsed before an ownership or reservation check could see it | Validate raw forms at every seam, then resolve real paths |
| Accept an executable probe by exit status | Ran the candidate and trusted a zero exit code | A wrong or substitute executable can exit zero, and incomplete or prerelease version output can look plausible | Require structured implementation and version output from the declared absolute path |
| Test refusal with an absent outside path | Used a path that did not exist outside the root | The test failed at file lookup, so the containment branch never ran | Create a real outside file or executable to exercise the refusal |

## Results & Parameters

### Configuration

```yaml
shared_host_root:
  root:
    path: absolute path outside protected roots
    owner: intended service user
    write_permission: no group or other write
  exposed_entries:
    - exact declared executable or file
    - real ancestor directory required to reach a declared file
  refused_entries:
    - the free root tree itself
    - every undeclared descendant, including hidden cache, session, and credential files
    - any path or symbolic link that resolves outside the real root
  path_validation:
    phase: raw input at each derivation seam, before canonicalization
    reject:
      - parent traversal
      - control characters and newline
      - launcher and configuration delimiters
      - raw or retained alias forms
  executable_probe:
    invocation: declared absolute path
    environment: minimal private environment
    timeout: bounded
    accept: structured expected implementation and final accepted version
```

### Expected Output

- The container or sandbox sees only the declared files and the real parent directories that
  reach them. Undeclared nested files are absent.
- Raw traversal, retained traversal, delimiter forms, and canonical aliases are refused before
  exposure or execution.
- A wrong executable or malformed version output is refused even when it exits zero.
- The evidence report identifies any synthetic-engine test as partial when real-container
  execution was not available.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A container worker runtime | Hermetic unit tests with an injected engine and stand-in executables for a shared host toolchain root | Real-container execution was unavailable; see [notes](declared-file-allowlist-for-host-mounts.notes.md). |

## References

- [architecture-container-secret-cmdline-leak-fix](architecture-container-secret-cmdline-leak-fix.md) — an allowlisted diagnostic projection is safer than a denylist of sensitive names.
- [node-local-mount-inputs](node-local-mount-inputs.md) — stage container inputs and do not mount a host checkout directly.
- [python-tarfile-secure-restore-canonical-members](python-tarfile-secure-restore-canonical-members.md) — canonical member validation and traversal refusal.
- [live-runner-evidence-integrity](live-runner-evidence-integrity.md) — verify which binary ran before attributing evidence to it.
