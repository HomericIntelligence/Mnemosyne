---
name: git-config-option-order-accidental-write
license: BSD-3-Clause
description: "Read git config values without writes and repair an accidental local override. Use when an option after the key name, for example --show-origin, is stored as the value, or a signed commit fails with Couldn't load public key <option-token>."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - git
  - git-config
  - command-line
  - option-order
  - accidental-write
  - commit-signing
  - recovery
---

# Git Config Option Order: Accidental Writes

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Read git configuration without writes and remove an accidental local override. |
| **Outcome** | Operational |

`git config` treats `<name> <value>` as a set command. Git stops option parsing at the
first non-option token. An option that follows the key name becomes the value. The
command exits 0 and prints nothing, so a malformed read looks successful and changes
the repository-local config.

## When to Use

- A read-intent `git config` command put an option after the key name, for example
  `git config user.signingkey --show-origin`.
- A signed commit fails with `Couldn't load public key <token>: No such file or directory?`
  or `fatal: failed to write commit object`.
- A repository-local value overrides a correct global value.
- `git config --get` or `git config --show-origin --list` prints an option token as a
  value.

## Verified Workflow

### Quick Reference

```bash
# Read: put options before the key name.
git config --get --show-origin user.signingkey
git config --show-origin --list

# Hazard: this is a set command, not a read.
git config user.signingkey --show-origin   # writes user.signingkey = --show-origin locally

# Repair an accidental local override and confirm the effective value.
git config --unset user.signingkey
git config --get user.signingkey
```

### Suggested Approach

1. Put read options before the key name. Use `git config --get <key>`,
   `git config --get --show-origin <key>`, or `git config --show-origin --list`.
2. Treat a silent command as a warning. A valid `--get` prints the value. A command that
   exits 0 with no output can be a write.
3. Find the stored value and its file with `git config --show-origin --list`. A value in
   the repository-local config overrides the global value.
4. Remove the bad entry with `git config --unset <key>`. If the accidental write used a
   scope flag (`--global`, `--system`), repeat the unset with that scope.
5. Confirm the effective value with `git config --get <key>`. The correct global value
   returns when the local override is gone.
6. Retry the failed operation. Do not change the global key or rebuild the signing setup
   when the global value is correct.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Ran `git config user.signingkey --show-origin` to read the value and its origin. | Git stopped option parsing at the key. It stored `--show-origin` as the local value and exited 0 with no output. | Put read options before the key name. Use `git config --get --show-origin <key>`. |
| Attempt 2 | Ran the signed commit after the config write. | The local value shadowed the valid global key. `git commit -S` reported `Couldn't load public key --show-origin: No such file or directory?` and `fatal: failed to write commit object`. | The token in the error shows the stored value. Inspect the config scopes before you change the signing setup. |

## Results & Parameters

### Configuration

```yaml
read_command: git config --get --show-origin <key>
list_command: git config --show-origin --list
diagnose_command: git config --show-origin --list
repair_command: git config --unset <key>
verify_command: git config --get <key>
```

### Expected Output

- A malformed read sets the key to the option token in the local config and prints nothing.
- The signed commit fails with `error: Couldn't load public key <token>: No such file or
  directory?` and `fatal: failed to write commit object`.
- After `git config --unset <key>`, `git config --get <key>` prints the correct value
  from the global scope.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| LLM360/comet | Signed commit in a project worktree; a read-intent `git config` with the option after the key wrote the local `user.signingkey` | Reproduced the write, the error text, and the `--unset` recovery in a scratch repository (see [notes](git-config-option-order-accidental-write.notes.md)) |

## References

- `git-config(1)` manual: the `<name> [<value>]` syntax sets a value.
- Related: [git-commit-signing-failures-and-setup](git-commit-signing-failures-and-setup.md)
