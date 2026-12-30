# Supporting Evidence: Admission-Gated Bookkeeping

This note contains privacy-safe evidence for the general rule in
[admission-gated-bookkeeping.md](admission-gated-bookkeeping.md). Identifying
project, repository, path, and review identifiers are omitted.

## Observed defect

A periodic producer sent snapshots through a consumer with a second interval
gate. The producer cleared and timestamped a snapshot when it requested a
durable write. The consumer rejected a durable request when its own interval had
not elapsed. It also accepted memory-only records for every tick.

A deterministic clock and the real producer-consumer path showed the failure:

- Interval: 30 seconds.
- Idle suppression: disabled.
- Change-burst case: a counter changed on ticks 0 through 9, then remained stable
  through tick 120.
- Control case: no changes through tick 120.

Before the repair:

```text
control durable ticks:      0, 30, 60, 90, 120   (5 durable snapshots)
change-burst durable ticks: 0                    (1 durable snapshot)
```

The detailed trace showed why the clocks stayed out of phase:

1. Tick 30 admitted only a memory-only record, which advanced the runtime
   timestamp.
2. The producer later requested a durable heartbeat.
3. The runtime rejected that request because its timestamp had advanced.
4. The producer still advanced its own timestamp when it sent the rejected
   request.
5. The pattern repeated at 60/69, 90/99, and 120.

The existing integration test changed the value at tick 30, exactly when the
producer heartbeat was due. That test passed with the old bookkeeping because
the changed write coincided with the periodic tick. It did not cover a value
that became stable before the first boundary.

## Verified repair

The consumer returned an admission result. The producer advanced its durable
value and timestamp only when the write was both durable and accepted. A
rejected changed value stayed pending. A memory-only acceptance did not advance
the durable timestamp.

The real producer-consumer regression now runs both cases with a 30-second
interval, changes on ticks 0 through 9, and stable input through tick 120. Both
cases emitted durable snapshots at:

```text
0, 30, 60, 90, 120
```

A temporary mutation restored only the old producer bookkeeping method. The
regression then produced:

```text
pre-repair control:      [0, 30, 60, 90, 120]
pre-repair change burst: [0]
```

This showed that the regression detects the original defect.

## Callback compatibility

The new admission result did not replace every existing callback contract.
Operational events kept a no-return adapter. The snapshot producer used a
separate late-bound wrapper that forwarded the result. The wrapper resolved the
host callback on each call. A direct bound method broke a seam-replacement test
because the cached holder no longer read the replaced accessor.

## Verification limits

The result combines source inspection, a deterministic read-only reproduction,
focused tests, static checks, and a temporary mutation probe. The full
repository suite was not run for this supporting case. The rule describes the
observed admission-gated bookkeeping invariant, not a claim about other
producers or consumers that were not inspected.
