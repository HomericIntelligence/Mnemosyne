# Notes: cross-host-copy-stream-relay

Supporting evidence for `cross-host-copy-stream-relay.md`. The
session-level identifiers are deliberately generalized.

## Context

A pending release command copies runtime images from the cookbook pins of one
cluster into the administrative image store of another cluster. The two
administrative roots live on different clusters with different networks and
different filesystems, so the bytes transit the invoking host. Remote access
uses short-lived SSH sessions with per-host logins.

## The failed design that supplied the rules

The implementation built one rsync argv with a remote source and a remote
destination. The production dry run recorded "The source and destination
cannot both be remote." No bytes moved. The same change required GNU-only
flags, so a presence check was not enough: the invocation host carried
openrsync, which rejects `--append-verify`. After a manual relay got one image
across, the timeout defect surfaced: the transfer process ran with a fixed
one-hour bound, a 36 GB image exceeded it, and the run stopped with a
complete but unpublished stage.

## What worked

- The replacement streams two one-sided remote commands through the invoking
  host: `tail -c +<offset>` on the source and `cat >>` on the target.
- The resume offset is the existing stage size, so the next run appends
  instead of restarting.
- The byte stream has no timeout; only the read-only probes and the target
  hashing keep a bounded timeout.
- The target digest is the trust check. The resumed prefix is trusted until
  the hash confirms the whole file.
- The same-node pair check moved from the removed shim into the plan entry
  point, so the invalid configuration fails before any probe.

## Verification record

- RED: the transport-behavior tests failed before the change (missing
  stream-path support, obsolete flag and shim expectations).
- GREEN: the focused image-sync and command-matrix suites passed after the
  change (85 tests).
- Lint clean, formatter clean, and type check clean on the changed files.
- Command-matrix drift check matched the derived surface.
- The full CI matrix passed, including the test shards first and the
  aggregate gate.
- A signer-verified squash merge delivered the change; the tracking issue
  auto-closed from the PR body.

## Failure modes the rules prevent

- A copy that uses one command with two remote endpoints and moves no bytes.
- A production run that requires a tool variant the operator host does not
  have.
- A multihour transfer that dies at a fixed bound with an unpublished stage.
- A retry loop that restarts large copies from byte zero after each
  interruption.

## New variants verified 2026-12-11

The scheduler-limit fallback and the read-only target directory trap were
exercised on one production cross-cluster copy.

### The scheduler-limit fallback

The source cluster did not offer the requested compute node: the account,
partition, and QOS combination either did not exist or left every matching
node allocated. The source-side hash was run on the source login node anyway,
as a read-only operation, and the fallback was recorded in the delivery report.
The destination-side hash ran on the destination cluster's compute node through
the scheduler, and it confirmed the whole file. The confirmation is the trust
check; the login-node read-only check does not replace it.

### The read-only target directory trap

The target store was mode 555 with owner-only write permission. The operation:

- opened the store with `chmod 755` inside one session,
- streamed the bytes into an owner-private stage file,
- hashed the stage on the destination compute node,
- on a digest match, made the file read-only, renamed it into place, and
  removed the stage,
- restored mode 555 via an `EXIT` trap in the same session, even on failure.

The publish happened after the digest match. A digest mismatch removes or
retains the stage according to the task instruction; the trap still restores
mode 555 either way.

### The killed-driver and corrupt-stage variant (2026-12-19)

A second production copy of a large cross-cluster image exposed three
conditions that the first version of the entry did not cover.

- The supervising harness killed the local background relay driver with
  SIGTERM twice. Each time the local driver exited with no output, while the
  remote ends stayed alive: a source-side `tail -c` reader and a target-side
  `cat` writer that held the stage file descriptor open.
- A second resume attempt ran while an orphan writer still held the stage.
  Both writers appended to the same stage. The stage grew to about 45 GB
  against a 37 GB source, with two readers at different offsets, and no
  output named the overlap. A stage in that state is corrupt; it was deleted
  and the copy restarted with one writer.
- The stage size was static for several seconds while the orphan writers
  held it open. That pattern (no growth, live writer on the file descriptor)
  identifies blocked orphan ends.
- Cleanup matched exact process names (`pgrep -x tail`, `pgrep -x cat`) and
  filtered with `/proc/<pid>/cmdline` and `/proc/<pid>/fd`. A remote
  `pgrep -f` or `pkill -f` with the path pattern matched the ssh shell's own
  command line, and the kill loop signaled its own session (exit 255).
- A dry-run plan reported a copy against a target store at mode 555; the
  apply refused when it opened the stage (`Permission denied`). The owner
  opened the store for the copy and restored mode 555 afterward. The final
  single-writer copy was verified on both hosts: equal SHA-256 digest, equal
  size, mode 0444 on the target, and no sidecars.
- A long driver that must outlive a supervisor belongs in a new session with
  an owned log (see `detached-launch-survives-harness-restart`). Where the
  `setsid` binary is absent (macOS), a double-fork launcher that calls
  `os.setsid()` in Python gave the same detachment. A detached driver still
  leaves remote ends behind if it dies.

### What the notes do not record

No hostnames, tenant identifiers, paths, account names, or job identifiers are
kept here. The verification record is intentionally generalized.
