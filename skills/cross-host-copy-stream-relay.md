---
name: cross-host-copy-stream-relay
description: "Stream a file copy whose source and destination are both remote hosts through the invoking host, resume an interrupted copy from the stage size, and never bound a large transfer with a fixed timeout. Use when a copy design would give one command a remote source and a remote destination, when the two ends are on different clusters, or when a tool check proved unreliable in production."
category: tooling
date: 2026-11-23
version: "1.1.0"
user-invocable: false
license: BSD-3-Clause
tags:
  - rsync
  - two-remote
  - stream-relay
  - offset-resume
  - transfer-timeout
  - tool-variant-probe
  - digest-verify
  - scheduler-limit
  - read-only-target
---

# Cross-Host Copy Stream Relay

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-11-23 |
| **Objective** | Copy bytes from a remote source host to a different remote target host, with the invoking host only connecting the two streams, and without a copy-tool rejection or a mid-transfer timeout. |
| **Outcome** | Operational. A pending production cross-cluster copy failed with the one-command design; the relay design shipped and completed the copy. |

## When to Use

Use this entry when:

- A required copy reads from a remote source host and writes to a remote target host, and the invoking host carries the bytes.
- The source and target filesystems are on different clusters, and no node mounts both.
- A copy tool or command in the design has a remote source and a remote destination at the same time.
- The target store is read-only and must stay read-only for outside writers.
- A check proves that a tool exists on PATH, but the needed behavior is variant-specific, for example flags that only one implementation provides.
- A large transfer can run longer than any fixed wall-clock bound, or a previous run timed out before the file ended.
- An interrupted copy can resume from a state file instead of restarting from byte zero.

## Verified Workflow

### Quick Reference

Give the source host and the target host one command each, never one command with two remote endpoints:

```text
# Source host: read from the first missing byte.
tail -c +<stage-size + 1> -- /path/to/file
# Target host: append those bytes to the stage.
cat >> /path/to/stage
# Invoking host: connect the two streams with a pipe or a pump.
# The byte stream has no timeout.
```

Verification steps:

1. Probe the target final name and stage with read-only commands; bound these probes with a short timeout.
2. Derive the resume offset from the existing stage size.
3. Stream the source bytes into the stage.
4. Hash the staged file on the target host and compare the digest with the expected digest.
5. Publish only after the digest matches.

### Suggested Approach

1. **Replace the two-remote command with a relay.**
   An `rsync` call with a remote source and a remote destination fails with
   `The source and destination cannot both be remote.` No byte moves. Run a
   read-side command on the source host (for example `tail -c +N`) and an
   append-side command on the target host (for example `cat >>`). The invoking
   host only connects the two standard streams.

2. **Remove the transfer timeout; keep bounded probes.**
   A fixed wall-clock timeout on the transfer fails any file that is larger
   than the bound allows. Probe commands and the target digest use a short
   bound. The byte stream does not.

3. **Resume from the stage size.**
   Derive the stream offset from the size of the existing stage file. An
   interrupted copy then appends, instead of restarting. Refuse a stage that
   is not a regular file or is larger than the source before any byte moves.

4. **Verify the whole file, not the prefix.**
   A resumed prefix comes from an earlier transfer and is only trusted until
   the target hash confirms the whole file. A corrupt or raced stage fails the
   digest and stays on disk unless the task deletes it.

5. **Verify tool behavior, not tool presence.**
   A presence check cannot find a tool variant that lacks the needed flags.
   For example, the bundled openrsync on one common desktop OS rejects the
   GNU-only `--append-verify` option. Probe the behavior, or design the copy
   so that it needs only commands that every host already has, such as a shell,
   `tail`, and `cat`.

6. **Verify scheduler reachability before relying on Slurm.**
   A scheduler job cannot span two clusters: the source cannot read the target
   store, and the target cannot read the source store. When the heavy
   read/hash work needs a compute node, probe the source cluster for the
   requested account, partition, and QOS before choosing heavy work there. If
   the source cluster offers no usable node — a missing account or QOS, or
   fully allocated nodes — do not invent one. Run only the read-only source
   check on the source login node, and disclose the fallback in the report.
   Keep the heavy destination-side hash on the destination cluster's compute
   node.

7. **Open and close a read-only target store with an exit trap.**
   When the target store is mode 555 and owned by the operator, open it with
   `chmod 755` for the copy and restore it with `chmod 555` at the end of the
   operation, via an exit trap, even on failure. Stage inside the store under
   an owner-private name, digest-verify the stage on the destination compute
   node, publish after the digest matches, and remove the stage by rename or
   link. Restore the store mode inside the same session that changed it.

