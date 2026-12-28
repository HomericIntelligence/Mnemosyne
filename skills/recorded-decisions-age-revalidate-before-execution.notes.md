# Notes: recorded-decisions-age-revalidate-before-execution

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, pool names, slot names, and counts are generalized.

## Source case shape

- A donation-managed serving pool ran engine daemons on shared compute nodes. One donated slot's engine could not start: its recipe port on the node was held by a socket from an unrecorded replica that had run in a container PID namespace, invisible to every unprivileged host tool. The daemon's retry loop kept failing on the blocked port, and its allocation was eventually preempted.
- A replacement daemon job was queued without a node pin. The decision record documented three owner options: free the port (privileged identification and reap), deregister the slot (terminal drain of the registration), or let it ride (the scheduler places the replacement elsewhere; the blocked port stays blocked for future donations on that node).

## How the decision aged

- The owner's choice — deregister — was recorded against a status summary that stated the replacement was still queued. That summary was accurate when written.
- Hours later, before execution, the executor re-read the live state: the replacement job had been placed on a free node (the scheduler moved it; no pin), its engine step had run about two hours without a failure loop, and the pool served soundly above its protected floor.
- Deregistering would have terminated a healthy donation and dropped the pool's live count by one. The executor surfaced the new evidence next to the original decision and re-asked on the corrected framing.
- The decision-maker changed the decision: keep the slot. The issue closed as resolved by placement; the durable fix (dynamic port selection so recipe ports are not pinned) was recorded as the owner's direction.

## Why re-verification caught it

- The stale premise was one live read away: the scheduler queue state of the replacement job. No privileged access, no inference — one read of the system the decision assumed.
- The executor's habit of re-reading before a terminal operation was the only barrier. The decision record's authority was intact; only its world had moved.
- The question-side failure (the interview question was framed from the stale summary) was invisible from inside the framing; only the executor's independent re-read exposed it. Both sides of the handoff need the same habit.

## Verification limits

- Observed once, in one system. The rule generalizes to any recorded authorization whose premises can drift: deployment states, inventories, scheduling outcomes, incident conditions.
- The re-verification cost was one live read per premise — seconds — against the cost of an irreversible mistake in production.
- The case did not exercise the "execute on authority" branch's failure mode (a decision whose premises hold but whose operation itself is wrong); that is ordinary operational review, outside this rule.