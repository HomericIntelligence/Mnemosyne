# Notes — release-swap-restart-rendering-workers

Supporting evidence for the main skill. Kept out of normal retrieval.

## Origin

The trigger was a multi-day model bring-up on a GPU serving deployment whose
release is selected through a `venv/current` style symlink. The sequence:

1. A rollout flipped the pointer to a new release. The standing pull/stage
   worker had been running for two days and kept its startup binding.
2. Every stage job the worker submitted ran a hygiene step (a seal/verify
   console script) that resolved against the **previous** installation. That
   installation's context registry no longer listed the deployment, so the
   hygiene step aborted (`set -e`) and the worker published a failed result.
3. The failure was misleading: the expensive part of each stage (a
   multi-hundred-gigabyte download, completing in minutes at high aggregate
   bandwidth) **succeeded**; only the hygiene step died. Three completed
   downloads were discarded by the worker's failure cleanup before anyone
   read the log tail.
4. The log tail named the previous installation's registry path — the
   diagnostic signature. The worker's rendered child jobs embed the parent's
   resolved paths.
5. The pointer flip alone changed nothing (verified twice): the worker's
   bound context has a revalidation that checks identity consistency but
   never reloads the release.
6. `scancel` of the standing worker was denied to the requester (service
   principal ownership); the operator session cancelled it. The keeper
   relaunched the worker under the current pointer.
7. The relaunched worker's stage completed on the first try.

## Crash-preservation branch

During the same incident the relaunched worker died out-of-memory mid
admission — **after** the stage had sealed its artifact but **before** the
failure-cleanup step ran. The staged tree survived. On the next worker
start, the resume path (verify the sealed copy instead of re-fetching) was
available. Practical consequences:

- A dead worker's cleanup cannot run; absence of cleanup is not evidence of
  absence of the artifact.
- The re-run decision must check the staging root for a sealed tree and a
  manifest digest before scheduling a fresh download.
- The manual relaunch carried an explicit memory reservation sized for the
  largest in-process step (stream + hash of a ~12 GB container), because the
  dead worker's default spec had died once already at that step.

## Credential-lifecycle tail (secondary evidence)

After the swap, the user-side CLI began failing authentication on every
call. A rotate request created a lifecycle operation whose finish attempts
then failed with "operation changed" — the wedge was not recoverable from
the requester side. The operator-side verbs (`keys reconcile` — report
stranded ordinary-user credentials and re-issue them; `keys fulfil` — run
one key-request fulfilment pass) are the recovery. Recorded here because the
wedge appeared immediately after the release swap and operator-driven
keeper actions, which suggests the swap path can strand in-flight
credential operations.

## What was ruled out before the restart decision

- Hub-side gating and rate limits (anonymous shard downloads succeeded at
  high speed).
- The rendered child's CLI module path (present in the installation the
  child resolved).
- Disk space on the staging root.
- The requester's source artifact readability (the service-side source
  check returned zero findings, digest verified).

The only consistent discriminator was the installation path embedded in the
child's refusal text.
