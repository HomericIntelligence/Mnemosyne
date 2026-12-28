# Notes: Serving-Pool Simultaneous Replica Outage Diagnosis

Privacy-safe supporting evidence for `skills/serving-pool-replica-outage-diagnosis.md`.
All coordinates are generalized. No project names, model names, node names, job
identifiers, or internal paths are recorded here.

## Source incident

A production GPU model-serving fleet runs each model as a pool of engine
replicas. Each replica is a multi-node scheduler allocation. A two-tier
placement contract applies: the protected replica floor runs on a
high-priority partition and QoS owned by the serving account; surplus,
demand-driven replicas run on a preemptible low-priority partition and QoS
owned by a different account.

## Timeline shape (whole-pool loss)

- T0: replica A of the affected pool failed after three days of uptime.
- T0+2m: replica B failed after three days of uptime. The pool reported zero
  of two replicas ready.
- Both allocations showed state FAILED with a nonzero exit code.
- Each replica's engine log ended with the identical unhandled application
  exception, raised from the engine's multimodal prefill path when a request
  carried aggregated vision-encoder inputs. The second replica's log showed
  the exception more than once, which is consistent with the same request
  class being retried against the surviving capacity after the first crash.
- The scheduler did not report NODE_FAIL for either allocation. Replacement
  jobs later started on nodes of the same hardware class without incident.

## Recovery timeline shape

- T0+2m: a replacement job was submitted to the preemptible tier. It started
  almost immediately on the nodes freed by replica A and was preempted seconds
  later.
- T0+22m and T0+30m: two more preemptible-tier replacement jobs started and
  were preempted within seconds to minutes of their starts.
- The three jobs were requeued by the scheduler and then sat pending for
  about two hours. Final accounting for each showed no start time and no node
  list, while the job log files showed the earlier brief runs and the
  preemption banners. This is the requeue accounting trap.
- During the same window, a preemptible-tier replica of a second pool and a
  preemptible-tier replica of a third pool were also preempted. The event was
  a reclamation wave on the preemptible tier, not a wave of independent
  failures.
- About T0+2h04m: the pending jobs were cancelled and new floor-replica jobs
  were submitted to the protected partition and QoS. They started within one
  minute, completed engine startup, and registered with the gateway.

## Why the sibling-pool check matters

The sibling pool that serves the same model in a different precision loads the
same engine model-definition code. It stayed up only because client traffic
for the failing pool is routed by model name. One request with the poison
characteristic, sent to the sibling pool, produces the same crash there. The
engine-side correction (request validation, or splitting the aggregated
encoder inputs before the failing call) protects every pool at once.

## Duplicate-check context

Near-miss candidates in the corpus, and why they do not cover this lesson:

- `slurm-walltime-expiry-outage-diagnosis`: single-job disappearance near the
  time limit; the drain-versus-crash branch. It does not cover the
  simultaneous multi-replica trigger, the identical-exception correlation, or
  the recovery-placement audit.
- `slurm-memcg-oom-kills-cross-filesystem-copy`: SIGKILL attribution for a
  memory-cgroup event; a different signature and workflow.
- `serving-lane-zero-floor-demotion`: capacity-policy change workflow, not
  outage diagnosis.
- `cluster-endpoint-incident-reproducer-validation`: reproducer artifact
  hardening, not outage classification.
- Open pull requests at the delivery base: an unrelated batch-job
  result-verification entry and an unrelated report-metric entry. No overlap.

## Startup-failure evidence (2026-11-07)

A later session on a production GPU serving fleet saw two pools whose replicas never registered.
Each case had a deterministic cause that repeated on every submission.

- Missing mount source. Every replica of one large pool ended FAILED after about seven
  minutes. The first error in the lowest-rank log was a container-runtime mount failure:
  the launch spec bind-mounted three runtime overlay directories, and the overlay root on the
  new lane was empty. The pool failure breaker tripped after three identical failures. The
  original overlays still existed under an older team path. A checksum-verified copy into the
  lane's overlay root, plus a breaker reset, let the next replica start and serve a real
  completion after a load time of about forty minutes.
