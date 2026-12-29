# Notes: continuation prompt after verified publication

Supporting evidence for `continuation-prompt-after-verified-publication.md`. Main-file rules stay in the main file; this file holds the session-grade detail.

## Verified context (privacy-generalized)

Source session: one delegated independent issue-plan review exchange in a private documentation repository. The worker took a canonical issue snapshot, ran the exchange helper inspect command, verified the plan evidence at the declared base commit, prepared a round-1 reviewer assessment with a GO verdict and one nonblocking suggestion, re-prepared against a fresh snapshot, published the prepared comment body, ran the helper publication verifier, and ran inspect after publication.

The review exchange protocol keeps one canonical review comment for the role. The protocol helper derives the requirements identity from the snapshot bytes, and the publication verifier compares the live body with the prepared operation.

## Observed sequence

1. The helper returned `verified` for the create operation with a publication receipt: operation digest, prepared and read-back body digest, comment identity, and verified precondition digest. The reduced state digest was recorded.
2. The worker sent a final report with the verdict, findings, receipt identifiers, and inspect-after state, and stopped for the next role.
3. After the report, the parent sent a continuation prompt that asked to continue the interrupted work. The worker took a fresh snapshot and ran inspect. The live review comment identity, body digest, and state digest equaled the receipt. The inspector reported `next_action: finalize`, which belongs to a different role. The worker reported completion read-only and made no write.
4. A second identical continuation prompt arrived. The same fresh snapshot and inspect again matched the receipt. The worker again reported completion read-only, restated the verified state, and named the remaining finalization action.
5. On the next turn, the worker's temporary workspace was absent. The live forge state and the receipt values in the prior report were sufficient for the read-only confirmation.

## Near-miss: placeholder digest in visible content

The reviewer's visible content draft named a visible-content digest prefix typed from memory. The prefix was not the hash of the prepared visible bytes. The worker computed the SHA-256 of the exact visible bytes, replaced the placeholder before calling prepare, and the publication verifier then confirmed the exact body digest. A visible-content digest is a checked value; compute it from the exact bytes and insert it only from the computed output.

## Verification limits

- Single-session evidence. The duplicate-write rejection path was not attempted because the protocol forbids a second canonical review marker; the read-only confirmation path was observed twice against the live forge.
- The helper readback compared the full comment body digest; the continuation check compared artifact identity, body digest, state digest, requirements digest, and peer digest from the fresh snapshot.
