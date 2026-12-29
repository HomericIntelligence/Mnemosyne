# Notes: Git Config Binary-Path Sweep After a CLI Install

Supporting evidence for the main skill. All identifiers are generalized; no host,
account, or repository names are stored here.

## Session evidence

An isolated Linux host needed the GitHub CLI (`gh`) for git and pull-request
work. The host had no usable `gh`: a `which gh` result from a different shell
context named a path under another home directory that did not exist in the
current environment.

Steps and results, in order:

1. **Install without root.** `apt-get` and `snap` both required a password.
   Downloaded the official release tarball for the host architecture, verified
   its SHA-256 against the checksum file published with the same release, and
   installed the binary into the user-local bin directory that was already on
   `PATH`.
2. **Tool-level checks passed.** `gh --version` reported the new version.
   `gh auth status` showed an existing valid login; the login was reused, not
   recreated. No credentials were changed.
3. **Git-level check failed.** `git fetch --all --prune` failed. The global git
   configuration held `credential.https://github.com.helper` with two values:
   an empty reset entry and an entry with an absolute path to the old system
   location of `gh`, where no binary existed.
4. **Fix.** Updated the second entry to the absolute path of the new binary and
   kept the empty reset entry. `git fetch --all --prune` then completed.
5. **Sweep.** `git config --show-origin --list` plus greps over shell startup
   files, the tool configuration directory, and the repository configuration
   showed no other reference to the old path.

## Decision detail

- **Absolute path over `PATH`-relative.** The config originally used an
  absolute path. The replacement kept that form because the git process does
  not reliably inherit the interactive shell `PATH`. A `PATH`-relative helper
  command is an option only when the git process environment is known.
- **Literal `~` not used.** Git does not expand `~` in helper values itself.
  The absolute path and `~/.local/bin` name the same binary when `$HOME` is the
  user home.
- **Empty reset entry is intentional.** The first empty `helper` value clears
  inherited helpers. Removing it would change which helpers git tries.
- **Verification bound to the operation.** The fix was accepted only after the
  failing git operation itself succeeded, not after `which gh` resolved.
