# Notes: Plan Evidence Claims Verified at the Base

Privacy-safe supporting evidence for `plan-evidence-claims-verified-at-base`.
Identifiers from the source incident (repository, issue, comment, digest, host,
and internal symbol names) stay out of this record; Git history keeps the
authoring context.

## Source case (2026-12)

A two-round plan-review exchange over a plan that makes filesystem access-control
probes treat a capability-absent extended-attribute errno (ENOTSUP / EOPNOTSUPP)
as "no access control list exists" instead of "unknown state". This is a
security-contract flip, so the review checked each evidence claim in the plan
against the pinned base and live behavior on the affected filesystem.

Round 1 verdict: NO-GO with four required findings and one nonblocking
suggestion.

- F-001 (critical), enumeration: the plan's site table omitted a probe reached
  through a wrapped descriptor object and omitted a socket-path probe. On the
  affected filesystem the omitted probe maps the capability errno to "unknown",
  and the evaluator raises a permission error for every entry on the root
  device; two consumer predicates treat "unknown" as non-conforming. The
  omitted socket probe was excluded with live evidence: a bound UNIX socket
  reports only one sockfs protocol attribute through its magic link (no
  capability errno), and the intersection with the access-control attribute
  names is empty, so the probe returns "none".
- F-002 (major), per-site mapping: the repair script maps the list call but its
  fixed-pair attribute read loop re-raised the capability errno. Live check at
  the base: the read call raises the capability errno on the affected mount and
  the not-found errno on the control filesystem. Without a loop mapping the
  repair tool still fails on the affected filesystem (the remediation
  catch-22).
- F-003 (major), constant reuse: the plan claimed reuse of an existing errno
  set with two members, but the constant at the base is a four-member frozenset
  (capability-absent, syscall-absent, permission-denied). The plan itself said
  syscall-absent and permission-denied stay fail-closed. Repair: one new
  two-member capability constant next to the shared helper; the four-member
  constant stays byte-identical as the fail-closed diagnostic discriminator.
- F-004 (major), probe composition: the plan claimed "verified live: the
  proc-magic-link probe returns an empty list on this host, so behavior is
  unchanged". The reviewer re-ran the idiom with the parent descriptor on the
  affected filesystem: the probe raises the capability errno there, so the
  check flips fail to accept by design. Root cause of the author's wrong claim:
  the author's probe parent sat on the control filesystem. Repair: corrected
  evidence, corrected delta, an acceptance node for the path, and a third
  fail-closed oracle flip from the capability errno to the permission-denied
  errno.
- F-005 (minor suggestion): two reproduction-table rows quoted messages from
  harness-invented display labels that do not exist at the base; production
  call-site display values differ from the harness arguments. One oracle test
  described as injecting an errno-bearing error actually injects a bare
  OSError with no errno; that generic oracle stays unchanged.

## Round-2 author mechanics that worked

- Fresh canonical snapshot, then inspect: `awaiting_author`, four required
  findings open, one nonblocking suggestion.
- Prepare the plan revision with one `fix` response per required finding. The
  nonblocking suggestion stayed out of the response list and its substance was
  repaired in the visible artifact.
- Re-prepare against a fresh snapshot and compare byte identity: same body
  digest, operation digest, and precondition. Then publish one update of the
  plan comment, read back with a fresh snapshot, verify publication, and
  inspect: `awaiting_reviewer`, next action `prepare_review`.
- The visible plan carried a short round-2 delta section at the top that named
  each finding and its repair, so the reviewer could re-check quickly. Scope
  stayed unchanged (same paths), so the scope-change reason stayed null.

## Verification detail (generalized)

- Exhaustive sweep at the pinned base over the two code trees for every
  spelling of the probe family (direct list and get calls, plus wrapped
  descriptor-object attribute calls) returned nineteen probe calls in ten
  files, grouped into twelve site rows; two rows were the round-1 additions.
- Live probes on the affected mount: list and get of a POSIX access-control
  attribute both raise the capability errno; the control filesystem returns an
  empty list for list and the not-found errno for get.
- Socket anchor: a bound UNIX socket bound under the affected mount reports one
  protocol attribute via the magic link; the access-control name intersection
  is empty.
- Oracle inventory: three pre-existing capability-errno-injecting fail-closed
  oracles flipped to permission-denied injection; one generic oracle injecting
  a bare OSError stayed unchanged; a test-only environment-variable tombstone
  had zero production references at the base.

## Evidence limits

- The findings and the repairs were verified in one session against the pinned
  base and one host with the affected filesystem.
- The plan was not implemented before this lesson was written.
- The advice has not yet been applied to another review exchange.
