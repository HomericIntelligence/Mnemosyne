# Notes: guard-relaxation-lifecycle-threading

Privacy-safe supporting evidence for the main entry. The main entry owns the rule; this file records provenance and the verification limit.

## Provenance

- Source: a bounded plan-and-review exchange on a fail-closed root-binding change that added an opt-in relaxation for one approved filesystem type.
- Round 1 review raised two required findings against the plan draft:
  1. The plan threaded the relaxation into the top-level admission call sites only. It left the fail-closed default at two helpers invoked inside admission (the deployment-chain walk) and at two methods on the admitted object (revalidation and a deployment-file read). Static call-graph inspection showed the object would admit and then deny at the first post-admission check.
  2. The probe helper took a caller-supplied path for the filesystem lookup. The descriptor-based guard call sites have no path, and a caller path would re-open a time-of-check/time-of-use window that descriptor identity checks exist to close.
- Round 2 accepted the corrected plan: the policy is threaded through the admission helpers, stored as a frozen field on the admitted object with an empty fail-closed default, and used by revalidation and post-admission reads. The probe resolves the object's path through the process file-descriptor link and returns unknown (fail closed) on any read or parse failure.
- The same review also required a superseding decision record for the accepted limitation, because the repository policy forbids environment-variable bypasses and previously removed such an escape hatch. That is repository policy, not part of this rule.

## Call classes observed

| Class | Example role | Where the policy comes from |
| --- | --- | --- |
| Top-level admission | Opens the root, runs checks, returns a binding | Configuration owner passes it as an argument |
| Admission helper | Walks suffix components and runs the same guard on each | Parameter passed from the top-level admission call |
| Admitted-object method | Revalidation, read of a child file, duplicate descriptor | Frozen field stored when the object was created |
| External module-level caller | Separate admission paths that import the helper functions directly | Default empty policy; stays closed, recorded as follow-up |

## Verification limit

- No test executed this rule. The evidence is static call-graph inspection during a plan review: the helper call sites inside the admission function and the method call sites on the admitted object were enumerated from source.
- The failure shape (admit then deny) follows directly from the call graph: the admitted-object methods invoke the same guard function without the policy argument, so they take the strict default.
- No implementation of the corrected design existed when this entry was written.
