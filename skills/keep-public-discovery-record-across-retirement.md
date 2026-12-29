---
name: keep-public-discovery-record-across-retirement
description: "Keep a public discovery record published across a serving generation cutover so clients never lose the endpoint between generations. Use when: (1) a retirement path withdraws a public endpoint or locator record that clients resolve, (2) clients fail, fall back, or cache stale endpoints during a cutover while the successor starts, (3) a record can name a retired component and clients need a retry contract, or (4) you design retirement and publication order for a shared public record."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [cutover, service-discovery, endpoint-record, generation-switch, retirement, atomic-publish, stale-record, retry-contract]
---

# Keep the Public Discovery Record Across Retirement

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | A client that resolves a serving component through a public record never observes a missing record between generations, so a cutover does not look like an outage. |
| **Outcome** | Operational. The corrected retirement keeps the record published, the successor replaces it atomically, and a behavior test shows that a reader never observes a gap across retirement and successor publication. |

## When to Use

- A retirement path withdraws or deletes the public record that clients read to find a serving component.
- The successor publishes its own record only after it starts, so a gap exists between retirement and publication.
- During a cutover, clients report lost endpoints, stale caches, or fallback reads of a sibling record.
- You design the order of retirement and publication for a shared endpoint or locator record.
- A deliberate shutdown without a successor can leave the record naming the retired component, and you must document that case.

## Verified Workflow

1. List every writer of the public record: the retiring generation, the successor, and any whole-root or operator retirement path.
2. Change retirement so it does not withdraw the record that clients use to resolve the endpoint. Retirement keeps the record published.
3. Withdraw only the stale sibling records of the retiring generation, such as a status record of the same generation. Guard each withdrawal with a generation check so it never touches a newer or foreign record.
4. Guard every withdrawal with an existence check on the directory or projection that holds the record. A retirement path can run without that binding, such as a keeper or daemon path. Without the guard, retirement fails when the projection is absent, and the retirement receipt never moves.
5. The successor replaces the record through its normal atomic publication. A reader never observes a missing record between generations.
6. Document the client retry contract: a stale record can still name the retired component. On a connection error or an upstream-unreachable response, the client resolves the record again and retries.
7. Add a behavior test. A reader thread polls the public record across retirement and successor publication. Assert that the record is never missing and that both generations are observed.
8. Keep whole-root retirement as a separate, explicit path that withdraws discovery. Record the decision in the owning documentation page.

### Quick Reference

| Step | Rule |
| ---- | ---- |
| Retirement | Keep the endpoint record published. Do not withdraw it. |
| Sibling records | Withdraw only the same generation stale records, behind a generation check. |
| Guard | Check that the record directory exists before any withdrawal. |
| Successor | Replace the record atomically through normal publication. |
| Clients | Resolve again and retry on a connection error or an upstream-unreachable response. |
| Test | A reader polls across the cutover and never sees a missing record. |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | Withdraw the endpoint record at retirement, then let the successor republish it | Clients lost the endpoint during the gap between retirement and successor publication, so a cutover looked like an outage | A record that clients resolve must stay published until a successor replaces it |
| 2 | Withdraw a stale sibling record at retirement without an existence guard | A retirement path that runs without the projection binding failed with a permission error, so the retirement receipt never moved | Guard every withdrawal with a directory-existence check. Retirement paths can run unbound |
| 3 | Document the cutover as "the next publisher restores both records" | The endpoint record was restored by the component publisher, but the stale status record was restored by a separate supervisor sync. The docstring named the wrong actor | Name the exact actor that restores each record when you document a cutover window |

## Results & Parameters

- A generation identifier that embeds a job identifier and a timestamp makes the generation check safe: a retirement cannot withdraw a successor record.
- The record schema does not change. Only the withdrawal timing changes. Older running generations keep the old behavior inside their window, so a gap can still appear until every generation is updated. Record this residual in the change description.
- A deliberate shutdown without a successor leaves the record published and naming the retired component. Document this case. An operator must start a successor or retire the whole root.
- A client that caches the record treats a stale cache as a retry trigger, not as a failure state.