- Engine argument conflicts. One pool failed three times in a row with a different error each
  time: the prefill backend needed an fp8 cache type; the decode backend needed a bf16 cache
  type on this platform; a third backend did not support the cookbook's index setting. Each
  run took between four and thirteen minutes, because the engine verified the checkpoint before
  it checked flag combinations. The session fell back to the one combination that matched a
  benchmark row.
- The supervisor summary line "rank 0 exited first with status 137" appeared in each failure.
  It reports the kill of the remaining processes, and the cause was in the rank log above it.
- A waiting job's rendered launch spec (`scontrol write batch_script`) showed the flags and
  mounts before it used a node.

## Amendment record (1.1.0)

- Disposition `amend`, version 1.0.0 to 1.1.0, on the same canonical entry.
- New decision value: the startup-failure branch (first error of the lowest-rank log, missing
  mount source, engine argument conflict, breaker reset after the fix, one-replica proof) and
  one failed attempt (one flag change per resubmission).
- Duplicate search: no open pull request changed this entry; the corpus has no other entry for
  container mount sources or engine argument conflicts.

## Distributed-startup and validator-parity evidence (2026-11-12)

A later multi-node validation effort moved several maintained recipe variants to one engine
image. The active recipe contained an explicit opt-in for checkpoint-supplied custom loader
code. Three inactive qualification recipes for the same loader omitted the corresponding recipe
field and engine argument. Their inactive routing status did not remove that launch requirement.

The shared canary log ended with a distributed rendezvous timeout of about ten minutes. That
timeout initially hid the useful ordering evidence. Per-node logs showed an earlier model-loader
refusal to execute checkpoint-supplied custom code without the opt-in. The affected rank exited
before it opened its rendezvous endpoint; its peers then waited until the timeout. Parallelism
differences were not the primary cause.

The validation scripts also constructed a launch command from only part of each recipe. They
omitted some per-cluster arguments and environment values, so a canary could test a configuration
that differed from production. The repair derived global and per-cluster arguments, environment,
served name, port, and topology from the recipe and wrote one engine log per node. The loader
opt-in repair covered every maintained variant with the same requirement.

Focused recipe, rendering, validation, and image-capability test suites passed after the repair.
Complete live revalidation of the final scripts had not run when this lesson was captured: the
jobs waited for shared scheduler capacity. The evidence therefore supports the causal diagnosis,
the recipe corrections, and the validator-contract correction. It does not claim a successful
final boot matrix.

Decision value beyond the earlier startup branch:

- A distributed rendezvous timeout is not a root-cause classification. Search all node or rank
  logs for an earlier initialization failure before investigating topology or fabric.
- The lowest-numbered rank is not necessarily the first failing rank. Per-node logs and causal
  ordering replace that shortcut.
- A canary must consume the same complete declarative launch contract as production. Do not
  infer production behavior from a hand-copied subset of its arguments and environment.
- Audit maintained inactive qualification variants when a loader requirement changes. Routing
  status does not change what the engine needs to load the checkpoint.

## Amendment record (1.2.0)

- Disposition `amend`, version 1.1.0 to 1.2.0, on the same canonical entry.
- New decision value: earliest-error causality across distributed ranks, custom-loader opt-in
  classification, recipe-derived canary parity, and coverage of maintained inactive variants.
- Delivery base: `ae987be0b6739bf340e2080dcf7e183895d355d1` of the knowledge repository.
- Duplicate search: no open pull request changed this canonical entry. Open candidates covered
  inert engine flag families and service-down triage; neither covers distributed rank causality
  or recipe-derived validator inputs.
- Privacy review: model and project identifiers, issue and job identifiers, infrastructure
  paths, hostnames, and exact operational identifiers are omitted. No secret, credential,
  regulated record, or erasure-requested material appears in the selected current or prior
  content inspected at the delivery base.

## Amendment record (1.5.0)

- Disposition `amend`, version 1.4.0 to 1.5.0, on the same canonical entry.
- Trigger: a multi-node replica launch ended in an unhandled distributed-initialization error.
  The error message named a diagnostic flag, and the per-rank logs did not contain the
  underlying cause.
- Decision value added: add the named flag to one isolated development launch only; read the
  first underlying cause from the verbose trace; keep the flag out of the production recipe
  and out of the fix; re-stage the development lane from clean fixed source before using it
  as proof.
