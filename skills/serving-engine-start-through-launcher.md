---
name: serving-engine-start-through-launcher
description: "Start a locally served inference engine through the product's launcher or service layer, not the engine executable alone. Use when the engine process starts but the HTTP health probe never answers, when every benchmark variant looks broken, or when an engine option must reach a process the launcher spawns."
category: debugging
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [serving, benchmarking, process-model, launcher, health-check, engine-options]
---

# Start a Served Engine Through Its Launcher

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Get a real HTTP endpoint and the correct process tree before comparing configurations or debugging throughput. |
| **Outcome** | Operational. Direct engine starts looked broken while the launcher started the same engine and served requests; the mistake was the entry point, not the configuration. |

## When to Use

- The engine process starts and prints a ready line, but a health probe on the documented port never answers.
- Every configuration variant of a benchmark "fails", including the default.
- An engine option (memory placement, wait bounds, cache size) must reach a process that the launcher spawns, not one you start.
- A stop/start script only controls the launcher's server, so a server you started by hand survives it or fights for the port.

## Verified Workflow

### Quick Reference

```text
1. Read how the server is composed (launcher -> engine process + API server process).
2. Start through the launcher, not the engine binary.
3. Pass engine options through the launcher's setting mechanism.
4. Confirm the process tree and the endpoint before changing any knob.
```

### Suggested Approach

1. **Find the process model first.** Read the product's start path. An engine binary that takes a serve flag can still be only the compute side: it reads a line protocol on stdin and writes tokens on stdout (`READY`, `GEN`, `STOP`), while the HTTP/OpenAI-compatible API is a separate server process that the launcher starts and that talks to the engine over that pipe. Start the binary alone and it looks healthy while no port ever listens.
2. **Start through the launcher.** The launcher owns the full stack (engine plus server), the port, and the process lifetime. It also gives you the documented stop command.
3. **Pass options through the launcher.** Memory-placement and tuning options are often engine environment variables or argv entries that the launcher assembles from its own settings. A shell variable set in your terminal does not reach a process the launcher spawns later; give it to the launcher as a setting.
4. **Verify before measuring.** Check that both processes exist, that the health endpoint answers, and that the engine log shows the options you set. Then change one knob at a time.
5. **Keep logs per run.** Clear or rename the engine log before each start, or you will read the previous run's refusal and slot counts as the new run's result.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Start the engine binary directly | Ran the engine with the same serve flags the launcher uses, and polled the HTTP port | The engine printed its ready line but spoke only the internal pipe protocol; no HTTP server existed, so every configuration looked broken | The engine is not the server. Check the process model before you benchmark |
| Read the engine log after each start | Parsed slot counts and free-memory lines from a fixed log path | The log held the previous run's refusal text, so all variants looked identically broken | Clear or timestamp the log per run |
| Set a tuning variable in the shell | Exported the variable in the terminal that started the launcher | The launcher spawns the engine with its own environment; the shell value did not reach the engine | Pass options through the launcher's setting mechanism |

## Results & Parameters

### Configuration

```yaml
entry_point: the product's launcher (not the engine binary)
engine_options: one key=value per launcher setting occurrence
verification:
  - health endpoint answers
  - engine log shows each option
  - one knob changed per run
```

### Expected Output

- The health endpoint returns the model identity and the maximum context.
- The engine log shows the applied options.
- A stopped server releases the port before the next variant starts.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A local LLM serving stack on a shared-memory integrated GPU | Benchmark sweep across engine placements, Dec 2026 | Direct engine starts never exposed HTTP; launcher starts served requests and made the sweep measurable. |

## References

- [Related skill: engine-argument-compat-before-launch](engine-argument-compat-before-launch.md)
- [Related skill: serving-benchmark-evidence-profile-validity](serving-benchmark-evidence-profile-validity.md)
