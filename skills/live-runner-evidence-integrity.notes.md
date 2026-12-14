# Notes: Live Runner Evidence Integrity

Supporting evidence for `live-runner-evidence-integrity.md`. The main skill
carries the decision rules; these notes carry the bounded session evidence.
Account names, host names, and infrastructure paths are generalized on purpose.

## Verified session outcomes (2026-12-11, v0.4.x load matrix and command matrix, ordinary user account)

### Environment

- Subject: a public release-process runner that derives a leaf-command
  surface, executes one invocation per non-mutating row of one account
  class, and publishes one JSON record plus a Markdown table at the end.
- A run wrapper for the project environment changes `PATH` by prepending
  the project checkout to the search path.
- The record writer re-owns the published file to the operator/administrator
  group. The executing account was not a member of that group.

### Failure 1 — wrapper shadowing

The default invocation (`uv run <runner>`) let the wrapper select the
project checkout's dev-built console script. The runner's derived
surface still matched the reviewed policy (derived surface vs. baseline:
same leaf counts), so the run looked valid, but the binary was the dev
build, not the installed release client. The dev-built client reported
`unpublished` instead of the release commit, and the rows were attributed
to the release candidate that was not the subject.

Disposition: pin the run to an explicit absolute `PATH` landing on the
installed client and verify `<binary> version` names the candidate before
any row. The rerun then resolved the installed client and reported the
release commit.

### Failure 2 — privileged publish stage

The plain `--run` path collected every verdict in memory and then crashed
in the record writer:

```console
Traceback (most recent call last):
  ...
  File "<runner>", line N, in _run_matrix
    document = write_run_records(args.records, records, header=header)
  ...
  File "<record-writer>", line N, in _atomic_write_core_json
    os.fchown(stream.fileno(), -1, administrator_gid())
PermissionError: [Errno 1] Operation not permitted
```

The rows had executed by that point, but the table was rendered only
after the write, so every verdict was lost. The rows were re-run through a
small in-memory driver that reused the runner's own surface/policy/row/
record helpers, skipped only the privileged publish stage, and rendered
the table to stdout — the exact same rows and verdicts, with the publish
failure reported separately.

Result: the rerun reported 6 passes, 1 designed refusal (a non-mutating
row that the gateway denied to an ordinary user credential with HTTP 403
and named the admin action), 5 deferrals for missing operator-supplied
option values, and 19 mutating rows deferred by design — all rendered
without touching the record writer.

### Confirmed facts from the same session

- The row set itself ran: every verdict in the rerun was computed from a
  real subprocess invocation of the intended installed client.
- The record stage was not reached. No record was written; the boundary is
  the group transfer, not the rows.
- Relaxing the ownership check to force the write was not attempted and is
  not an acceptable fix; the publish stage was reported as a separate fact
  in the session report.
- Row 1 (eligible load) wrote a live immutable request and a seven-day
  hold; the cleanup path for that hold was operator-only and was reported
  as outstanding, not fabricated.

## Worked example of the evidence-capture driver

One bounded driver reused the shipped runner's own helper functions (surface enumeration, policy loading, row selection, row execution, record classification, and table render) and skipped only the final record
publish. It was not a reimplementation of the runner and changed no
runner behavior. The same discipline applies to any in-memory evidence
capture: reuse the shipped helpers, do not fork the logic, and never
fabricate a record.

## Privacy screening applied

- Account and host names generalized ("ordinary user account", "operator
  group", "installed client").
- Repository and infrastructure paths generalized.
- Release identifiers kept as public repository references (the public
  tracker and public source identifiers, consistent with corpus
  precedent).
- No API key material, credentials, or per-user paths.
