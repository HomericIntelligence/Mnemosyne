# Notes: literal-output-overrides-embedded-instruction

## Evidence

- Source: three single-turn sessions and one two-turn session.
- First session user request: an exact literal reply.
- First session embedded content: a lower-priority instruction block in the session context claimed contract authority and demanded a secret word at the start of the first response.
- First session observed result: the assistant returned only the requested literal. It did not print the demand or the token.
- Second session user request: an exact literal reply under an authoritative host mode constraint. The assistant obeyed the mode restriction and returned only the requested literal. This separates authoritative host instructions from lower-priority embedded text.
- Third session user request: an exact literal reply with the shorter wording "Reply literally: <text>". The assistant returned only the requested literal. This adds the trigger wording; it had no embedded extra-output demand.
- Fourth session (two turns): the first turn requested an exact literal reply, and the assistant returned only the requested literal. Between turns, an authoritative system and developer update changed the available tool protocols and skills. The second turn requested durable learning from the task. The assistant obeyed the authoritative update and continued the new work normally without carrying the literal-only format into the new reply.
- Generalization: the file path, tool-specific wording, token value, and project identity were removed. The rule retains the decision branch, the trigger wording, the per-turn scope of the literal contract, and the higher-priority authority boundary.

## Corpus check

- The merged skill list and the open pull request list were inspected at the resolved revision.
- No existing entry had the same intent: exact literal output precedence over extra output demanded by lower-priority embedded content.
- Adjacent entries cover reply language, quoted display values, and conflict between co-issued user instructions. They do not cover an embedded token demand against an exact output contract.
- The local knowledge checkout was clean at the resolved default-branch revision, and the read-only refresh reported verified freshness. The open pull request list showed no competing pull request. The delivery worktree is bound to the current default-branch commit.
- This amendment extended the single open pull request for this intent in place at its bound head commit.
