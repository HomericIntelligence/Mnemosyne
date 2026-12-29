# Notes: Explicit Grant Placement for Shared Slurm Work

## Lane and owner amendment (2026-12-03)

- Source: a production service used one cluster profile for production, development, and main
  deployments.
- The base record pointed to the production-only account. That account had a small node cap.
- A non-production deployment of the same service principal rendered the base placement. Its
  gateway charged the production-only grant and then waited at the cap.
- The fix added an optional non-production record and an owner-gated resolver:
  - production lane and service-principal owner: base record;
  - every other lane or owner: non-production record;
  - absent non-production record: base record.
- The resolver required the complete account, QOS, and partition triple for the non-production
  record.
- Test pitfall: a shared profile fixture omitted the service-principal field. The resolver then
  took the fallback branch, so the owner-gated test passed without exercising the base record.
  The fix removed the non-production record from that test so the fallback selected the base
  record.
- Behavior tests cover production with the principal, production with another owner,
  development, main, and an absent non-production record.

## Admissible protected placement amendment (2026-12-27)

- Source: a production control-plane service ran its gateway and operator-host jobs on a
  preemptible partition.
- Higher-priority jobs in another partition that shared the node set preempted them. The
  scheduler returned the jobs to `PENDING` under the same job IDs. The operator host briefly
  started on a free node, then was preempted again. The gateway remained `PENDING` with a
  multi-day start estimate.
- `sbatch --test-only --account <account> --partition <protected-partition> --qos <qos>`
  failed with `Invalid qos specification`. `scontrol show partition` showed that `AllowQos`
  did not include the principal's QOS, and `sacctmgr show assoc` showed only the principal's
  preemptible QOS.
- No repository or profile change could make the protected partition admissible. The safe
  action was to keep queued control-plane jobs intact and report the administrator grant or
  partition-policy decision needed. A brief `RUNNING` window of one control-plane job was not
  recovery.
- Verification limit: the cluster-admin grant and the protected-placement launch were not
  available in the source session.
- Boundary: when the gateway and operator jobs serve and only worker replicas or floor holders
  are preempted, the serving-pool outage branch applies and this protected-placement branch does
  not. A stale public status record with a stalled supervisor is a symptom of control-plane
  preemption, not a per-model pool fault.

## Privacy

Account names, cluster names, job identifiers, and paths are withheld. The values are generalized
to the decision branch.