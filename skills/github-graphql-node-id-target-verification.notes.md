# Notes: github-graphql-node-id-target-verification

Supporting evidence for the main skill. Generalized from one live incident;
identifiers are omitted under the privacy rules.

## Incident record (2026-10)

1. A coordination comment for a pull-request delivery was posted through a
   GraphQL discussion-comment mutation. The node ID used as the target had not
   been verified against the intended repository before the write.
2. GitHub assigns global node IDs across the forge. The node ID addressed a
   discussion in an unrelated repository, and the mutation succeeded there.
3. Readback showed the comment on the unrelated repository's discussion. The
   misplaced comment was deleted immediately.
4. The intended discussion was resolved in the intended repository, and the
   comment was re-posted to the verified node. The incident was reported to the
   user with the affected repository and object.

## Schema observations

- `Discussion` exposes `number`, `repository { nameWithOwner }`, and `url`.
- `DiscussionComment` exposes `discussion { number repository { nameWithOwner } }`
  and does not expose a direct `repository` field.
- `IssueComment` exposes `repository { nameWithOwner }` and `issue { number }`.
- A direct node lookup (`node(id:)`) returns the object type; an inline fragment
  reads the fields of the expected type.
- The mutation type exposes `addDiscussionComment`, `deleteDiscussionComment`,
  `deleteIssueComment`, and `deletePullRequestReviewComment`.

## Verification notes

- The scoped lookup query in the main skill and the `node(id:)` verification
  query were executed read-only against the live API and returned the same
  repository and number for the same discussion node.
- The list of delete mutations was read from the live schema.

## Limits

- Evidence comes from one incident on the GitHub GraphQL API for one object
  type (a discussion comment).
- The delete mutation arguments were confirmed by name only; each object type
  has its own input shape.
