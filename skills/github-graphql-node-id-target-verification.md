---
name: github-graphql-node-id-target-verification
license: BSD-3-Clause
description: "Verify that a GraphQL node ID names the intended repository and object before a forge write targets it. Use when: (1) a comment, discussion reply, label, reaction, or other write addresses an object by node ID, (2) a node ID came from a prior turn, a summary, memory, or another repository's query result, (3) a mutation reports success but readback shows a different repository or object, or (4) you must delete and re-post a write that landed on an unrelated repository's object."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - github
  - graphql
  - node-id
  - global-node-id
  - target-verification
  - repository-binding
  - mutation
  - forge-write
  - misrouted-write
  - remediation
  - readback
  - discussion-comment
---

# Verify the GraphQL Node ID Target Before a Forge Write

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Keep a GraphQL write that addresses an object by node ID on the intended repository and object. |
| **Outcome** | Operational rule from one comment write that landed in the wrong repository. A discussion comment sent with an unverified node ID was deleted and re-posted to the node verified for the intended discussion. |

GitHub GraphQL node IDs are global across the forge. They are unique across all
repositories, not within one repository. A stale, mistyped, or reused node ID can
therefore name a real object in a different repository, and a mutation that
accepts that ID succeeds there without an error. The write must bind its target
to the intended repository and object before it runs; a successful response is
not proof of the target.

## When to Use

- A GraphQL mutation addresses an object by node ID: a comment, a discussion
  comment, a review, a label, a reaction, or a sub-item.
- A node ID came from a prior turn, a conversation summary, memory, another
  repository's query result, or an edited copy of another identifier, instead
  of a lookup in the intended repository.
- The intended target shares text or a board with other repositories, so the
  node ID and the surrounding context can belong to different repositories.
- A mutation reports success, and a readback or URL shows a different repository
  or object.
- A write landed on an unrelated repository's object and must be removed.

## Verified Workflow

### Quick Reference

```bash
# 1. Resolve the node ID inside the intended repository, in the write path.
gh api graphql -f query='query($owner: String!, $name: String!, $number: Int!) {
  repository(owner: $owner, name: $name) {
    discussion(number: $number) { id number repository { nameWithOwner } }
  }
}' -f owner=OWNER -f name=REPO -F number=NUMBER

# 2. Verify any node ID that the scoped lookup did not produce.
gh api graphql -f query='query($id: ID!) {
  node(id: $id) {
    __typename
    ... on Discussion { number repository { nameWithOwner } }
    ... on DiscussionComment { discussion { number repository { nameWithOwner } } }
    ... on Issue { number repository { nameWithOwner } }
    ... on IssueComment { repository { nameWithOwner } issue { number } }
  }
}' -f id="$NODE_ID"
# Stop when nameWithOwner or the object number does not match the intended target.

# 3. After the mutation, read back the created record and confirm its repository,
#    parent object number, and body.

# 4. On a misrouted write: delete the misplaced record, confirm the deletion,
#    report the incident, then resolve the intended node again and re-post once.
```

### Suggested Approach

1. **Treat a node ID as a global address, not a repository-scoped handle.** A
   node ID is unique across the forge. A valid-looking ID can name an object in
   a different repository, and the mutation that accepts it succeeds there.
2. **Resolve node IDs inside the intended repository in the write path.** Take
   the `id` from a query scoped to the intended `owner/name` and object number
   immediately before the mutation. Do not reuse a node ID from memory, a
   conversation summary, a previous session record, or another repository's
   output. Do not derive one ID from another ID.
3. **Assert the target identity before the mutation.** When a node ID did not
   come from the scoped lookup in step 2, query `node(id:)` and compare the
   object's repository (`nameWithOwner`), type, and number with the intended
   target. A comment node exposes its parent thread; read the repository and
   number through that parent. Stop on a mismatch and resolve the object again
   from its repository and number. Pass only a verified `id` as the mutation's
   input variable.
4. **Read back after the write.** Fetch the created record, or its parent
   thread, and confirm the repository, parent object number, and body. A
   successful mutation proves only that some write happened.
5. **Contain a misrouted write immediately.** Find the object that the wrong
   node ID addresses, delete the misplaced record with the matching delete
   mutation, and confirm the deletion. Report the incident to the user with the
   affected repository and object. Then resolve the intended node in the
   intended repository and redo the write once. Do not reuse the failed ID.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Posted a coordination comment to a discussion node ID that was not checked against the target repository | Sent the discussion-comment mutation with a node ID for the intended coordination thread | The node ID did not belong to the intended repository's discussion. Node IDs are global, so the mutation succeeded on an unrelated repository's discussion | Resolve the node ID in the intended repository and compare repository and number before the mutation; read back the created record to confirm the target |

## Results & Parameters

```text
lookup scope:         repository(owner:, name:) -> object(number:) -> id
verify before write:  node(id:) -> repository.nameWithOwner, __typename, number
mutation binding:     verified id as a GraphQL variable only
settle after write:   readback -> repository, parent number, body
misroute recovery:    delete -> confirm deletion -> report incident -> re-resolve -> re-post once
```

- GraphQL strings use raw `-f`; an `Int` variable such as `number` uses typed
  `-F`.
- On a comment node, read `repository` through the parent thread: a
  `DiscussionComment` has `discussion { number repository { nameWithOwner } }`
  and an `IssueComment` has `repository` and `issue { number }`.
- The delete mutation depends on the object type: `deleteDiscussionComment`,
  `deleteIssueComment`, or `deletePullRequestReviewComment`. Confirm the
  mutation and its input in the schema before the remediation.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A multi-repository automation workflow | 2026-10 — a discussion-comment write sent to an unverified GraphQL node ID landed on an unrelated repository's discussion | verified-local — the comment was deleted immediately and re-posted to the node verified for the intended discussion |

## References

- [GitHub GraphQL API: Using global node IDs](https://docs.github.com/en/graphql/guides/using-global-node-ids)
- Related skill: [github-graphql-fail-closed-mutation-proof](./github-graphql-fail-closed-mutation-proof.md) — response validation, error classification, and mutation receipts after dispatch.
- Related skill: [session-cwd-path-alias-repo-binding](./session-cwd-path-alias-repo-binding.md) — repository binding for writes that resolve the target from the working directory.
- Related skill: [automation-graphql-parameterisation-prevent-injection](./automation-graphql-parameterisation-prevent-injection.md) — `-f` versus `-F` variable encoding at the CLI boundary.
