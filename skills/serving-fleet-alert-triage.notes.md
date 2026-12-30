# Notes: serving-fleet-alert-triage

Supporting evidence for the main entry. The identifiers of clusters, models, hosts, accounts, and
jobs are generalized.

## Observed incident

A pasted alert list named models served by a two-cluster accelerator fleet. The first cluster
checked hosted only a subset of the listed models; the other listed models existed on the second
cluster. Several models on the first cluster were intentionally at desired zero or decommissioned,
several pools had desired replicas waiting for scheduler capacity, and one pool failed every start
with the same earliest initialization error.

The second cluster hosted the full list. Its current state divided the rows into:

- deliberately off pools with `desired=0`;
- pools with desired replicas and pending jobs blocked by scheduler priority or a group node cap;
- a pool with a positive desired count that failed every start with a launch-time weight-format refusal;
- serving pools whose ready count was lower than desired because replacements were pending;
- alert rows whose ready fraction, throttled device count, or accelerator error count did not match
  the current raw samples.

## Evidence limits

- The rollup database query timed out, so an exact request error rate was not available. Raw proxy
  and scheduler samples covered only the final short window.
- Cumulative rejection and queue-full counters were large, but they were totals, not rates. The
  final window showed no new rejections for the inspected models.
- One pool status projection showed zero ready and a nonzero served count while public status and
  the gateway showed ready replicas. The projection was treated as stale, not as proof of outage.
- Accelerator throttle counts in the alert were lower than the current raw sample, and the alert's
  accelerator error count was not confirmed in the current window. The alert values were treated
  as historical rollups.

## Method detail

- The inspection was read-only. No services, jobs, or node states were changed.
- Per-model rows were checked against desired state, in-service state, ready counts, scheduler jobs
  and reasons, and earliest launch errors. Deep single-pool diagnosis was deferred to
  `serving-pool-replica-outage-diagnosis`.
- Fresh public status and raw node samples were read after the alert rows, so stale rollup values
  did not become the report's current values.

## Discovery limit

The local knowledge checkout reported that freshness could not be verified or updated. Duplicate
and open-PR discovery used the current remote default-branch tree and the open-PR list at the
delivery base.

## Broader corpus check

- Searched the merged main skills and open pull requests at the delivery revision for the intent.
  Closest entries: `serving-pool-replica-outage-diagnosis` covers deep single-pool outage
  diagnosis; `service-down-report-triage` covers one service-down report; `fleet-model-smoke-validation`
  covers live smoke requests across clusters; `dashboard-health-evidence-completeness` covers
  dashboard evidence design. None covers triage of a mixed multi-cluster alert list into absent,
  intentional-off, capacity-blocked, launch-defect, telemetry-mismatch, and serving-loss rows.
