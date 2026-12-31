---
name: remote-config-code-execution-reachability
description: "Decide whether a remote value such as a feature flag or pushed configuration can make a client run new code. Use when you must decide if remote-controlled input can trigger code execution, or whether a flag-gated feature is a code-injection path. Enumerate code-execution sinks, then trace where each executed code object comes from: code that ships in the local bundle can be selected by remote data, but not replaced or added by it."
category: testing
date: 2026-12-31
version: "1.0.0"
user-invocable: false
tags:
  - security-adjudication
  - code-execution-sinks
  - feature-flags
  - reachability
  - static-analysis
  - read-only
---

# Remote-Config Code-Execution Reachability

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-31 |
| **Objective** | Decide from read-only static evidence whether a remote-controlled value can make a client execute code that was not already shipped in the local bundle. |
| **Scope** | Reachability verdict only. It does not decide whether a component is present or ran; that is a presence and execution detection question. |
| **Outcome** | Operational. A sink enumeration and a code-provenance trace produce an explicit verdict, with a bounded list of what was and was not searched. |

## When to Use

- A stakeholder asks whether a server, a feature flag, or a pushed setting can make a client run new code.
- You must decide if a flag-gated feature is a data-driven behavior switch or a code-injection path.
- A remote-config system exists and you must state whether it can deliver executable code, not just steering values.
- You review a client that ships dormant code that a remote flag can activate.

Do not use this skill to answer "was the component present" or "did it run." Those are detection questions with different evidence rules.

## Verified Workflow

### Quick Reference

```text
1. Enumerate every code-execution sink in the client.
2. For each sink, trace the origin of the code it runs.
3. Ask whether a remote value reaches a sink, or only steers a choice.
4. Verdict: data-driven (selects bundled paths) or code-driven (loads new code).
```

### Suggested Approach

A remote flag, setting, or assignment is **data**. Data can change which code path runs, a threshold, a gate, or a target. Data cannot add a new executable instruction by itself. Remote input becomes code only through a **sink that loads code from a source outside the local bundle**.

1. **Enumerate sinks exhaustively.** Find every construct that turns a value into running code: `eval`, the `Function` constructor, dynamic `import()`, `require` with a computed path, WebAssembly instantiation, script or HTML injection, and child-process spawn. A sink you miss can flip the verdict, so enumerate before you conclude.

2. **Trace the code origin for each sink.** For each sink, ask where the executed code comes from:
   - **Local bundle** — shipped in the application package, resolved relative to the application, matched by a filename allowlist, or read from an embedded or compiled manifest. This is a trusted origin. A remote value only selects among these paths.
   - **Fetched at runtime** — a URL fetched at run time, a downloaded module, a server-returned script, or a dynamically loaded chunk that is not in the bundle. This is an untrusted origin. It is the only way remote input becomes code.

3. **Check the dormant-code pattern.** A flag can turn on code that ships but does not run by default. This is still data-driven when the dormant code sits inside the local bundle. Check that the loader that activates it resolves only to local, allowlisted files, and that any remote import manifest is absent or empty. If the bundle holds no such code, a flag cannot activate what is not shipped.

4. **State the verdict with its boundary.**
   - **Data-driven (no code injection):** every sink's code origin is the local bundle, and remote values steer selection only. This is the common, safe case.
   - **Code-driven (conditional yes):** at least one sink loads code from a non-bundled source, and a remote-controllable value reaches that source. Name the sink and the controlling value.

5. **Report the not-checked list.** Name what you did not search, such as network traffic, encrypted payloads, or code paths absent from the artifact, so the verdict stays bounded.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read a behavior change as code execution | A remote flag flipped a feature, so the pass inferred that the server runs code | The flag only selected a code path that already shipped in the bundle; no new code ran | A behavior change is not code injection; trace the origin of the code, not just the behavior change |
| Read a flag system as a code shipper | A feature-flag registry was found, so the pass assumed remote activation could deliver code | The registry stores only boolean and string steering values; no sink loads remote code | The existence of a gate is not a code-load path; enumerate sinks as a separate step |
| Count a capability probe as a sink | `Function("return this")` and `Function("")` were counted as execution sinks | These are environment probes; they do not run attacker-chosen code | Print and classify each construct; a probe is not an injection sink |

## Results & Parameters

### Configuration

The output is a verdict, not a configuration. For each sink, record the sink construct, the code origin (local bundle or fetched), whether a remote value reaches it, and the resulting classification.

### Expected Output

- A verdict: **data-driven** (remote input steers bundled paths; no code injection) or **code-driven** (a named sink loads non-bundled code that a remote value controls).
- For a data-driven verdict: a sink table showing that every sink's origin is the local bundle.
- For a code-driven verdict: the specific sink, the non-bundled code source, and the remote-controllable value that reaches it.
- A not-checked list that bounds the claim.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A shipped desktop client bundle | Read-only static adjudication of remote-config-to-code channels | Enumerated code-execution sinks and traced code provenance; every channel resolved data-driven. |

## References

- Presence and execution detection answers whether a component is present or ran. This skill answers whether remote input can cause it to run. The two questions use different evidence.
- Minified-bundle evidence extraction covers how to pull verbatim evidence from packed or single-line bundles. It is a mechanic this skill can use, not a substitute for the reachability verdict.