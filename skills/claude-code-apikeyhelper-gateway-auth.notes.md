# Notes: Claude Code apiKeyHelper for LLM Gateways

## Evidence

- Official documentation read during the task:
  - The Claude Code settings reference, `apiKeyHelper` entry: Claude Code runs the command through the system shell (`/bin/sh` on macOS and Linux, `cmd` on Windows) and sends its output as both the `X-Api-Key` and `Authorization: Bearer` headers. Claude Code caches the value for five minutes by default or the interval set with `CLAUDE_CODE_API_KEY_HELPER_TTL_MS`, and re-runs the command after the cache lifetime, when a request fails with `401` or `403`, and before a request when the cached output is an expired JWT.
  - The Claude Code "Connect to an LLM gateway" page: `ANTHROPIC_AUTH_TOKEN` maps to `Authorization: Bearer`, `ANTHROPIC_API_KEY` maps to `x-api-key`, and `apiKeyHelper` maps to both. The helper must print nothing but the credential; on newer releases a banner or log line alongside the key makes the helper fail.
- Session evidence: a per-harness gateway setup script generated a key-helper command that reads the saved credential at request time and stores no key in the settings file or the helper file. Contract tests verified:
  - the helper prints the saved key on stdout only;
  - the helper prints the new key after the saved credential changes, without running the setup script again;
  - the helper file has mode 0700 and contains no credential;
  - the settings file contains the helper path and no credential.
- Verification limit: the contract tests ran the helper directly. They did not start a Claude Code process. The header, cache, and re-run behavior comes from the official documentation.

## Privacy

- Repository, issue, and host details are omitted from the main entry and these notes.
- No credential values are stored. The tests used placeholder keys.
