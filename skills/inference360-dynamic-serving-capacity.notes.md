# Notes: Dynamic Serving Capacity Envelope

Supporting evidence for `inference360-dynamic-serving-capacity.md`. The main
entry holds the reusable decision rules. These notes hold generalized source
evidence and verification boundaries. No internal names, paths, identifiers,
or benchmark measurements are included.

## Source pattern (2026-12)

- A high-batch, long-output serving profile used a hard request cap above the
  simultaneous full-context division of its KV pool. Runtime admission
  limited active requests by currently allocated token state. The target
  operating point had a measured peak working set inside the usable pool.
- The profile allocated an auxiliary state pool from the configured request
  cap at startup. Raising the cap changed the pool size and reduced the
  memory left for full-context KV. A cap value was therefore not independent
  of the capacity calculation it was meant to control.
- The engine captured decode batches up to a per-rank limit above the target
  running count. Above that captured range, requests can use an eager path
  instead of the captured mode. The hard cap and the graph-covered batch were
  different limits.
- Relative to a low-concurrency recipe for the same checkpoint, the high-batch
  profile also changed topology, speculation, cache and replay settings,
  memory fraction, prefill limits, kernel path, and work placement. The
  measured gain could not be attributed to the request-cap change alone.
- An upstream admission layer exposed its own replica or partition capacity
  window. Raising only the engine cap left that separate window as a possible
  earlier limit.

## Decision branches

- **Full-context reservation.** Use when every admitted request must be able
  to hold its full context together, or when the engine has no safe dynamic
  admission and recovery. The simultaneous full-context budget is the cap.
- **Engine token admission.** Use when the engine accounts for allocated
  tokens, reserves growth headroom, and safely queues or recovers excess
  work. A larger hard cap is valid only after the target peak working set is
  measured below the usable pool without harmful recovery.
- **Captured execution mode.** The target running count must fit the captured
  batch range for a graph-mode performance claim. A higher hard cap remains a
  safety or admission bound, not evidence that all admitted requests use the
  captured path.
- **Workload launch profile.** Topology, speculation, cache policy, captured
  modes, and kernels are launch-time choices. Request-level admission belongs
  inside the launched engine. A workload change that needs another topology
  or execution mode needs another profile.

## Boundaries

- This entry concerns how to derive and change a safe request-capacity
  envelope. To decide whether a benchmark result supports a deployed profile,
  use [serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md).
- An external recipe comparison is a hypothesis until the complete recipe is
  reproduced and ablated on the target image and allocation. Use
  [external recipe adoption parity](external-recipe-adoption-parity.md).
- A current-memory-only cap is not a proof of safety for long-output traffic.
  The working set must include growth and recovery reserve.

## Corpus comparison and verification

- The amendment was compared with the merged default branch and all open
  changes at authoring time. No other entry combined cap-sized memory pools,
  captured execution range, engine token admission, and upstream-window
  alignment for request-capacity selection.
- The existing checkpoint-derived full-context capacity rule remains one
  admission policy. The amendment adds the token-admitted branch and the
  coupled limits that change its safe operating cap.
- Verification for this amendment is source and configuration review plus
  repository validation. No new live serving run was part of the learning
  session, so exact target values remain workload measurements.

## Validation in the delivery session

- `python3 scripts/validate_plugins.py`: `Valid: 1290/1290`.
- `python3 scripts/check_pii.py`: no direct PII patterns found in tracked
  text files.
- `npx --no-install markdownlint-cli2` on the amended main file and notes:
  0 issues.
- `uv run --locked --offline python -m pytest tests/test_validate_plugins.py
  tests/test_frontmatter_contract.py tests/test_check_pii.py
  tests/test_schema_validation.py tests/test_skill_consolidation_integrity.py
  -q`: 130 passed.
- `git diff --cached --check`: no errors.
- Limit: no live serving run was executed for this amendment.
