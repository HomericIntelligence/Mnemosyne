# Notes: missing-record-not-absent-resource

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, and counts are generalized.

## Source case shape

- A donation-managed serving pool launched engine daemons on shared compute nodes. Each daemon tracked launched engine steps in memory only.
- A daemon job was replaced; the successor received a teardown request for a replica it had never launched and logged "unrecorded; nothing to drain".
- Scheduler accounting showed that replica's step had ended on a different node, seven hours before the teardown request arrived, when its own daemon job was preempted.
- The blocked port's real holder was external to the ledger: a socket owner invisible to every unprivileged tool available. The successor daemon neither knew nor could reap it.
- The replacement daemon job carried no node request; the scheduler could place it anywhere, including back onto the blocked node.

## Design gaps observed (generalized; the owning project decides fixes)

- No persistent step registry: in-memory records die with the daemon process.
- No orphan reaping: a successor never inspects the node for processes left by predecessors.
- No pre-launch resource check: the daemon launches against a recipe resource without probing availability.
- Hold-backoff is time-based only; it never escalates to resource reassignment or node exclusion.

## Verification limits

- The external holder was never identified in-session; privileged tools were unavailable, and no new scheduler allocation existed on the affected node to run probes.
- Era and node facts came from scheduler accounting and step-log timestamps; they are solid. The holder-identity claim is the unresolved part.