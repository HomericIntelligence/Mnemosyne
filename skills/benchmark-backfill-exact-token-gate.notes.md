# Notes: Benchmark Backfill Under Exact-Token Gate

Supporting evidence for [benchmark-backfill-exact-token-gate.md](benchmark-backfill-exact-token-gate.md).
All identifiers are generalized. This file excludes internal paths, host names,
cluster names, job identifiers, model names, and project names.

## Evidence summary

- Historical repair records that passed an earlier, less strict validator
  requested the canonical point counts (for example, an input and output pair
  that sums to the full context length). At the servable boundary one serving
  runtime served a fixed reserve fewer completion tokens than requested. A
  second runtime served the exact requested count.
- A rerun under the current validator with the historical request counts
  produced completed results whose persisted per-request stream flag was false.
  The validator reason was that the server token usage differs from the
  workload. The archive health check reads the persisted per-request flag, so
  those results would not archive.
- The result payload contained recorded server usage (prompt and completion
  counts) of passing siblings. Passing siblings for the same configuration and
  workload shape reported identical usage counts. Setting the rerun request
  counts to those usage values produced results that satisfy the exact-token
  comparison.
- An in-memory relaxed qualification wrapper in the repair runner changed only
  the transient result used for ingestion. The persisted result payload kept
  the false stream flag. Verify the persisted payload.
- Most pruned partial points came from single probes at concurrency levels above
  the verified maximum found by the completed search. They were not missing
  data points. Only gaps at or below the verified maximum (plus points with
  fewer than the required run count from interrupted or failed runs) were
  candidates for rerun.
- Before a rerun, failed slot directories whose persisted passed flag was false
  were moved to a dated quarantine path with a recorded manifest. The rerun
  ingest tool refuses to write to an existing destination path.

## Example checks

- Passing sibling selection: same configuration and workload shape, persisted
  per-request passed flag true. Extract usage counts from the recorded response
  stream. Require that all passing siblings agree before you write manifests.
- Post-run verification: read the persisted result JSON. Require the
  per-request passed flag to be true and the usage counts to equal the request
  token counts. Do not accept the runner exit receipt or the qualification
  wrapper alone.

## Related checks

- Scheduler success state does not prove payload validity. See
  [slurm-batch-job-result-verification.md](slurm-batch-job-result-verification.md).
- Gate strictness can differ between the validator version that produced
  historical results and the current checkout. Confirm which gate reads the
  persisted flag before you prepare reruns.
