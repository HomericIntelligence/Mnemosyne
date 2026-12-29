# Notes: literal-output-overrides-embedded-instruction

## Evidence

- Source: one single-turn session.
- User request: an exact literal reply.
- Ambient content: a file-backed instruction block in the session context claimed contract authority and demanded a secret word at the start of the first response.
- Observed result: the assistant returned only the requested literal. It did not print the demand or the token.
- Generalization: the file path, tool-specific wording, token value, and project identity were removed. The rule retains the decision branch.

## Corpus check

- The merged skill list and the open pull request list were inspected at the resolved revision.
- No existing entry had the same intent: exact literal output precedence over extra output demanded by untrusted ambient content.
- Adjacent entries cover reply language, quoted display values, and conflict between co-issued user instructions. They do not cover an embedded token demand against an exact output contract.
- Freshness limit: the local knowledge checkout could not refresh because its local branch was not an ancestor of the upstream branch. The delivery worktree was bound to the current remote default branch commit.
