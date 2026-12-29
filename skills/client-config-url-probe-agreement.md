---
name: client-config-url-probe-agreement
description: "Write an external client's base-URL configuration and its installer verify probe from the client's own URL-construction rule. Use when: (1) an installer writes a base URL into an external client's configuration and also runs its own probe; (2) a configured URL shape comes from a documentation example or a sibling client instead of the target client's source; (3) two clients against one server need different URL suffix shapes; (4) a plan or review flags upstream client behavior as an unverified assumption; or (5) a verify probe can pass while the written client configuration is wrong."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: evidence-bound-review
tags:
  - installer
  - client-config
  - base-url
  - url-construction
  - verify-probe
  - upstream-source
  - route-registration
  - by-construction
  - docs-vs-source
  - behavior-test
---

# Client Configuration URL and Verify-Probe Agreement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Write one external client's endpoint URL so that the written value and the installer verify probe both reach the route the server registers. |
| **Outcome** | Successful at plan review. Reading the upstream client source corrected an inverted URL suffix rule, and the repaired plan derives the verify probe from the written value with a behavior-first test. |

An installer that writes client configuration and then runs its own health probe can pass the probe while the written value is wrong. The probe and the written value must come from one derivation: the path the client appends to the written value.

## When to Use

- An installer writes a base URL into an external client's configuration and also runs its own verify probe.
- A configured URL shape comes from a documentation example, a summary, or a sibling client, not from the target client's URL-construction code.
- Two clients use one server and join configured values with request paths differently, so the same server needs a different written suffix per client.
- A plan or review flags upstream client behavior as an unverified assumption for confirmation.
- A verify probe passes while the written client configuration is wrong, or you must choose which suffix belongs in the written value.

## Verified Workflow

### Quick Reference

```text
Read the client source: pass-through value + appended path.
Read the server route table: registered route.
written value = registered route - appended path
probe URL     = written value + appended path   # must equal registered route
test: written suffix + recorded probe path
```

### Suggested Approach

1. Read the client's source, not only its documentation example. Find two sites:
   - the constructor option that receives the written value unchanged (pass-through); and
   - the request call that appends a fixed path to that value.
   The appended path decides whether the version segment belongs in the written value.
2. Read the route table of the server in the current repository. Do not assume a version prefix; take the exact registered route.
3. Compose the written value so that `written value + appended path` equals the registered route.
   - If the client appends the full versioned path (for example `/v1/messages`), write the origin only.
   - If the client passes the written value as a client base URL and appends a bare resource path (for example `/chat/completions`), write the origin plus the version segment.
4. Follow the repository convention when a discovery layer returns an unversioned base value. If existing commands append the version segment themselves, the resolved base value is the origin; the installer composes its written value from that base with the target client's join rule.
5. Build the verify probe from the written value with the same rule the client uses: probe `written value + appended path` against the same stub or service. Do not hard-code a separate route in the probe. A wrong written value then fails the probe by construction.
6. Add a behavior-first test. Assert that the written configuration value has the required suffix and that the stub gateway records the probe request at the exact registered route.
7. A documentation example shows one valid value. It does not define the join rule or prove that another shape works. Confirm the rule in the client source; re-fetch that source when a plan cites it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ------------- |
| Documentation-example reasoning | Chose the written suffix from how a documentation example looked, without reading the URL join | The example showed one full value but did not state the join rule; the derived rule was inverted and the client then sent an unregistered path | Read the pass-through line and the appended path in the client source |
| Independent probe route | Hard-coded the server route in the verify probe while the written value followed a different rule | A wrong written value still passed the probe because probe and written value came from different rules | Derive the probe URL from the written value with the client's own appended path |

## Results & Parameters

### Configuration

```text
# The two sites to read in the external client's source
<Constructor>({ baseURL: <written value>, ... })   # pass-through
<client>.<operation>(...)                           # appends a fixed path; locate it in the transport or SDK

# Composition rule
written_value = registered_route - appended_path
probe_url     = written_value + appended_path
assert probe_url == registered_route
```

Decision table:

| Client appends | Written value | Resulting request |
| --- | --- | --- |
| Full versioned path (`/v1/messages`) | Origin only | `origin/v1/messages` |
| Bare resource path (`/chat/completions`) | Origin + version segment | `(origin/v1)/chat/completions` |

### Expected Output

- The written client configuration and the verify probe URL come from one derivation.
- The stub gateway records the probe at the exact route the server registers.
- The behavior test fails when the written suffix or the probe path changes alone.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| N/A (general pattern) | One plan review of a multi-client installer | Upstream client source inspection plus repository route-table cross-check; the review corrected one inverted suffix rule. See [notes](../skills/client-config-url-probe-agreement.notes.md). |

## References

- [ASD-STE100](../docs/asd-ste100.md)
- [Wire-capability probe before config registration](wire-capability-probe-before-config-registration.md)
