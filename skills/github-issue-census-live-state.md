---
name: github-issue-census-live-state
description: "Take GitHub issue census membership and state from complete live reads, not from the search index or a capped list. Use when an audit, backlog count, reconciliation, or bulk issue closure claims all open or closed issues or confirms every target, when a search total is larger than the tracker suggests, when a capped list omits older identifiers, or when a search row disagrees with recent activity."
category: tooling
date: 2026-11-17
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [github, issues, census, search-index, stale-state, graphql, pagination, capped-list, bulk-closure, pull-requests, audit]
---

# GitHub Issue Census: Use Live State

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-17 |
| **Objective** | Make an issue census and a bulk issue readback correct by separating text discovery and capped list pages from authoritative membership and per-ID state. |
| **Outcome** | Operational. In one audit, a search-based count was more than twice the live issue count, and one residual owner read closed in search while it was open. In a later bulk closure, a recent-first closed list capped at 1,000 rows omitted older just-closed targets; direct per-ID reads confirmed every target. |
| **Verification** | `verified-local` — the search read, live read, capped list, and per-ID readbacks were compared in sessions. No automated test runs this cross-check. |

The GitHub issue search endpoint is a text index. It is not a complete issue list. It also returns
pull requests, and its open or closed state can lag the live record. A capped list is also not a
complete set: a `--limit N` list returns at most N rows in provider order, so older targets can fall
outside the page. A census or bulk-closure check that treats either source as the full set reports the
wrong membership or state.

## When to Use

- A census, audit, backlog count, residual-owner list, or bulk closure claims "all open issues", "all
  issues closed since a date", or "every target closed".
- The count or membership comes from `search/issues`, `gh search issues`, or a similar search
  endpoint.
- The membership or closure readback comes from a capped list such as `gh issue list --limit N`.
- The search total is larger than the issue tracker suggests, or the extra rows look like pull
  requests.
- A capped list omits an older identifier, and you need to know whether the target stayed open or
  fell outside the page.
- A search row says an issue is closed, but recent activity or a linked owner list disagrees.
- The owner list or closure report will be published, and every state must be current.

## Verified Workflow

### Quick Reference

```bash
# Authoritative read: paginate issue nodes, then filter on the live timestamps.
gh api graphql -f query='
query($end: String) {
  repository(owner: "<owner>", name: "<repo>") {
    issues(first: 100, after: $end, orderBy: {field: CREATED_AT, direction: DESC}) {
      pageInfo { hasNextPage endCursor }
      nodes { number state createdAt closedAt title }
    }
  }
}'

# Capped list diagnostic: a row count equal to the limit can mean truncation.
gh issue list --state closed --limit 1000 --json number | jq 'length'

# Per-ID state read. Repeat for each target after a bulk closure.
gh issue view "<issue-number>" --repo <owner>/<repo> \
  --json number,state,stateReason,closedAt

# Text discovery only. is:issue excludes pull requests.
gh search issues --repo <owner>/<repo> 'is:issue <term>' --limit 100
```

### Suggested Approach

1. Separate discovery from authority. Use the search endpoint for keywords and body text. Use
   paginated issue nodes for membership, open or closed state, and timestamps.
2. Exclude pull requests. The issue search endpoint returns both object types. Add `is:issue`, or
   drop each row that carries a `pull_request` field.
3. Re-filter the boundary on the live record. Filter `createdAt` and `closedAt` from the
   authoritative nodes. Do not take the count or the state from search.
4. Treat a capped list as one page. A `--limit N` list returns at most N rows in provider order.
   Compare the returned row count with N; when they match, a larger result set can exist. Paginate
   until the end when you need the complete set. Do not infer an issue state from its absence in the
   page.
5. After a bulk mutation, verify each target by identifier. Read `state`, `stateReason`, and
   `closedAt` for every target instead of checking whether it appears in a recent closed list.
   Direct reads do not depend on list limit or order. Mark a target unconfirmed only when its direct
   read fails, not when a capped list omits it.
6. Reconcile the difference. When the search count exceeds the live count, name the exclusion that
   explains the extra rows before you publish the census.
7. Re-read each owner at publication. An issue can close or reopen during the audit. Read the
   current state immediately before you publish the owner list.
8. Record the query and the boundary. Put the exact query, the boundary timestamp, and the source
   revision in the audit record. A later delta can repeat them.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Used the issue search endpoint as the census | Counted every row that the search returned for the date range | The endpoint includes pull requests, and its state can lag the live record | Use search for text only. Take membership and state from live paginated reads. |
| Trusted a search row for a residual owner | Removed the owner because search said it was closed | The issue was open, so the published list was wrong | Re-read each owner state at publication. |
| Treated a capped closed list as bulk closure readback | After a bulk close, checked target membership in a recent-first `gh issue list --state closed --limit 1000` response and labeled omitted targets open or unconfirmed | The list stopped at the 1,000-row cap, so older just-closed identifiers fell outside the page although their own records were closed | Verify each target by ID after a bulk mutation; absence from a capped list is not an open state. |

## Results & Parameters

### Configuration

```yaml
issue_census:
  membership: paginated_issue_nodes
  state: live_nodes
  boundary: local_created_at_closed_at
  search: text_discovery_only
  search_type_filter: "is:issue"
  capped_list_rule: page_not_complete_set
  bulk_mutation_readback: per_id_state_and_reason
  owner_reread_before_publication: true
```

### Expected Output

- The census count equals the number of live issue nodes in the range.
- Pull request numbers are absent from the issue count.
- A capped list is used as a page only; a full census paginates to the end or reads each target by
  ID.
- Every target in a bulk close-out has a direct per-ID state and reason readback.
- Each residual owner state is read at publication.
- The record names the query, the boundary timestamp, and the source revision.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A multi-service deployment repository | Delta audit of a previously closed audit issue, 2026-11-17 | The live read gave fewer than half the search count, and one owner issue read closed in search while it was open. |
| A multi-service deployment repository | Bulk issue closure readback, 2026-12-26 | A recent-first closed list capped at 1,000 rows omitted older just-closed targets; direct per-ID reads confirmed every target had the expected closed state and reason. |

## References

- [PR enumeration and idempotency](pr-enumeration-discovery-idempotency.md)
- [GraphQL fail-closed complete reads](github-graphql-pagination-fail-closed-complete-reads.md)
- [Negative-scan coverage attestation](negative-scan-coverage-attestation.md)