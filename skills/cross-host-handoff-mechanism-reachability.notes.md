# Notes — cross-host-handoff-mechanism-reachability

Privacy-safe supporting context for `skills/cross-host-handoff-mechanism-reachability.md`.
Supporting evidence only; the main skill carries every rule it needs.

## Source session (generalized)

A production release cutover required an in-place gateway handoff that keeps the
scheduler allocation (same allocation id, generation rotated). The shipped code
refused the activation while the live gateway job existed, so the preparing
lane wrote and import-proved a checkout-local patch that adds an in-place
activation flag, and prepared the cutover runbook. That patched checkout lived
under a host-local temporary path on the preparing host.

The preparing lane handed the procedure to another lane. That lane's sessions
ran on different hosts. It restored the host-bound operator service from its
own host, installed the new release, and completed the gateway move with a
cancel of the old allocation and a new allocation (a cold path). It did not
report the prepared in-place mechanism as unavailable.

## How the deviation was found

- Scheduler accounting showed the old allocation ended as CANCELLED before the
  pointer flip and a new allocation started after it.
- The observation record and control receipts carried the new allocation id in
  the generation string.
- The closure audit checked the executed mechanism record because the goal
  criterion named the mechanism. Serving smoke on the new release passed and
  proved only the end state.
- The owner accepted the delivered end state with the deviation recorded.

## Why the checks in the main skill would have caught it

- A shared artifact root and a receiver-side precondition check would have made
  the missing patched checkout visible before the first mutating step.
- A "stop on blocked precondition" rule would have converted the substitution
  into a decision point instead of an after-the-fact audit finding.

## Verification

- `verified-live`: the incident, the accounting records, the receipts, and the
  serving verification all come from one production release handoff.
- No automated test exercises this skill; it is a coordination and audit rule.
