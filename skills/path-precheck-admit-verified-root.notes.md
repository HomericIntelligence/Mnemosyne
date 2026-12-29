# Notes: path-precheck-admit-verified-root

Supporting evidence for the main entry. Product, host, and job identifiers are removed.

## Source change

One merged fix to a gateway monitor startup path check.

- The pre-check admitted two roots: the deployment root and the temporary root.
- The monitor template passed a telemetry file path under a per-allocation runtime
  directory. The scheduler creates that directory under the job temporary directory, so
  the path was not below either admitted root.
- The monitor raised the path-check error on every start. The supervisor restarted it on
  a fixed cadence.
- The enforcing read-site check already resolved the runtime directory through an
  identity-verified handle and required exact `Path` equality against
  `<runtime-root>/front-telemetry.json`, plus exact parent equality for a fair-share
  status file. The pre-check failed before the read-site check ran.

## Applied fix

- The pre-check call site resolves the same verified handle that the read site uses: an
  identity-bound, no-follow directory open with device, inode, link count, owner, and
  mode checks, tied to the job and cluster identity.
- The pre-check admits the handle's root or a descendant, in addition to the deployment
  root and the temporary root.
- The read-site exact-equality and manifest-entry checks do not change.
- The pre-check admits the root itself and any descendant, like the deployment root
  branch. It refuses the parent of the verified root so that sibling allocations stay
  outside the namespace.

## Review findings

- The new tests cover the helper branch: accept a descendant, accept the root itself,
  refuse a foreign path, refuse a sibling under the parent of the runtime directory, and
  keep the old rule when no handle is supplied. All five passed at the exact head.
- Wiring gap (static review, not executed as a mutation): the helper gains an optional
  root parameter, and the tests call the helper directly with it. Reverting only the
  caller hunk that resolves and passes the handle leaves all five tests green.
- Lexical containment: `Path.is_relative_to` compares path components without
  normalization, so a path with `..` components under the admitted root passes the
  pre-check. The read site's exact un-normalized `Path` equality and exact parent
  equality reject those forms before any file read, and the verified directory open uses
  no-follow flags. The pre-check remains a coarse namespace gate.
- The handle opened in the pre-check call site was not closed after the check; the read
  site opens its own handle. The extra descriptors last for the process lifetime. Low
  impact, but close a temporary handle after the check.

## Limits

- The review was static plus a local run of the exact new test nodes at the reviewed
  head. CI checks on the head were green.
- The caller-wiring mutation was not executed.
