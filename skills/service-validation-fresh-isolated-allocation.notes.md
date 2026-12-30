# Notes: Service Validation on a Fresh or Temporarily Borrowed Allocation

Privacy-safe supporting evidence for `skills/service-validation-fresh-isolated-allocation.md`.
Source identifiers, paths, job and registration identifiers, configuration
digests, model and recipe names, and host names are withheld.

## Borrowed-allocation cold-boot validation (2026-12-29)

- No free node of the required shape could start a new validation job. The
  validation reused a pre-existing long-running allocation without a cancel or
  restart.
- The test staged a temporary configuration copy and registered one temporary
  private donation through the holder daemon. Each cold boot ran as new steps
  inside the running allocation.
- Three cold boots reached readiness and passed one bounded private smoke
  request. Each test replica stopped after its smoke passed.
- After the third boot, the temporary registration was deregistered. The holder
  daemon drained and exited cleanly. The pre-existing allocation stayed RUNNING
  with only its original wrapper steps.
- The original configuration file was restored and its digest matched the
  baseline. The target pool returned to its baseline state: out of service,
  desired zero, served zero, and the baseline configuration digest.
- An unrelated production pool had the same state, desired count, configuration
  digest, supervisor health, and gateway job before and after the test. The
  served count changed between reads for normal traffic reasons; configuration
  and state were unchanged.
- All new client and administration commands ran as overlapping scheduler steps
  inside a running allocation. No job restarted.
- Retained rotating step logs were about 150-160 KiB each after teardown, larger
  than the earlier 64 KiB head-only cap. Each remained readable and contained
  the readiness and teardown tail.

## Duplicate-check context

Near-miss candidates in the merged corpus and why this amendment is needed:

- `service-validation-fresh-isolated-allocation` covered fresh allocations and
  reuse of an existing endpoint, but it did not give a branch for when
  available capacity is full with an authorized long-running allocation, or
  for restoration of a shared configuration and pool baseline.
- `pool-down-drains-donation-holders` covers a pool down that drains holders;
  it does not cover adding and removing one private temporary registration
  while keeping a running job intact.
- `host-bound-admin-cli-overlap-step-release-tree` and
  `slurm-nested-step-gpu-overlap` cover overlap-step sizing and device sharing,
  not the temporary capacity and baseline-restoration contract.
- `two-party-live-test-inside-donor-allocation` covers distributed rank
  coordination in two time-limited batch allocations.
- `bounded-startup-log-head-and-tail` covers the log collector bounds; this
  session verified retained logs after teardown as gate evidence.

Open pull requests at the delivery base were inspected. None changed the
selected canonical entry. Nearby open entries covered isolation prechecks,
log rotation, and administrator subcommand execution identity, and did not
cover this temporary-borrow and baseline-restoration intent.

## Verification limits

- The local knowledge checkout could not be refreshed by the delivery helper.
  The change was prepared from the current upstream default-branch commit and
  checked against open pull requests available at that time.
- The source session ran the borrowed-allocation path; no second rehearsal ran
  in the knowledge worktree. The evidence is bound to the generalized rules
  above.
