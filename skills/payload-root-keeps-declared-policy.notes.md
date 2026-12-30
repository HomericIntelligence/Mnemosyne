# Notes: payload-root-keeps-declared-policy

Supporting evidence for the main entry. Generalized; project, environment, and
account identifiers are removed.

## Defect evidence shape

A read-only conformance checker walked managed root trees in two phases:

- an authority walk that checked declared manifest paths and generic
  undeclared entries; and
- a payload walk that scanned model, image, runtime, and interpreter trees for
  generic invariants and an informational count.

The payload matcher used prefix matching. A pattern for a top-level directory
matched the directory itself and all its contents. The authority walk tested
the payload matcher before it looked up the policy for the entry. As a result,
the payload root was queued immediately and the authority walk never emitted
the declared policy findings for that root.

The payload phase then opened the same root with no policy context. Its record
status became unclassified, and it emitted an undeclared row for the root.
That row replaced the declared result with a generic pass or generic invariant
findings. A wrong directory mode outside the generic shared-write rule was not
reported for manifest-owned payload roots.

## Correction shape

- On a payload matcher hit, look up the declared policy for the matched path.
- If a policy exists, emit its declared findings from the authority
  observation. If no policy exists, emit the generic undeclared checks once
  with the payload path class.
- Queue the root for payload traversal only when it is a same-device
  directory with an open descriptor.
- In the payload phase, use the root observation for traversal and the
  informational leaf count. Do not re-emit a root finding row.
- Keep the authority and payload time budgets separate. A payload timeout
  still leaves authority findings in the report.

## Focused test coverage

Temporary-directory tests covered these arms:

- wrong mode on each literal manifest-owned payload root across the cluster and
  deployment policy groups;
- wrong mode on a wildcard child payload root below a public cluster parent;
- a conforming root with no undeclared or unclassified row and with its
  informational payload count;
- a root with no declared policy that receives one generic result;
- a zero payload budget that still reports authority findings and the payload
  timeout row.

All focused scanner, configuration, and release tests passed after the
correction. The tests use local temporary directories only, so they do not
prove storage-specific ACL behavior on a network filesystem.
