# Notes: codex-command-auth-saved-credential

Privacy-safe session evidence for the main skill.

## Source task

A generated setup script configured a Codex custom provider with
`env_key = "COMET_API_KEY"`. The generated catalog refresher already read the
saved credential file, but a plain Codex launch still failed because the
provider key environment variable was unset. The requested outcome was for
`codex` to work without the environment export and to read the saved credential
file instead.

## Evidence reviewed

- The provider configuration was inspected and showed `env_key` plus
  `requires_openai_auth = false`.
- Codex provider configuration fields confirm that `env_key` names an
  environment variable. The same provider schema has an `auth` table with
  `command`, `args`, `timeout_ms`, and `refresh_interval_ms`.
- The final installer validates:
  - `env_key` is absent;
  - `experimental_bearer_token` is absent outside the no-credential tunnel mode;
  - `auth.command` is the resolved interpreter path;
  - `auth.args` carry the helper path, print-key mode, cluster ID, and
    deployment ID;
  - `auth.timeout_ms == 5000`;
  - `auth.refresh_interval_ms == 300000`.
- The generated helper's print-key mode reads the canonical saved credential
  file, selects the profile by deployment for schema version 2 or by cluster for
  the legacy schema, and prints only the key. Failure messages go to stderr and
  name login recovery.
- The installer's migration path removes legacy `env_key` and static bearer
  token fields and writes the new `auth` table while preserving unrelated
  provider fields. It publishes the helper before the configuration and
  rolls back helper, config, catalog, and related artifacts together on failure.
- Focused validation evidence from the change: setup contract suite passed
  (61 tests), shell syntax check passed, environment-surface check passed, and
  whitespace checks passed.

## Discovery and limits

- Read-only and write-mode checkout resolution reported a freshness limit:
  the local checkout revision was not an ancestor of the upstream revision, so
  refresh was unavailable. The delivery worktree was created from the current
  upstream main commit.
- Existing corpus entries inspected and judged distinct:
  - `generated-config-helper-cross-generation-compatibility` covers
    configuration/helper publication order and rollback across generations, but
    not the Codex provider authentication contract or the `env_key` failure.
  - `credential-store-canonical-reader-rule` covers canonical credential reads,
    but not provider authentication configuration.
- An open Claude Code `apiKeyHelper` gateway-auth pull request was inspected and
  judged distinct: it covers Claude Code settings and auth-header caching, not
  Codex `model_providers.<id>.auth` fields or migration from `env_key`.
- The lesson-preparation session did not rerun a live Codex request with a
  real gateway key. The evidence is the merged installer implementation,
  generated-config contract tests, and local script inspection.
