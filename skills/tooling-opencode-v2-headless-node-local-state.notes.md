# Notes: tooling-opencode-v2-headless-node-local-state

Supporting evidence for the main entry. Cluster, host, account, and job identifiers are
generalized.

## Observed incident

Headless diagnostic sessions ran inside compute-node scheduler allocations:

- The prompt, launcher script, and final report stayed on shared storage.
- OpenCode data and state directories were placed on node-local scratch for the run.
- The CLI used `--standalone` so the session used a private server instead of the shared background
  service.
- The driver launched the run as an overlap step in a named allocation job. A detached launcher
  kept the step alive after the submitting shell ended.
- The exact step record `<allocation-job>.<step-id>` reached `COMPLETED` with exit code `0:0`, and
  the report artifact was present on shared storage.

On one cluster, the default shared-storage SQLite database returned `Error: Storage is damaged`.
Fresh node-local OpenCode data and state allowed the headless session to start and complete without
touching the damaged shared database or its service.

## Monitoring detail

- The exact step record supplied completion and exit state. The parent allocation record and
  `sacct -X` did not show the overlap step state.
- A process-ID based watcher produced a false stop signal when the tracked PID did not represent
  the step. The step record and report artifact replaced the PID check.
- `squeue` rejected a step format that included `%T`. The exact step query used
  `sacct -j <allocation-job>.<step-id> -P -o JobID,State,ExitCode,Elapsed`.
- The shared prompt was passed to the CLI message argument; the final report was written to a
  shared path before the step exited.

## Limits

- The verified runs used an OpenCode V2 release that supports the global `--standalone` flag and
  the `run --auto` flags. Check `opencode --help` and `opencode run --help` on the installed
  release before reuse.
- The runs did not repair or stop the shared service or database. Recovery of a damaged database
  is a separate authorized operation.
- Node-local scratch is not durable across node failure or cleanup. Only the report and logs on
  shared storage are evidence after the step ends.

## Discovery limit

The local knowledge checkout reported that freshness could not be verified or updated. Duplicate
and open-PR discovery used the current remote default-branch tree and the open-PR list at the
delivery base.

## Broader corpus check

- Searched the merged main skills and open pull requests at the delivery revision for the intent.
  Closest entries: `tooling-opencode-v2-corrupt-db-recovery` covers recovery of a damaged shared
  database; `tooling-opencode-v2-shared-host-service-port` covers service port conflicts and notes
  that service config and registration stay under `HOME`; `scheduled-job-per-host-state-discovery`
  covers selecting per-host application state for scheduled jobs; `slurm-step-lifetime-server-ownership`
  covers keeping interactive servers alive in an allocation. None covers a standalone headless
  OpenCode run on node-local state with exact step verification.