- Supporting evidence: the verbose trace named a missing shared library used for topology
  resolution. A direct host-file mount was refused as an unapproved mount source. A read-only
  copy staged under an approved artifact root resolved the failure. The clean fix carried only
  the artifact mount and the loader path.
- Delivery base: `71dbe93d2d375236feaca6760e53e37e9bb3bb44` of the knowledge repository.
- Duplicate search: no open pull request changed this canonical entry. The nearest entries
  covered startup-failure classification from existing per-rank logs and canary parity with
  the production recipe; neither covered instrumenting one isolated lane when the error itself
  names the missing diagnostic flag.
- Privacy review: project names, model names, node names, job identifiers, internal paths,
  hostnames, and issue numbers are omitted. The library class and the artifact-root rule are
  described generically. No secret, credential, regulated record, or erasure-requested material
  appears in the selected current or prior content inspected at the delivery base.

## Requeue-versus-preemption evidence (2026-11-23)

Three multi-node replicas of one serving pool left RUNNING and returned to PENDING
under the same job IDs at the same second. The current records showed `PENDING`,
`Reason=Priority`, `Restarts=2`, `RunTime=00:00:00`, and `PreemptTime=None`.
`scontrol show job` and `sacct` without `--duplicates` showed only the reset
record. The service logs were not readable to the operator.

`sacct --duplicates` showed that each prior incarnation ended `PREEMPTED` at
the same second that several one-node jobs in a higher-tier partition started.
The two partitions covered the same full node set and differed in priority tier.
The jobs that started on the freed nodes were in the low-tier partition and
started about one minute after the preemption. They were occupants, not
preemptors. The controller log was root-only, so the exact preemptor identity
was not available. The start-time match and the partition tier comparison
established the preemption wave.

The first analysis classified the event as an explicit requeue. It used only the
current record and the victims' partition. That classification was wrong.
`sacct --duplicates` and the cross-partition start-time comparison corrected it.

## Amendment record (1.6.0)

- Disposition `amend`, version 1.5.0 to 1.6.0, on the same canonical entry.
- Trigger: a running job returned to PENDING under the same job ID, and the
  current record hid the prior terminal state.
- Decision value added: read each prior incarnation with `sacct --duplicates`
  before you classify the cause; a prior `PREEMPTED` state is direct evidence of
  scheduler preemption; compare every partition that shares the node set, because
  a higher-tier preemptor can be in a different partition; the jobs that start on
  the freed nodes later are occupants, not preemptors.
- Supporting evidence: three serving replicas returned to PENDING at the same
  second. Their prior incarnations ended `PREEMPTED` when higher-tier jobs
  started. The later occupants were in the low tier and started about one minute
  later. The service logs were not readable. See the section above.
- Delivery base: `b832e3a8b86af5ee31d0186f4f1ceda9fb321807` of the knowledge repository.
- Duplicate search: no open pull request changed this canonical entry. The nearest
  merged entries covered drain-versus-completion classification and preemptible
  capacity accounting; neither covered the hidden prior incarnation or the
  cross-partition preemptor check.
- Privacy review: project names, model names, node names, job identifiers, account
  names, user names, internal paths, and hostnames are omitted. The counts and
  scheduler fields are described generically. No secret, credential, regulated
  record, or erasure-requested material appears in the selected current or prior
  content inspected at the delivery base.

## No-job-created branch: supporting evidence (v1.7.0)

A production pool sat at zero live replicas for three days after a hot swap. Three holder jobs were RUNNING and accounting showed no failed job. The supervisor log held four repeating refusals, each hundreds of times: a cookbook that could not be read under the retired model name, "no config entry", a replica "not issued" because the pool had no registered artifact, and "holder does not serve yet". The release tree shipped the cookbook only under the renamed model. The administrative status for the retired name failed with "not configured"; the status for the renamed model reported a release pin. The source branch already used the new name in its context and alias table, so the fix was a release, not a source change.

## Running-but-idle evidence (v1.8.0)

A donated production replica stayed RUNNING for many hours. A control daemon
held the allocation, renewed the lease on a regular interval, and never marked
the replica failed. The health route answered 200 on every poll and returned an
empty body. GPU monitoring showed zero compute and roughly 80 percent memory
held. The engine log was capped at the head (about 64 KB) and stopped at the
final graph-capture pass; it showed a data-race warning and a kernel-invocation
warning from the same speculative-decoding overlay on both launches. The engine
never served.

