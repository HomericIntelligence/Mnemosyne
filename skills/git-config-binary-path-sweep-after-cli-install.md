---
name: git-config-binary-path-sweep-after-cli-install
description: "Repair git integrations that still point at an old tool binary after you install, upgrade, or relocate that tool. Use when git fetch, pull, or push fails with 'No such file or directory' on an absolute path while 'which <tool>' resolves to a new binary, or when you plan a non-root tool install and git invokes the tool through credential helpers, core.sshCommand, hooks, aliases, or insteadOf."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - git
  - gitconfig
  - credential-helper
  - cli-install
  - path-resolution
  - user-local-bin
---

# Git Config Binary-Path Sweep After a CLI Install

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep git operations working after you install, upgrade, or relocate a CLI tool that git invokes through configuration. |
| **Outcome** | Successful. A failing `git fetch` passed after the stale credential-helper path was updated and the fix was verified with the same operation. |

A tool install fixes shell `PATH` resolution, but git integrations often embed an absolute path in
configuration. A credential helper such as `!/usr/bin/<tool> auth git-credential` keeps pointing
at the old location. Then `which <tool>` resolves, the tool runs, and `git fetch` still fails with
"No such file or directory" on the old path. Sweep every git configuration scope for references to
the old path, update them, and verify with a real git operation.

## When to Use

- You installed a CLI tool without root, for example from an official release tarball into a
  user-local bin directory that is already on `PATH`.
- You upgraded, moved, or replaced a tool binary that git invokes through configuration.
- `which <tool>` and `<tool> --version` succeed, but `git fetch`, `git pull`, or `git push` fails
  with "No such file or directory" on an absolute path.
- A `which` result names a path that belongs to a different environment context, such as another
  `$HOME` or mount, and the path does not exist in the current environment.

## Verified Workflow

### Quick Reference

```bash
# 1. Sweep every scope for references to the tool or the old path
git config --show-origin --list | grep -i '<tool>'

# 2. Point each stale entry at the real binary. An absolute path is the robust form.
git config --global --unset-all credential.https://<host>.helper
git config --global --add credential.https://<host>.helper ""
git config --global --add credential.https://<host>.helper \
  '!<new-abs-path>/<tool> auth git-credential'

# 3. Verify with the operation that uses the integration, not with 'which'
git fetch --all --prune
```

### Suggested Approach

1. **Identify the integration points.** Git can invoke a tool from these places:
   credential helpers (`credential.<url>.helper`), `core.sshCommand`, `core.gitProxy`,
   `gpg.ssh.program`, hooks (`core.hooksPath` and `.git/hooks`), aliases,
   `url.<base>.insteadOf`, and environment variables such as `GIT_SSH` or `GIT_SSH_COMMAND`.
2. **Sweep every scope.** `git config --show-origin --list` merges the system, XDG, global, and
   repository scopes and shows the origin file for each entry. Grep for the tool name and the old
   path. Also check shell startup files and the tool's own configuration directory.
3. **Update each reference to the new binary.** Prefer an absolute path. A `PATH`-relative
   command such as `!<tool> ...` works only when the git process `PATH` includes the new location.
   The git process can run outside the interactive shell environment, so do not assume `PATH`.
4. **Keep the empty reset entry.** An empty `helper =` entry clears inherited helpers. When a
   scoped helper list starts with an empty entry, that entry is intentional and is not a
   duplicate.
5. **Verify with a real operation.** Run the git command that uses the integration, such as
   `git fetch` for a credential helper. Do not stop at `which <tool>`.
6. **Confirm the binary exists in the current environment before you trust a reported path.**
   A `which` result can come from a different `$HOME` or mount namespace. List the file and run
   it once before you build on it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | Installed the tool into a user-local bin directory, confirmed `which` and `--version`, then ran `git fetch` | A credential helper embedded an absolute path to the old system location. No binary exists at that path | `PATH` resolution does not cover configuration-embedded absolute paths. Sweep git configuration and verify with the real git operation |
| 2 | Trusted the path that `which` printed from a different shell context | The path named a home directory that does not exist in the current environment | Confirm the binary exists in the current environment before you rely on a reported path |

## Results & Parameters

### Configuration

```ini
[credential "https://<host>"]
    helper =
    helper = !<new-abs-path>/<tool> auth git-credential
```

### Expected Output

- `git fetch --all --prune` completes and updates remote-tracking refs.
- No git configuration entry references the old binary path.
- `which <tool>` and the git operation resolve to the same binary.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Generic Linux host | Non-root user-local install of a GitHub CLI tool against an HTTPS remote | A stale absolute credential-helper path broke `git fetch`. Updating the path fixed it. See [notes](../skills/git-config-binary-path-sweep-after-cli-install.notes.md) |

## References

- [git-config documentation](https://git-scm.com/docs/git-config)
- [git-credential documentation](https://git-scm.com/docs/gitcredentials)
