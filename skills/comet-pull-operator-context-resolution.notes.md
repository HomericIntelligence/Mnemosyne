# Notes: Comet Pull Operator Context Resolution

Supporting evidence for `comet-pull-operator-context-resolution.md`.
Session-specific values are generalized on purpose: no account names, host names,
infrastructure paths, issue IDs, job IDs, or checkpoint names survive into the
durable artifacts.

## Session observations (operator environment, 2026-12-07)

- The default production lane did not resolve in the operator shell: the CLI
  reported that the default image check was skipped, that no deployment context
  was resolved, and listed the registered contexts for that lane. Every pull
  then submitted but the stage step failed with a canonical-absolute-path error
  for `weights_path` (the stage job could not resolve a canonical weights
  location without a resolved context).
- The registered deployment-context file resolves `status` and the other
  read-only commands. A checkout copy of the same file is refused by the CLI as
  not a registered deployment context.
- Slug derivation was confirmed in practice: a checkpoint source pulled
  produces the slug of the directory basename; a remote registry source pull
  produces the slug of the repository basename. Variant cookbooks that share an
  already-registered checkpoint therefore cannot be pulled as distinct models.
- Two refusals were observed before submission: a legacy-destination refusal
  for models whose legacy destination already exists in the store, and a
  terminal destination-exists refusal. Both are refused before the stage step.
- Zero-floor load holds pinned for dynamic bring-up: some of those pools were
  initially off despite the hold, and a later status showed them serving. Do
  not follow an old pinned-hold with a re-load or a re-pull.

## Privacy screening applied

- Account, host, and infrastructure identifiers generalized to placeholders.
- Session job IDs, stage identifiers, and per-pull names are not recorded.
- Model and checkpoint names are not copied into this file; see the main skill
  for the generalized rule.
