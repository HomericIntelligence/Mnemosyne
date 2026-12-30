---
name: codex-command-auth-saved-credential
description: "Configure a Codex custom model provider to read its API key from a saved credential file through command-backed provider authentication instead of an exported env_key. Use when: (1) a Codex launch fails with a required provider key environment variable unset after a login command already saved the credential, (2) a setup script writes env_key for a gateway provider and must make a plain codex launch work, or (3) an existing env_key or static-bearer-token provider must migrate to model_providers.<id>.auth without storing the secret in configuration or command arguments."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
license: BSD-3-Clause
tags:
  - codex
  - provider-auth
  - command-auth
  - saved-credential
  - env-key
  - gateway
---

# Codex Provider Command Authentication from a Saved Credential

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Make a plain Codex launch work without an exported provider API-key variable by reading the saved credential through command-backed provider authentication. |
| **Outcome** | Successful. The provider block uses `model_providers.<id>.auth` with a helper that prints only the key, and the installer migrates legacy `env_key` blocks while preserving backup, refresh, and rollback behavior. |

## When to Use

- Codex fails with a missing provider key environment variable after `login` already saved the credential.
- A setup script writes `env_key = "<VARIABLE>"` for a custom provider and the user wants `codex` to work with no export line.
- A provider uses `env_key`, `experimental_bearer_token`, or another authentication field that cannot read a rotating saved credential.
- An installer or refresh path must migrate an existing provider block to command authentication without losing unrelated TOML settings.

## Verified Workflow

### Quick Reference

```toml
[model_providers.example]
name = "Example gateway"
base_url = "https://gateway.example.com/v1"
wire_api = "responses"
requires_openai_auth = false

[model_providers.example.auth]
command = "/usr/bin/python3"
args = [
  "/home/user/.local/share/example/provider-auth.py",
  "--print-key",
  "--cluster-id", "example-cluster",
  "--deployment-id", "prod",
]
timeout_ms = 5000
refresh_interval_ms = 300000
```

```text
provider auth table  -> remove env_key and static bearer-token fields
helper stdout        -> API key only
helper diagnostics   -> stderr, exit non-zero with login recovery text
helper identity      -> exact cluster and deployment from the gateway record
publication order    -> compatible helper first, provider configuration second
failure rollback     -> restore helper, configuration, catalog, and every changed artifact
```

### Suggested Approach

1. **Confirm the failure is environment authentication.** Check that the provider block has `env_key` and a bare Codex launch reports the named variable unset. This is a configuration dependency on the process environment, not a gateway connectivity failure.
2. **Use Codex command auth, not a file-path variant of `env_key`.** `env_key` names an environment variable. It does not point to a file. Configure the provider `auth` table with an absolute interpreter `command`, an `args` list, a bounded `timeout_ms`, and a `refresh_interval_ms`. Keep `requires_openai_auth = false`.
3. **Build a helper that emits only the current key.** The helper reads the canonical saved credential file for the exact deployment or cluster identity in its arguments. It prints only the key to stdout. It sends failure text to stderr and exits non-zero with an actionable login recovery message. Do not read a legacy credential fallback or let an unrelated identity select a different key.
4. **Bind the identity in the configured arguments.** Put the cluster and deployment identifiers into `args` when the configuration is written. Regenerate the arguments when the endpoint record changes identity. Do not resolve the endpoint at helper runtime from ambient environment variables.
5. **Publish the helper before the configuration that invokes it.** A running Codex process can observe both files. Keep the old helper able to serve the old configured command, stage the new helper, publish the helper, then publish the provider block. Snapshot the helper, configuration, catalog, and scheduler artifacts before mutation, and restore all of them on failure.
6. **Migrate existing provider blocks in place.** Remove `env_key` and `experimental_bearer_token` from the provider table. Add the `model_providers.<id>.auth` table with the exact helper path and identity arguments. Preserve unrelated TOML keys, named profiles, backup contents, catalog refreshes, and restore behavior.
7. **Verify with the provider key variable absent.** Run Codex with the former variable unset and confirm that a gateway request succeeds. Check that key rotation is visible after the refresh interval, that a missing or invalid saved credential produces a non-zero helper exit with no key on stdout, and that an endpoint identity change selects the matching credential only.
8. **Keep the helper contract compatible across install and refresh.** Exercise old and new helper/config combinations through install, staged refresh, fallback, rollback, and restore. A final-state test does not prove that a running process never observed an unsupported helper invocation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Keep `env_key = "PROVIDER_KEY"` in the provider block and tell the user to export it. | Codex reads only the process environment for `env_key`. A plain launch fails when the variable is unset even when the login command already saved the credential. | Replace `env_key` with command-backed provider authentication so the saved credential is read when Codex requests a key. |
| 2 | Search for a file-path form of `env_key` or copy the saved key into a static bearer token or Codex auth file. | `env_key` names an environment variable only. A copied key adds a second secret source and becomes stale when the saved credential rotates. | Use the provider `auth` command table and let the helper read the canonical saved credential at request time. |
| 3 | Write the new provider block before the helper that it invokes, or update only one side during refresh. | A running Codex process can invoke new arguments against an old helper, or old arguments against a new helper. | Publish a backward-compatible helper before dependent configuration and restore both artifacts together on failure. |

## Results & Parameters

### Configuration

| Parameter | Value | Effect |
| -------- | ----- | ------ |
| Provider block | `[model_providers.<id>]` | Declares base URL, Responses API, and no OpenAI-native auth. |
| Command auth | `[model_providers.<id>.auth]` | Makes Codex run the helper to obtain the key. |
| `command` | Absolute interpreter path | Avoids PATH ambiguity under a user service or scheduler. |
| `args` | Helper path, print-key mode, cluster ID, deployment ID | Selects the exact saved credential without a secret in arguments. |
| `timeout_ms` | `5000` | Bounds helper execution. |
| `refresh_interval_ms` | `300000` | Re-reads the saved credential after rotation. |
| Removed fields | `env_key`, `experimental_bearer_token`, previous `auth` table | Prevents a competing credential source. |
| Helper stdout | Key only | Codex accepts the output as the provider bearer key. |
| Helper failure | Non-empty stderr, non-zero exit | Preserves diagnostics without leaking the key to stdout. |

### Expected Output

- A plain Codex launch succeeds with the provider key environment variable unset.
- The provider helper returns only the key for the configured cluster and deployment.
- A missing or unusable saved credential fails with a login recovery message and no key output.
- A rotated credential applies after the configured refresh interval without a configuration rewrite.
- Legacy `env_key` installs migrate during install or refresh, and rollback restores the old helper and configuration together.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Gateway provider installer integration (privacy-generalized) | Migrating a generated Codex provider from `env_key` to command-backed provider auth | Setup contract tests verified config validation, helper output, identity binding, migration, and rollback. See [notes](codex-command-auth-saved-credential.notes.md). |

## References

- [Credential store canonical reader rule](credential-store-canonical-reader-rule.md)
- [Generated config helper cross-generation compatibility](generated-config-helper-cross-generation-compatibility.md)
- [Claude Code apiKeyHelper gateway auth](https://github.com/HomericIntelligence/Mnemosyne/pull/4720) — parallel helper-authentication pattern for Claude Code, not Codex provider configuration
