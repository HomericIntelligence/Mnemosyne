# Notes: side-effecting-script-probe-guard

Supporting evidence for the main skill. Generalized from one live incident;
identifiers are omitted under the privacy rules.

## Incident chronology (2026-10-31)

1. An onboarding shell script for a cluster gateway was being updated so that
   its help text matches the file name the user runs. Operators publish copies
   under versioned names, so the help line was changed to print the invoked
   file from `${BASH_SOURCE[0]:-$0}`, and the header text was made
   location-neutral.
2. Static inspection of the reviewed head showed this order: `set -u` and
   `umask 077`; a check that rejects the operator and root accounts; a check
   that HOME exists and is writable; the option loop (`--root`, `--no-harness`,
   `--help`); then lane detection, log setup, temporary files, and gateway
   reads. The `--help` arm prints one usage line and exits 0 before lane
   detection and before any gateway call.
3. To verify the help branch, one probe piped the whole script into `bash -s`
   with no arguments instead of passing `--help`. The account guard passed
   (the probe ran as an ordinary user), the HOME guard passed (HOME and TMPDIR
   were under a private 0700 scratch directory), the option loop was skipped
   because there were no arguments, and the script started a real enrollment
   (register) against the live gateway.
4. The process was stopped at about 120 seconds, during the first key-request
   wait. The scratch lifecycle journal showed the register operation in
   `prepared` state with the request already published; the scratch store
   received a new key. The scratch directory was quarantined.
5. The account's real saved key still authenticated about four minutes after
   the event (`whoami` returned 0). The recorded risk: a new key request can
   replace the account's active key (a new key revokes the live key). Other
   lanes that share that account key could see 401s; the documented recovery
   is an operator re-issue. No further live runs were made from that lane.
6. The incident record named the operation identifier, the phase, the sandbox
   path, and short key tails as evidence only. No key values were recorded.

## Verification facts observed around the incident

- `bash -n` on the script returned 0.
- `shellcheck` reported one info note that was already present on the previous
  head; the change introduced no new note.
- The digest of the script matched the PR-head digest recorded in the delivery
  record before and after the rebase.
- A help run from an executed copy with a versioned name printed that copy
  name and returned 0 (`bash ./<copy> --help`); a sourced help run printed
  the script's own name and returned 0; a stdin help run
  (`bash -s -- --help < script`) printed the interpreter name because no file
  name exists in that mode.
- The well-formed help invocation exits from the `--help` arm before any
  side-effecting step. The incident probe was not that invocation: it had no
  arguments and therefore never entered the `--help` arm.

## Why the incident happened

The trigger was an invocation that skipped the branch under test: the probe
had no arguments, so the option loop never reached the `--help` arm. The
script's guards were written to protect the host (wrong account, bad HOME),
not to bound side effects. The scratch HOME and umask kept local files inside
the sandbox; the live gateway call was outside that boundary.

## Limits

- One incident on one script. A script that resolves state before its option
  loop can still have side effects before `--help`; read the order first.
- `BASH_SOURCE` is a Bash variable. Other shells need their own source-path
  facility or `$0`.
- Live lifecycle effects differ by service. The account and authority rule is
  the invariant; the exact recovery options belong to the operator.

## Privacy note

Source identifiers (organization, repository, issue or pull-request numbers,
accounts, hosts, record identifiers, digests) are deliberately omitted. The
rules are stated against the general mechanism.