### Decision Branches

| Condition | Decision |
| --------- | -------- |
| The copy design gives one command a remote source and a remote destination | Replace it with two one-sided commands connected by a stream |
| The source and target are on different clusters, and no node mounts both | Stream bytes through the invoking host; never assume one scheduler job moves both ends |
| The source cluster cannot allocate the requested node (missing account or QOS, or fully allocated nodes) | Run the read-only source check on the source login node, and disclose the fallback; keep the heavy destination-side hash on the destination compute node |
| The target store is mode 555 and must stay read-only | Open it with `chmod 755` for staging and publish; restore 555 via an exit trap even on failure |
| A staged file is corrupt | Verify the target digest before publish; leave the stage on failure by default, or delete it when the task says to |
| The transfer can exceed any fixed time bound | No timeout on the stream; bound only probes and the digest |
| An interrupted copy must not restart | Stream from the existing stage size; refuse an oversized stage |
| A tool exists, but the needed option is variant-specific | Probe the behavior, or remove the variant-specific option |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| One rsync command across two hosts | Build an rsync call with a remote source and a remote destination; expect bytes to move | rsync rejects the call with "The source and destination cannot both be remote."; no bytes move | Use two one-sided remote commands and connect the streams on the invoking host |
| One scheduler job for a cross-cluster copy | Assume one srun or sbatch at the destination cluster covers both ends | The destination cluster cannot see the source filesystem (and vice versa); the job cannot start and the copy never moves | Verify which clusters mount which filesystem before choosing the route; stream bytes through the invoking host |
| Presence check for the copy tool | `require_tool("rsync")` verifies the binary exists before a production copy | The desktop OS shipped openrsync, which rejects the GNU-only `--append-verify` flag; presence does not imply the needed variant | Probe the behavior, or use only commands every host already has |
| Fixed timeout on the transfer | A 3600 second timeout bounded the whole transfer process | A 36 GB copy over the relay exceeded one hour; the timeout aborted a copy whose stage was complete but unpublished | No bound on the byte stream; bound only the probes and the target digest |
| Restart an interrupted copy from zero | Each retry re-ran the full copy instead of resuming the stage | Multihour copies restarted after every interruption and never finished | Resume from the stage size; the resumed prefix is verified by the final digest |
| Staging into a read-only store without a close trap | `chmod 755` ran, then the copy failed mid-transfer and the operation went away | The store remained writable for outside writers after the operation ended | Restore mode 555 via an exit trap inside the same session that changed the mode |

## Results & Parameters

### Configuration

```text
stream.source:  tail -c +<stage-size + 1> -- SOURCE   # runs on the source host
stream.target:  cat >> STAGE                          # runs on the target host
stream.relay:   the invoking host connects the two streams; no timeout
resume.offset:  size of the existing stage file; refuse a non-regular or oversized stage
source.hash:    read-only hash on the source login node when the source cannot allocate
target.hash:    destination-side hash on the destination compute node via the scheduler
verify.digest:  SHA-256 of the staged file on the target host, compared before publish
probes.timeout: short bounded timeout on reads and hashes only
publish:        rename or hard link after digest match; stage removed after publish
target.mode:    555 restored at exit via trap, even on failure
```

### Expected Output

- A two-remote design becomes a two-command relay; the invoking host never runs a copy tool against both ends.
- An interrupted copy resumes from the stage size and finishes.
- The transfer survives files that exceed any probe or hash bound.
- The destination-side digest confirms the whole file; the source-side fallback, when used, is disclosed in the report.
- Publish never overwrites an existing name.
- The target store returns to its read-only mode after publish or after failure.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A cross-cluster administrative image copy on one production deployment | A pending release command failed in production with the two-remote rsync design and a one-hour transfer timeout | The relay design, offset resume, bounded probes, and digest verify shipped with a full TDD record; the merged change passed focused tests, lint, typecheck, and the full CI matrix. Generalized provenance in [notes](cross-host-copy-stream-relay.notes.md) |
| A production cross-cluster image copy (2026-12) | Source and target filesystems on different clusters; a read-only target store | The scheduler-limit fallback and the read-only target directory trap were exercised; the source hash ran on the source login node and the destination hash ran on the destination compute node. Generalized provenance in [notes](cross-host-copy-stream-relay.notes.md) |

## References

- [Slurm Shared-Storage Artifact Relocation](slurm-shared-storage-artifact-relocation.md): single-cluster relocation with promotion and reconciliation.
