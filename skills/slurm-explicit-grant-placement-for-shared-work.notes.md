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

## Privacy

Account names, cluster names, job identifiers, and paths are withheld. The values are generalized
to the decision branch.