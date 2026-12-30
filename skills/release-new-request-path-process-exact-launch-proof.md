---
name: release-new-request-path-process-exact-launch-proof
description: "Prove that each new process in the request path starts and serves when it is launched exactly as its supervisor launches it, before a cutover. Use when: (1) a release adds a sidecar or helper service that live requests depend on, (2) a supervisor starts a module with a scrubbed environment, (3) every request fails after a cutover and the log of the new process is empty or shows a refused dependency connection."
category: ci-cd
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [release, cutover, hot-swap, sidecar, entry-point, scrubbed-environment, outage]
---

# Prove a new request-path process before the cutover

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a cutover to a release whose new request-path process does not start or cannot reach its dependency |
| **Outcome** | Derived from one production outage. The probe was run after the repair; it was not yet run as a gate before a cutover |

## When to Use

- A release adds a process that the request path calls for each request.
- The supervisor starts that process with a different form than the tests use, for example
  `python -m package.module` while the tests call `main()`.
- The supervisor scrubs the environment of the child.
- After a cutover, all requests fail with one dependency-unavailable status.

## Verified Workflow

### Quick Reference

```bash
# Same argv form, same environment scrub, same host. Use a spare port.
env -i PATH="$PATH" LANG=C.UTF-8 "$PY" -m package.module --port "$PORT" > probe.log 2>&1 &
pid=$!; sleep 30
kill -0 "$pid" || echo "process exited; log bytes: $(wc -c < probe.log)"
curl -sS -m 10 -w ' http=%{http_code}\n' "http://127.0.0.1:$PORT/real/route"
grep -ciE 'refused|reset|degraded' probe.log
kill "$pid"
```

### Suggested Approach

1. Compare the launcher of the release with the launcher that runs now. List each process
   that is new, and each call that the request path now makes for every request.
2. Start each new process with the exact launch line of the supervisor. A test that calls
   `main()` does not prove the launch form.
3. A module that has no `if __name__ == "__main__":` block imports, then exits with status 0.
   It writes no log and raises no error. Add a test that runs the module as a process.
4. Find the network route of each dependency. A scrubbed child does not get a route that
   another component makes for itself, for example its own port forward. A default local
   address can have no listener on the target host.
5. Call a real route that uses the dependency. A process can listen and stay degraded. A
   404 from a wrong path proves only that something listens. A clean authentication refusal
   from the real route proves routing, not the dependency; read the log also.
6. After a failed cutover, repair each layer and probe again. The repair of the first fault
   can show a second fault.
7. If you repair by hand, record the helper as a production dependency. Record that it does
   not move with a new job or host, and remove its listener before the next generation needs
   the same port.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trust the test suite | Tests called the service entry function directly | The supervisor ran the module with `-m`, and the module had no entry guard | Test the launch form as a process |
| Trust the release preflight | Preflight and readiness checks ran before the cutover | No check started the new process | Add one launch proof for each new request-path process |
| Repair only the entry point | An entry guard alone was considered | The scrubbed child also had no route to the database | Probe the dependency after the process starts |
| Probe a guessed path | Requests went to paths without the route prefix | Each answered 404, which gave no information | Read the route prefix from the source |

## Results & Parameters

Pass conditions for each new process:

- it is alive after the start period;
- it listens on the expected port;
- its real route gives the expected status;
- its log shows no refused or reset dependency connection.

A silent exit with status 0 and an empty log is a failure.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production request gateway | Hot swap to a new release | All requests failed until both the entry guard and the database route were repaired |
