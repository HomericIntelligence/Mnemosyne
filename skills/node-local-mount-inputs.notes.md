# Notes: Node-Local Mount Inputs for Container Runners

Supporting detail for the staging rules in the main skill.

## Measured failure modes

On a host running a container-style runner on a shared, virtiofs-backed filesystem, three failure modes were observed:

1. `-m <worktree-path>:/<target>` — the mount fails with `No such device`. The host filesystem cannot be mounted by the runner, regardless of whether the target exists.
2. `-m <path>:/<target>:ro` — the mount spec is rejected at parse/start time (no target is created), and the runner reports `No such file or directory`. Dropping the mode suffix makes the mount succeed.
3. `-m <file>:/<target>` — a single file source mounts correctly when the runner auto-creates its target; a directory source does not.

The fix is staging: copy the harness and the record into a node-local work dir, mount only the work dir (writable) and the one record or input file (read-only where supported), and leave the host checkout untouched.

## Environment context

- A repository worktree on the shared drive was the initial source for the harness — never the mount source.
- The host filesystem is a network or virtiofs mount; the runner refuses to mount it and reports a filesystem- or mount-type error, not a clean rejection.
- The host checkout stays read-only for the runner; the harness copy inside the work dir is the only mutable input.

## Decision record

- Never pass the host checkout as a mount source. The failure is staging, not a build failure.
- The work dir is disposable; evidence or a cleaned report is copied out.
- A mount that does not start is not a retry target. Copy inputs again, then retry once.

No project names, paths, hostnames, or identifiers are recorded here.
