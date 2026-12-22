# Notes: replica-routing-proof-by-counter-delta

Privacy-safe supporting detail for the main rule. No internal identifiers.

## Observed validation pattern

- A multi-replica serving pool had baseline capacity and separate target replicas behind distinct engine metrics ports. The model-list live count reported total live replicas. A healthy completion could land on any pool member.
- One small non-streaming request returned response usage counts. Per-port snapshots taken immediately before and after showed one target port with a request delta of one and prompt and generated token deltas equal to the response usage. The other target port had no matching non-streaming delta while background streaming counters moved.
- A shared-pool request with a reservation header returned success without a target delta when it selected baseline capacity. A retry selected a target replica and matched exactly.
- Passive snapshots with no local request showed target-port request and token counters increase over a short fixed window from production traffic.

## Probe isolation

- Running an owner probe and a shared probe at the same time against the same target metric ports produced overlapping request and token deltas on both ports. Repeating the probes one at a time gave a clean single-port match. Use concurrency one and take adjacent snapshots for each request.

## Topology drift

- During long validation, target replicas exited under memory pressure and the control process replaced them repeatedly. An earlier snapshot named replicas and ports that later disappeared.
- At one later recheck, only one target replica was live and the other slot was starting. One target port refused connections while the other served and production traffic continued. A fresh owner probe matched the serving target port exactly.
- Re-read running replicas, live count, routing metadata, and listening ports before a final claim. Rerun the exact-delta probe against current targets and label older snapshots with their timestamp as historical.