The first engine generation hung about 22 hours. The control daemon
auto-relaunched the same recipe after the first engine was stopped, and the
second hung in the same place at the same capture stage. Restarting the
replica does not clear the hang; it recreates it.

The health route answering 200 is misleading: the HTTP server stays live while
the engine never serves. A scheduler RUNNING state plus a 200 health answer is
not "serving". The classification used the scheduler record, the GPU monitor
(compute, memory), and the engine log head. The correction removed the
offending speculative-decoding overlay family, then the live allocation was
relaunched and a real completion proved the fix.

## Amendment record (1.8.0)

- Disposition `amend`, version 1.7.0 to 1.8.0, on the same canonical entry.
- New decision value: classify a RUNNING-but-idle replica as a deterministic
  startup hang from scheduler state, GPU monitor evidence, and the engine log
  head; do not restart-loop (the daemon relaunches the same recipe); remove the
  offending speculative-decoding overlay; get a fresh independent review; merge;
  relaunch; prove one real completion. A health route 200 with an empty body is
  not proof of serving.
- Supporting evidence: a donated replica stayed RUNNING for hours with a daemon
  renewing the lease, zero compute, high memory, and an empty-body health 200.
  Both engine generations hung at the same capture stage. The log cap hid the
  tail. The daemon auto-relaunch reproduced the hang, so no restart was used.
- Delivery base: `2dbf20306e9983b0f0f51f6751af5713d2beee61` of the knowledge
  repository.
- Duplicate search: no open pull request changed this canonical entry. Open
  candidates covered unrelated intents (shell word-splitting, stale deployment
  record retirement, local plugin loading, credential deadlines). The corpus
  has no other entry for deterministic startup hangs that stay RUNNING.
- Privacy review: project names, model names, node names, job identifiers,
  internal paths, hostnames, and issue numbers are omitted. The counts,
  percentages, and scheduler fields are described generically. No secret,
  credential, regulated record, or erasure-requested material appears in the
  selected content inspected at the delivery base.

## Amendment record (1.9.0)

- Disposition `amend`, version 1.8.0 to 1.9.0, on the same canonical entry.
- New decision value: for a pool whose replicas keep landing on the
  elastic (preemptible) tier, resolve the effective floor before any
  resubmission — deployment policy, then the cluster recipe override, then
  the installed model-config record, then the recipe launch projection —
  and launch the protected floor replica in the protected tier directly,
  or record the accepted elastic exposure. Do not keep resubmitting
  the same elastic-tier jobs; the launch stays broken.
- Supporting evidence (generalized): a fleet pool's replacement jobs all
  queued in the preemptible tier for hours while the pool reported zero
  live replicas. The installed model-config record declared a positive
  floor while the cluster recipe pinned the floor to zero, so no floor
  replica was launched at all. A directly submitted protected-tier floor
  replica started in seconds, registered with the gateway, and was serving
  within minutes. The later occupant jobs on freed nodes were not the
  preemptors to audit — the queue was full of elastic jobs.
- Delivery base: `57da61ea75a86ebc5e7f8ff1ad20b9f761b7e243` of the knowledge
  repository.
- Duplicate search: no open pull request changed this canonical entry.
  Open candidates covered unrelated intents (engine-variant floors and test
  fixtures for a different canonical entry, interface-first-shape review,
  force-push lease preservation, overlapping-repair-main wholesale
  resolution, issue-label write-method fallback, promotion-scope branch-
  config diff, external-repository adoption health evidence, declared
  resource shape, open-source project comparison, host-bound admin CLI
  overlap steps, gateway-backlog engine-saturation metrics, dedicated
  preview read-role rollback flags, comet credential lifecycle diagnosis,
  release-rehearsal preflight, shared-fs directory provisioning, blue/green
  reload candidate replay, milestone gh-cli sweep, and peer-relayed
  authorization resume). The corpus has no other entry for the
  elastic-tier placement failure mode.
- Privacy review: project names, model names, node names, job identifiers,
  internal paths, hostnames, and issue numbers are omitted. The counts,
  percentages, and scheduler fields are described generically. No secret,
  credential, regulated record, or erasure-requested material appears in
  the selected content inspected at the delivery base.

