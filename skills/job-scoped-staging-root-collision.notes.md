# Notes: job-scoped-staging-root-collision

Privacy-safe evidence for the main entry. All identifiers (hosts, job numbers,
user names, deployment paths, model names) are generalized.

## Source incident

- A production serving deployment on a Slurm cluster ran a multi-replica lane
  that colocates replicas of one checkpoint in a single scheduler job
  (exclusive node, 8 GPUs, two replicas of 4 GPUs each).
- Each replica loaded the same ~306 GiB safetensors checkpoint (62 shards) and
  staged it from a parallel filesystem into node-local scratch before load.
- The second replica slot failed 6 of 6 launches across several hours; each
  failure came 40-90 s after launch. The service retried roughly every 7-8
  minutes, and each retry re-staged the full checkpoint.
- Log signature of every failure: four `FileNotFoundError` lines for
  `window-0000/00000-model-00001-of-00062.safetensors` under a scratch root of
  the form
  `sglang-lustre-stage-<uid>-<jobid>-<sha256(realpath(first shard))[:12]>`,
  then `Received sigquit from a child process`, a process-tree kill, and a
  scheduler step exit of 137.
- After a failure the scratch root contained only `window-0002` and
  `window-0003` — the windows of the surviving replica. The deleted windows
  belonged to the failing replica.
- The surviving replica logged the staging-enabled line exactly once (tensor
  rank 0); the failing replicas never logged it, consistent with losing the
  race before their first staging pass completed.

## Code shape that produced the collision

From the patched loader (a downstream patch of the open-source sglang
`weight_utils.py` that adds Lustre→node-local staging; the patch reached
engines through a runtime overlay, so every image carried it):

- Stage root:
  `tempfile.gettempdir()/sglang-lustre-stage-{uid}-{run_id}-{sha256(realpath(first shard))[:12]}`
- `run_id` resolution order: `SLURM_JOB_ID`, then `MASTER_PORT`, then ppid.
  The first element is shared by every replica the job launches, so all
  replicas of one job derived one root.
- `__init__` (local rank 0 of each replica): `shutil.rmtree(stage_root)` then
  `makedirs`.
- `before_file`: deletes the previous window directory before staging the next.
- `close()`: removes the whole root.

Net effect: rank-0 startup of replica N deleted the staged windows that
replica N-1 was reading; the final `close()` of whichever replica finished
first removed the root under the other.

## Why normal deployments masked it

- Pool replicas each run in their own scheduler job, so the job-scoped key
  never collided there.
- Any lane that colocates replicas of one checkpoint in one job hits it, as
  would data-parallel ranks sharing an allocation.

## Fix requirements recorded in the work repo's bug report

1. Two replicas of one checkpoint inside one job each complete load and serve.
2. The staging root is unique per writer, or the space is partitioned per
   writer, so one writer's startup or cleanup cannot remove another writer's
   files.
3. A writer removes only its own windows; the shared root goes only when no
   other writer remains (or never; per-writer roots die with the writer).
4. Behavior-first test: two loader instances sharing the run id and the
   checkpoint load concurrently and both complete; their stage roots differ.
5. A failed replica's relaunch does not delete the serving replica's staged
   shards.

## Knowledge-corpus checks performed (2026-12-07)

- Resolved checkout: HomericIntelligence/Mnemosyne, branch main, revision
  7296ef1138c7942e11ff8dc17fb4224023e64db0, clean. Freshness could not be
  verified (fetch timed out); the lesson is bound to the recorded revision.
- Selector scan grouped by intent; closest merged entries inspected:
  `architecture-threadsafe-cache-per-key-locks` (in-process cache locks and
  TTL, not on-disk scratch or cross-process cleanup),
  `architecture-shared-cache-repo-key-lock-vs-threadlocal` (cache-type
  planning discipline), `concurrent-reader-observes-half-configured-artifact`
  (publication order and atomic rename). None covers a job-scoped scratch root
  that concurrent writers clear, so the intent is materially distinct.
- Open pull requests enumerated; none adds or amends a skill with this intent.
