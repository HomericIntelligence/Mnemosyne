# Notes: state-machine-vocabulary-vs-code-objects

Supporting evidence for the main skill. Generalized from one independent plan-review session; no repository, issue, host, or path identifiers.

## Source shape

- One independent, round-1 issue-plan review of a documentation-architecture page for a lifecycle state machine.
- The issue mandated the state names `proposed -> active -> superseded` and required the plan to verify the states and transitions against the current code and tests.
- The plan was docs-only: create one page, add one navigation entry, no deletions.
- Review verdict: GO, coverage complete, zero required findings, three non-blocking observations (all outside this skill's intent).
- Evidence was read-only at a pinned base commit in a detached worktree.

## Code observations (generalized)

- The stored record has an immutable identifier, a kind field with closed values, a lifecycle field with closed values, lifecycle and membership generation integers (both default 1, minimum 1), a policy field with a closed two-value literal, and a member collection.
- The command union has no command that changes the policy field. Policy is assigned at creation and at bootstrap.
- The target guard checks four conditions: the target is the custom kind, the expected lifecycle generation is current, the expected membership generation is current (a separate check from lifecycle state), and the current lifecycle state does not prohibit the mutation.
- The grant-member and revoke-member branches each increment the generation by one.
- A durable intent record is written before the first state change. It carries the command, the proposed generation, and the proposed map and domain digests. An outcome record carries the literal outcome values `completed` and `uncertain`, plus an error code literal `state_mismatch` that is present exactly when the outcome is `uncertain`; a validator enforces that pairing.
- The recovery path writes an `uncertain` outcome with the current map digest and `state_mismatch` when the stored state does not match the proposal. It adopts the proposed map only when both stored digests already match the proposal, so replay alone does not advance the map.
- Tests: one lifecycle test asserts that a retired domain keeps membership generation 3 at the end of a long mutation sequence; one registry test asserts the bootstrapped default policy.

## Vocabulary check results

- `grep -n "superseded" <module>`: no matches.
- `grep -n '"active"' <module>`: no matches. The substring `active` occurs only inside a policy value literal (a user-state policy name), never as a state name.
- `proposed` appears only as field-name prefixes on the intent record and in recovery code.
- `Literal[...]` inventory of the module: command operation values, controller principal, record types, outcome values, error code, lifecycle states, and policy values. The mandated state names are absent.
- Conclusion: `proposed`, `active`, and `superseded` are requirement vocabulary mapped onto a counter with intent and outcome records, not named code objects. The plan disclosed this and required mismatch reporting, so the review accepted it as a faithful model reading.

## Supporting checks from the same review

- Strict documentation build at the pinned base commit: exit 0, zero warning lines, about 2.5 seconds.
- An all-refs path log for a cited template file returned no commits: the file and its directory never existed in the repository history. This proved the plan's attribution and identified a sibling plan's attribution as wrong. The difference did not change the shared dependency mechanism, so it stayed non-blocking.
- No live reference bound the planned page path at the base commit.

## Limits

- verified-local: one review session, read-only at one pinned base commit.
- The page implementation, the re-established structural test, and the canonical template were absent at base and were delivered by a separate dependency issue. The review did not run an implementation build.
- The review base differs from the planning base only by unrelated merged documentation work; all cited anchors were read at the review base.
