---
name: claude-code-apikeyhelper-gateway-auth
description: "Wire a Claude Code apiKeyHelper command for an LLM gateway so the credential is read at request time and never stored in settings, and know which auth header receives the helper value and when a rotated credential applies. Use when a setup script configures Claude Code for a gateway, when a gateway reads only Authorization: Bearer or only x-api-key, when a rotated key must apply without reinstalling Claude Code, or when Claude Code reports that the apiKeyHelper script is failing."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [claude-code, apiKeyHelper, api-key-helper, gateway, credential-helper, authorization-header, x-api-key, bearer, key-rotation, settings-json, ttl]
---

# Claude Code apiKeyHelper for LLM Gateways

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Configure a gateway credential for Claude Code with the `apiKeyHelper` setting, and predict which auth header receives the helper value and when a rotated credential applies. |
| **Outcome** | Successful: the helper prints the current credential on stdout, Claude Code sends the value in both `Authorization: Bearer` and `x-api-key` headers, caches it for five minutes, and re-runs the helper after the cache lifetime or a 401/403 response. |

## When to Use

- A setup script must point Claude Code at an LLM gateway without writing the API key into `settings.json`, a helper file, or another generated file.
- A gateway reads only `Authorization: Bearer` or only `x-api-key`, and you must decide whether an `apiKeyHelper` credential reaches it.
- A saved credential rotates, and you must decide whether the user needs to reinstall or restart Claude Code.
- Claude Code reports `Your apiKeyHelper script is failing` or `apiKeyHelper failed`.

## Verified Workflow

### Quick Reference

```json
{
  "apiKeyHelper": "~/.claude/<name>-key.sh",
  "env": {
    "ANTHROPIC_BASE_URL": "https://gateway.example.com"
  }
}
```

```text
helper stdout  -> Authorization: Bearer <value>  AND  x-api-key: <value>
helper runtime -> /bin/sh on macOS and Linux, cmd on Windows
helper cache   -> 5 minutes; override with CLAUDE_CODE_API_KEY_HELPER_TTL_MS (milliseconds)
helper rerun   -> cache expiry, 401 or 403 response, expired cached JWT
helper stdout  -> credential only; diagnostics on stderr
```

### Suggested Approach

1. Prefer `apiKeyHelper` when the credential rotates, comes from a vault, or must not be stored in a settings file. For a fixed credential, `ANTHROPIC_AUTH_TOKEN` (sent in `Authorization: Bearer`) or `ANTHROPIC_API_KEY` (sent in `x-api-key`) is sufficient.
2. Make the helper print only the credential on stdout. Write diagnostics to stderr and exit non-zero on failure. Newer releases fail the helper when a banner or log line appears on stdout with the key.
3. Rely on the setting for both headers. Claude Code sends the helper value in both `Authorization: Bearer` and `x-api-key` headers, so a gateway that reads one of them accepts the credential. Do not add a wrapper that copies one header into the other.
4. Read the credential at request time and keep the helper cheap. Claude Code caches the helper output for five minutes by default. Set `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` in milliseconds to change the cache lifetime.
5. Tell the user that a rotated credential applies after the cache lifetime or after a 401/403 response re-runs the helper. No reinstall is necessary when the helper reads the current credential from its store.
6. Do not set `ANTHROPIC_AUTH_TOKEN` together with `apiKeyHelper` for the same gateway. The re-run cases for a 401/403 response apply only when the helper output is the credential Claude Code sends.
7. Confirm the active credential source with `/status`: the `Auth token` or `API key` line names `apiKeyHelper`. Put the setting in the user settings file `~/.claude/settings.json`; in an interactive session, a helper from project or local settings waits for the workspace trust prompt.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Reject the helper for a Bearer-only gateway | The design question assumed the helper value reaches only the `x-api-key` header, so a gateway that parses `Authorization: Bearer` could not use it | Claude Code sends the helper output in both `Authorization` and `x-api-key` headers | Read the credential-to-header mapping before you reject the helper or add a header wrapper |
| Require a reinstall after key rotation | The initial assumption was that a changed credential needs the setup script again because settings reference a helper command | The helper re-reads the credential at request time; Claude Code re-runs it after the cache lifetime and on a 401/403 response | Confirm the cache lifetime and re-run triggers to know which user action a rotation needs |

## Results & Parameters

### Configuration

```yaml
apiKeyHelper: "~/.claude/<name>-key.sh"
env:
  ANTHROPIC_BASE_URL: "https://gateway.example.com"
helper_runtime: "/bin/sh on macOS and Linux; cmd on Windows"
cache_ttl_default_ms: 300000
cache_ttl_env: CLAUDE_CODE_API_KEY_HELPER_TTL_MS
headers: [Authorization: Bearer, x-api-key]
rerun_on: [cache expiry, 401, 403, expired cached JWT]
stdout_contract: "credential only; diagnostics on stderr"
```

### Expected Output

- `/status` shows an `Auth token` or `API key` line that names `apiKeyHelper`.
- A gateway that reads `Authorization: Bearer` receives the helper value; a gateway that reads `x-api-key` also receives it.
- A rotated credential succeeds after the cache lifetime or a 401/403 re-run, without a reinstall.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Per-harness gateway setup script (privacy-generalized) | Wrote a key-helper setup script for a gateway that reads `Authorization: Bearer`; confirmed the header, cache, and re-run behavior against the official Claude Code documentation | [notes](./claude-code-apikeyhelper-gateway-auth.notes.md) |

## References

- [Claude Code settings reference: apiKeyHelper](https://code.claude.com/docs/en/settings-reference#apikeyhelper)
- [Claude Code: Connect to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect)
- [Credential store canonical reader rule](credential-store-canonical-reader-rule.md)
- [Generated config helper cross-generation compatibility](generated-config-helper-cross-generation-compatibility.md)
