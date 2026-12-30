# Git Config Option Order: Accidental Writes — Notes

Supporting evidence for
[git-config-option-order-accidental-write](git-config-option-order-accidental-write.md).
These notes are not part of normal retrieval.

## Context

A session prepared a signed commit in project worktrees with SSH signing configured in
the global git config. It ran a read-intent command with the option after the key name.
Git stored the option token in the repository-local config. The next signed commit
failed and did not create the commit object.

## Evidence

- Local config after the bad command listed `user.signingkey=--show-origin` under the
  repository-local config file, while the global config held the valid signing-key path.
- Reproduction in a scratch repository:
  - `git config user.signingkey --show-origin` exited 0, printed nothing, and wrote
    `user.signingkey = --show-origin` to the local config.
  - `git config --get --show-origin user.signingkey` printed the local file origin and
    the value `--show-origin`.
  - `git commit -S` failed with `error: Couldn't load public key --show-origin: No such
    file or directory?` and `fatal: failed to write commit object`.
  - `git config --unset user.signingkey` removed the local entry; `git config --get
    user.signingkey` printed the valid global path again.
- After the unset, the signed commit succeeded with a good signature.

## Diagnostic steps

1. Read the command shape. A read needs `--get` or `--list` before the key name.
2. List the effective values and origins with `git config --show-origin --list`.
3. Remove the local override with `git config --unset <key>` and confirm the value with
   `git config --get <key>`.

## Limits

- Evidence is local. CI/CD was pending at capture time.
- Other option-after-key combinations are likely to behave the same, but only
  `--show-origin` with `user.signingkey` was exercised.