## Floor-holder preemption branch (model_start_unavailable)

- Delivery base: `ccb2bfc6ded893eff19775e4ff24952bdac9cded` of the knowledge
  repository.
- Client symptom: one model returned HTTP 503 with body code
  `model_start_unavailable` and a message that the gateway has no worker for
  the model and no fresh start decision from the supervisor. The gateway
  answered model-list requests and two sibling pools returned normal
  completions in the same minute. The failure was per pool, not the gateway.
- Pool status: each affected pool's `holders` block reported `degraded: true`,
  `floor_shortfall` of 1 or 2, `serving: 0`, and `serving_donated_replicas`
  of 0. Healthy sibling pools reported `serving: 1`, `degraded: false`, and
  `floor_shortfall: 0` in the same status pass. A separate consumer of the
  classic replica counters read zero live replicas for every pool, including
  the serving ones, which is the zero-counter false-outage case.
- Supervisor log lines: "The control job of the floor holder <pool>--floor is
  gone; its serving rows are stale." and "Pool <model> is degraded: its
  donation holder does not serve yet (floor shortfall N). The pool submits no
  replica job." The lines appeared for several pools within minutes.
- Scheduler evidence: the prior floor-holder control jobs ended `PREEMPTED`
  within a two-minute window at a busy hour. The supervisor submitted
  replacement holder control jobs seconds later. Those replacements stayed
  `PENDING` with reason `Priority` and normal QoS; scheduler start estimates
  moved from hours to days as the queue filled. Nodes that listed as idle
  were in fact drained, so no free capacity existed.
- Admin lever that did not help: a manual bring-up replica submission
  (`replica submit --now` path) uses the same preemptible tier and queues
  behind the same priority order. The supervisor deliberately submits no
  replica job while a floor shortfall lasts. Recovery for one pool came
  when its replacement holder control job was scheduled and the worker
  registered; the other pools stayed degraded until capacity freed. The
  durable fix is protected-tier placement for the floor holder.
- Timeout context: model-list requests through a laptop tunnel edge took
  about five seconds on the first request after an idle period and under
  one second when warm. A client with a five-second model-query timeout can
  report the provider down on a cold probe, separately from this outage.
- Duplicate search at the delivery base: the corpus has no other entry for
  this intent; the nearest entries cover the zero-counter false outage, the
  gateway-level serving-set error, and controller allocation versus serving
  capacity. No open pull request changed this canonical entry.
- Privacy review: no project, model, user, node, host, or job names and no
  internal paths or issue numbers are recorded. No secret, credential,
  regulated record, or erasure-requested material appears in the selected
  content inspected at the delivery base.

## Pending replacement with idle nodes (1.11.0)

- Disposition `amend`, version 1.10.0 to 1.11.0, through the one existing open
  pull request that changed this canonical entry. Amendment base:
  `927101f085ed98eead8bca35b48c7acc8eac3db9` of the knowledge repository.
- New decision value: one idle-node snapshot does not prove that a pending
  low-priority replacement can start. Repeat the snapshot, inspect current
  occupants, and compare partition priority, node sets, and preemption policy
  before diagnosing a gateway or engine defect. Higher-tier jobs on previously
  idle nodes support a capacity diagnosis but do not identify a unique
  preemptor. A completion from a sibling pool proves its own request path, not
  capacity for the waiting replacement. Do not submit duplicate replacement
  work.
- Supporting evidence (generalized): a pool had no ready workers and its
  replacement stayed pending in a low-priority partition. An initial scheduler
  snapshot showed idle nodes. A later snapshot showed higher-tier jobs
  allocated on those nodes. The partition configuration showed different
  priority tiers and a preemptible lower tier. An independent pool returned a
  real completion during the same period, which excluded a general gateway
  outage but did not supply capacity to the waiting replacement.
- Duplicate search: merged entries covered partition-priority accounting,
  preemption attribution, and pending-job classification, but not this dynamic
  idle-to-higher-tier-allocation branch. Other open candidates covered
  control-plane placement and benchmark reporting. Only the selected pull
  request changed this canonical entry.
- Privacy review: project names, model names, node names, job identifiers,
  internal paths, exact priority values, and issue numbers are omitted. No
  secret, credential, regulated record, or erasure-requested material appears
  in the selected content inspected at the amendment base.
