# Head-bound CI evidence — supporting evidence

These notes support the v1.2.0 amendment. They generalize the source material. They contain no repository, organization, issue, run, or host identifiers and no private measurements.

## New decision branch

An event-gated CI system wanted to avoid duplicate execution for repeated approval on an unchanged source. A first plan limited reuse to named approval, reopen, and ready-for-review events on ordinary targets. That plan was incomplete: an unrelated-label path still used the older aggregate reuse rule. Because ordinary and stricter runs shared one check name, that path could accept ordinary evidence for a stricter target.

The final rule applies both identities at every consumer:

- exact tested source and workflow revision;
- validation coverage, base, trust, and artifact profile;
- current event policy;
- previous result publisher and required terminal outcome;
- gate, aggregate, publisher, and concurrency grouping decisions.

A compatible ordinary event can use an earlier result only when all these identities and the policy permit it. A changed source or profile requires a new run. An event that requires full work must leave the no-op concurrency group. A skipped aggregate is not proof of intentional reuse; it must complete with an explicit reuse result.

## Verification shape

The behavior harness extracted the shipped workflow shell and passed raw completed-check pages through its actual result filter. Fixtures covered both completion orders, skipped and empty results, API failure, ordinary and strict targets, supported and unsupported head forms, and query behavior at the gate and aggregate. Baseline runs exposed the intended gaps before the corrected event matrix passed.

Hosted acceptance occurred in this order:

1. The selected source completed the applicable full validation and the trusted branch gate passed.
2. A repeated approval event did not change the source.
3. Heavy jobs skipped or did not materialize. The required aggregate completed successfully and explicitly recorded reuse for that exact source. The trusted branch gate passed again.

The incompatible-profile fixtures continued to choose full validation rather than an ordinary result. These records separate an intentional reuse contract from a green aggregate whose upstream tests never ran.

## Scope limit

The amendment does not establish a universal right to skip validation. Repository policy defines when an earlier result may satisfy a gate. A changed source, trust boundary, test inventory, base requirement, or artifact requirement requires compatible new evidence. A missing or unreadable result cannot become success through an aggregate or timeout.
