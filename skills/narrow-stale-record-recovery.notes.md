# Narrow stale-record recovery — supporting evidence

## Observed failure

A durable schema-2 lane receipt carried a nested dirty claim with an invalid
identity value. The shared receipt parser called the nested claim parser and
let its binding error escape. The generic reader had no catch for that error
type. The claim operation's broad failure mapping returned one fixed terminal
error, so the lane stopped with no work preserved and no commit.

The same shared receipt reader also serves other operations:

- a finalization operation that returns its own terminal finalization error;
- a publication admission path that returns an ownership error;
- several inspection, repair, and cleanup paths.

## Plan-level decision

An earlier plan revision translated the nested failure in the shared receipt
parser. Review rejected that approach because the finalization and admission
paths would change their error mapping. Moving the translation into the shared
parser can turn their terminal error into a timeout or into a different
ownership error. Revision 2 limited the translation to one new reader that the
claim operation calls once.

## Behavior verification

The focused tests pinned these boundaries:

1. Target reader: a corrupted nested claim raises the typed recoverable cause
   with the original binding error as its cause. The generic reader still
   raises the original binding error. A non-binding failure (malformed JSON)
   is not translated.
2. Recovery: one unique archive holds the exact stale bytes with owner-only
   mode. The worktree path, branch, registration, and content snapshot do not
   change. The replacement receipt is schema 2 with an armed claim, a different
   nonce, an advanced generation, and digests that match the current content.
3. Re-entry: the recovered claim result flows through the stage and returns
   the continue-to-implement result, not a terminal failure.
4. Strict write: arming an invalid claim raises and leaves the stored record
   unchanged.
5. Successor-write failure: when the atomic receipt write raises after the
   archive step, the original stale receipt bytes and the worktree stay in
   place, one archive exists, and the result is the terminal claim failure with
   no retry loop.
6. Non-recovery callers: corrupting the stored nested field keeps the
   finalization terminal error and the publication ownership error. Neither
   becomes a timeout.
7. Archive before write: the archive write and state-directory fsync occur
   before the successor write. A valid replacement record that parses cleanly
   returns no archive path and leaves the live record untouched.
8. Boundary cases: a missing nested field, a non-schema-2 envelope, a foreign
   owner, and an unsafe read do not enter recovery. Each returns or raises on
   its current path.

## Test-harness note

A first end-to-end stage test placed the stale schema-2 receipt before the
stage discovery step. Discovery reads the same receipt and failed at its own
clean-writer check before the claim read boundary. The repaired test puts the
stale record in place at the claim read boundary, and the claim result then
routes the stage to the implement wait state.

## Legacy evidence note

The prior evidence for the pre-repair failure is the shared receipt reader and
the claim operation's failure mapping. The recovery route reuses the existing
plain-receipt reset construction and the existing fresh-claim builder. It does
not call the absent-lane cleanup helper and does not change the nested claim
parser.
