---
name: launch-config-path-contract-parity
description: "Pass the child-visible configuration file path to a launcher flag when the real launcher expects a path; do not pass inline configuration content. Use when a test, canary, or helper launcher prepares a configuration file for a child process or container, borrows a production flag, or leaves a prepared configuration file unused."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [launcher, config-file, flag-contract, container, canary, test-parity, path]
---

# Keep Child Config Flag Semantics Aligned With Production

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep a test, canary, or helper launcher aligned with the real child configuration flag contract. |
| **Outcome** | Operational. The launcher writes one configuration file and passes its child-visible absolute path to the real flag. |

## When to Use

- A test, canary, or helper launcher starts a child process or container with a configuration flag that production also uses.
- The helper writes a configuration document to a file, and the real flag expects the path to that file.
- A prepared configuration file exists, but the command line does not refer to it.
- A stub child is the only test target, and the real child flag parser is not exercised.
- A host launcher passes a path that does not exist in the child container mount namespace.

## Verified Workflow

### Quick Reference

Read the real renderer and child parser first. Pass the path that the child process sees:

```python
config_path = mounted_config_dir / "service-config.json"
config_path.write_text(json.dumps(config, separators=(",", ":"), sort_keys=True) + "\n", encoding="utf-8")
config_path.chmod(0o600)
argv = [*child_prefix, "--config", str(config_path)]
```

If the real child accepts a JSON string instead of a path, use that spelling and test it. Do not guess the flag type.

### Suggested Approach

1. Read the production renderer, template, and child command parser. Record what the flag expects: a file path, an inline JSON string, or another form. Record which path exists inside the child mount namespace.
2. Write the configuration file once in a directory that is mounted into the child. Use private file permissions when the configuration can contain protected values.
3. Pass the absolute path as the flag value. Do not pass serialized configuration content as the flag value unless the real child parser accepts content. Do not leave a prepared file with no reference from the command line.
4. Reuse the shared policy builder or flag helper that production uses when it is available. This keeps flag order, spelling, and path formatting aligned.
5. Test the argument contract directly. Assert that the flag is followed by the expected absolute path, that the file contains the intended keys, and that the next argument is not inline JSON. Check the file mode when the file is private.
6. Run the real child parser or child process when the environment supplies it. If only a stub child runs in CI, record the real child run as a pending qualification gate. A stub that ignores the flag does not prove the real flag contract.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | ---------------- |
| Pass inline JSON to a flag that production passes as a file path | Wrote the configuration file, then put the serialized JSON in the flag argument | The file was unused, and the real child parser expected a path to a readable file. Stub tests passed because they did not parse the flag. | Pass the child-visible path to the file and assert path semantics in tests. |
| Pass the host path into a container child | Used the path that the host launcher created | The path can be absent or different inside the child mount namespace | Use the absolute path as the child sees it, and keep the host-to-child path mapping explicit. |
| Treat a stub child test as proof of the real contract | Started a stub that accepted any argument | The stub did not enforce the real flag parser, so the production spelling error stayed hidden | Add a contract assertion for the flag value and run the real child parser when available. |

## Results & Parameters

### Configuration

```yaml
child_config_contract:
  flag_source: production renderer, template, and child parser
  value: absolute path visible in the child namespace
  file: one configuration document with private permissions when needed
  test_assertions:
    - the flag value equals the prepared child-visible path
    - the file is valid and contains the intended keys
    - the flag value is not inline JSON
    - the real child parser accepts the argument when available
```

### Expected Output

- The child receives the absolute path to the prepared configuration file.
- The prepared file is referenced once and contains the expected configuration.
- Focused tests fail if the launcher returns to inline JSON or an unused configuration file.
- The real child run is recorded as pending when the current environment cannot run it.

## Verified On

| Project | Context | Details |
| -------- | --------- | --------- |
| A model-serving repository | Isolated canary launcher for a routing service | Review found an unused configuration file and inline JSON at a path flag. The fix passed the child-visible path and added focused path and content assertions; the stub-only real-run gap remained documented. |

## References

- [Machine-Local Container-Artifact Validation Lane](machine-local-container-artifact-validation-lane.md) — container-visible absolute paths and mount isolation.
- [Engine Argument Compatibility Before Launch](engine-argument-compat-before-launch.md) — mirror serving engine flag contracts at validation and render time.
- [Generated Child Commands Take Explicit Arguments, Not Environment](generated-child-explicit-args-not-environment.md) — explicit child command inputs.
