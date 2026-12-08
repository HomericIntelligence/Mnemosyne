# Provider-Aware Timeout Defaults

Privacy-safe supporting evidence from a measured session. Generalized; no repository, issue,
host, or credential details are included.

## Measured evidence

- A slow OpenCode-class planner measured ~46 minutes for one plan.
- With a shared 1800 s budget, the plan job was attempted three times (one initial attempt plus
  two retries). Each attempt timed out at ~1799 s. The queue dispositioned the run FAIL; the
  wall time was ~91 minutes.
- Cause of the repeated failure: the wrapper returns the configured value verbatim whenever it
  is greater than zero. So the non-zero 1800 s default never reached the adaptive retry ladder.
  Every retry hit the same cap.
- After the provider-aware default landed (the slow provider now defaults to 7200 s), the same
  stage completed one plan in one attempt at the 7200 s budget.

## Resolution rule used in the change

- The CLI flag `--planner-timeout` defaults to `None`.
- The config layer resolves the omitted flag from the stage's resolved spec provider, falling
  back to the global provider, and applies a provider-to-budget map with a shared default for
  unmapped providers.
- An explicit operator flag always wins.

## Precedence test matrix added (9 cases)

- Explicit `--planner-timeout 900` wins over the provider-aware default.
- Omitted flag resolves to the mapped provider's budget (one mapped provider case).
- Omitted flag resolves to the mapped provider's budget for a provider resolved only via a
  category flag.
- Omitted flag resolves to the mapped provider's budget for a stage resolved via category flag
  plus stage flag.
- Omitted flag resolves to the shared default for an unmapped provider (e.g. claude).
- Omitted flag with no stage flags resolves to the shared default.
- Omitted flag resolves to the shared default when only the implementer stage is mapped, not
  the plan stage.
- Omitted flag resolves to the shared default when the planner stage is explicitly resolved to
  an unmapped provider (e.g. claude), even when the global provider is mapped.
- Omitted flag resolves to the mapped provider's budget when the global provider is mapped.
