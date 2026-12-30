---
name: publication-credential-environment-wiring
description: "Apply the repository-scoped publication environment to every remote write call site, not only clone or fetch. Use when an isolated worker commits, pushes, or opens pull requests; when a signing environment is reused for push or forge commands; when a scoped credential helper exists but a write fails to authenticate or uses ambient credentials; or when a review must verify that a credential repair reaches each write path."
category: tooling
date: 2026-12-30
version: "1.0.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags: [credentials, repository-scoped, publication, git-push, signing-environment, environment-wiring, least-privilege, non-interactive, review-evidence]
---

# Publication Credential Environment Wiring

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Make every remote publication operation use the repository-scoped credential environment, not a signing-only or isolated environment. |
| **Outcome** | Operational. A review found a worker that installed the scoped helper for clone and fetch but passed a credential-free signing environment to push and pull-request creation. The helper test passed because the fake transport ignored the environment. |

An isolated signing environment and a remote publication environment have different jobs. The signing environment usually disables host Git configuration and terminal prompts. That isolation also removes host credentials. A remote write that receives only the signing environment cannot authenticate, or it falls back to ambient forge credentials with a wider scope than intended.

## When to Use

- An isolated worker or automation path authenticates clone or fetch but fails at push or pull-request creation.
- A signing environment or isolated Git environment is passed to `git push` or a forge CLI command.
- A repository-scoped credential helper exists and has a focused test, but the remote write call sites are not verified.
- A review must decide whether a claimed credential repair is active or only available as an unused helper.
- A non-interactive path could read ambient user credentials from a home directory.

## Verified Workflow

### Quick Reference

```text
For each remote call site (clone, fetch, push, PR create/list, forge API write):
  1. Resolve the environment argument at that call site.
  2. Use the environment that installs the exact-repository credential helper.
  3. Assert helper and token keys are present. Never print values.
  4. Reject a write path that receives an isolated signing environment only.
```

### Suggested Approach

1. List every operation that crosses the remote boundary: clone, fetch, push, pull-request creation or listing, and direct forge API writes.
2. Read the environment value at each call site. Do not accept the presence of a credential-helper builder, a passing helper test, or a successful clone as proof that a write call site receives it.
3. Keep two explicit environments when the isolation review needs them:
   - The signing environment provides only the signing bridge and disables host and system Git configuration.
   - The publication environment starts from the needed signing inputs and adds the repository-scoped credential helper and token keys.
4. Prefer one composition point that produces the publication environment from the signing environment. If two builders stay, give them names that make the difference clear and pass the publication environment explicitly to every remote write.
5. Probe the environments without printing secret values. Check token-key presence and confirmation that the credential-helper configuration count is present. A signing environment with `GIT_CONFIG_GLOBAL` set to the null device and no helper configuration must not reach a write call site.
6. Test with a transport double that reads the environment: fail the test when the expected helper or token key is absent. A fake that records only argv and ignores `env` cannot prove credential wiring.
7. In review, report a blocking finding when a scoped helper is used for clone or fetch but the push or pull-request path uses the signing-only environment.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | --------------- | --------------- | ---------------- |
| Add the scoped helper and its unit test, then accept the repair | The helper installed an exact-repository credential for clone and fetch; a direct test confirmed the helper output | Push, signature verification, pull-request creation, and pull-request listing used the signing environment, which had no token keys, no helper configuration, and host configuration disabled | Verify the environment at every write call site, not only the helper implementation |
| Treat clone success as proof of publication credentials | The clone step authenticated through the scoped helper | The later push and forge CLI calls did not inherit the clone environment | Trace the environment through the full publication sequence |
| Let the forge CLI read ambient home credentials | The signing environment kept the normal home directory | The operation could use a broader user credential instead of the repository-scoped credential and failed least privilege | Keep the home directory from supplying an unintended fallback to scoped publication |

## Results & Parameters

### Configuration

```yaml
purpose_split:
  signing_env:
    GIT_CONFIG_GLOBAL: /dev/null
    GIT_CONFIG_NOSYSTEM: "1"
    GIT_TERMINAL_PROMPT: "0"
    provides: [commit signing bridge]
  publication_env:
    inherits: signing_env
    adds: [repository-scoped credential helper, token key]
    forbids: [ambient forge credential fallback]
call_sites:
  - git clone
  - git fetch
  - git push
  - forge pr create
  - forge pr list
  - forge API write
```

### Expected Output

- Every remote write call site receives the publication environment.
- The environment probe reports token-key presence and helper configuration presence without printing values.
- A fake transport test fails when the helper or token key is missing.
- The signing-only environment is not used for push or pull-request operations.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An anonymized automation repository | Independent review of a worker publication path | Source inspection and an environment-construction probe found the scoped helper used only for clone and fetch while push and pull-request creation used a signing environment with no token keys and host configuration disabled. The helper test passed because its fake ignored the environment. No live push was executed. See [notes](publication-credential-environment-wiring.notes.md). |

## References

- [git-commit-signing-failures-and-setup.md](git-commit-signing-failures-and-setup.md)
- [git-helper-ambient-context-preflight.md](git-helper-ambient-context-preflight.md)
- [gh-token-env-shadows-keyring.md](gh-token-env-shadows-keyring.md)
- [direct-scope-publication-legitimate-descent.md](direct-scope-publication-legitimate-descent.md)
- [agents-pr-review-evidence-discipline.md](agents-pr-review-evidence-discipline.md)
