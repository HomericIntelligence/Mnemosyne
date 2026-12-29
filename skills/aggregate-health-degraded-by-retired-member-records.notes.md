# Notes: aggregate-health-degraded-by-retired-member-records

Supporting evidence for the main skill. Generalized from one production incident; no host, repository, issue, or path identifiers.

## Measurements from the source incident

- Aggregate record: `state: "stale"`, `ready: false`, `last_success` recent (about 8 seconds before the read), `last_failure: null`, `missing_workers: 0`, `worker_count: 8`. Note: the incident payload used `missing_workers`; the generalized guidance uses `missing_members`.
- Runtime directory: 13 member telemetry files for one generation digest. 8 files had live process IDs; 5 files had dead process IDs (verified with `kill -0` and `ps`).
- The 8 live members each reported their own state as `fresh`, age about 19 seconds, no failure. The dead members' last recorded state was also `fresh`; their files stopped updating 10 to 12 hours before the check while the aggregate file kept being rewritten every 0.25 seconds.
- Three live members had been replaced during the generation (start times later than the generation start), which is why dead files coexisted with a fully staffed pool.

## Code-level findings (generalized)

- The retention store is an in-memory dictionary keyed by member instance identity. It is filled from the member files on every collection cycle and never evicted during the generation. Retained records are re-emitted through the retirement transform on every cycle, so deleting the files does not stop the emission.
- The retirement transform hard-coded `state: "stale"` on the retained record and zeroed the live gauge (intentional: the gauge dies with the process), while keeping the cumulative rejection counter.
- The aggregate state rule was worst-of across all records: `if any(state == "stale"): state = "stale"`. One retained record therefore set the pool state for the whole generation lifetime.
- The missing-member count was `max(0, expected - len(all_records))`, including retained records. A short pool was masked: dead records inflated the record count to the expected size.
- The forced stale stamp dated from a September 2026 feature commit that predated the worker-replacement behavior; the poisoning was latent until workers were replaced inside a generation.

## Fix shape (applied and merged)

- Retirement transform marks the record (`terminal_worker: True`); the marker is in-memory only and never reaches member files or the aggregate payload (fixed key set).
- The aggregate function takes the live records for state, missing count, and last-seen fields; an optional retained list contributes only the cumulative rejection sum.
- The merge seam splits live and retained records by the marker, not by list position.
- Behavior tests: (a) 8 live fresh records plus 1 retained record report `fresh`, ready, missing 0, and the rejection total includes the retained record's final counter; (b) 1 live record of 3 expected reports `stale`, not ready, missing 2.
- Independent review confirmed: no consumer of the aggregate state changed behavior unexpectedly; the marker cannot leak to disk; counters stay monotonic; older running generations are unaffected because aggregate files are generation-digest namespaced and readers pair with same-generation writers.

## Diagnostic commands that worked

```bash
# Aggregate record and cause fields (health route data only; no credential needed).
curl -sS http://127.0.0.1:<gateway-port>/healthz | jq '{key_sync, key_sync_last_error, auth: .auth.degraded}'

# Per-member liveness against the member record names.
for f in proxy-telemetry.*.json.worker-*.json; do
  pid=$(printf '%s' "$f" | sed -E 's/.*worker-([0-9]+)\.json/\1/')
  kill -0 "$pid" 2>/dev/null && echo "live: $f" || echo "retired: $f"
done

# Confirm the contradiction: live member state vs aggregate state.
jq '.key_sync | {state, age, last_success, last_failure}' <live-member-file>
```

## Limits

- The original report predates the fix verification window; criterion "no degraded lines for consecutive 300-second windows" closes only after the fixed release deploys to the affected production.
- PID liveness checks can misread a reused process ID as alive; this is pre-existing and out of scope of the aggregation fix. Binding liveness to process start time would close it.

## Quiet member case (2026-12-29)

A status page for queue lanes used the oldest lane time over a 15-minute window as the cluster's observation time. A replay of one day of stored 5-minute rollups showed many samples that read as down while some lanes still reported. The fix used the newest time, limited sums to fresh rows, and reported the stale count as a degraded reason. The replay covered queue lanes only.
