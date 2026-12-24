# Notes: Bounded Startup Log Head and Tail

Supporting evidence for `bounded-startup-log-head-and-tail.md`. Project
names, host names, repository names, issue numbers, and internal paths are
omitted or generalized.

## Observed failure

A scheduled service daemon captured each replica start step's standard error
into a file limited to 65,536 bytes. The collector kept only the first bytes
and stopped recording at the limit.

Several long starts filled that cap in their first minutes. The retained head
ended at a partial line during startup, so the record could not show weight
load completion, cache initialization, readiness, or the later error. In
separate troubleshooting, the same cap prevented a startup investigation from
seeing the stage after memory-pool initialization and made a slow start look
the same as a stalled start.

The head-only choice was intentional: it kept early launch errors. It lost the
later evidence that a long start needs.

## Correction

The collector kept the same 65,536-byte total limit and split it into:

- 32,768 head bytes at offset 0, written once from the first output;
- 32,768 tail bytes, rewritten after each read from a fixed offset with seek,
  write, and truncate.

The reader always drains the child stream. A failed file open or write does not
stop the reader, so the child cannot block on a full pipe. A quiet step keeps
its last tail. The log file is created with mode `0600` and no-follow and
close-on-exec flags.

## Validation evidence

Focused behavior tests passed for:

- short output and byte order;
- exact head and tail limits;
- a readable mid-stream tail while the writer is still open;
- a write failure where the stream still drains;
- output larger than the pipe capacity without a deadlock.

The limit outside the tests: these checks prove the collector's file and stream
behavior. They do not prove service readiness; that still requires a service
probe as in the readiness entry.
