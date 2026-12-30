# Partial Config Test Fixture Additive Default Notes

## Supporting evidence

A focused test run executed a behavior test for a capacity-shortfall warning.
The test copied a shared deployment profile and changed the new per-target
capacity cap. Its assertion expected a total made from the gateway and floor
parts.

The actual warning included an additional block for an inherited idle elastic
baseline. The calculation computes the elastic surplus as the larger of the
ceiling-derived surplus and the configured baseline, then adds the floor and
shared parts. The profile copy did not change the shared baseline to zero, so
the new cap could not bound the full elastic contribution.

Source inspection confirmed this composition. The failure came from incomplete
control of additive contributors in the test fixture, not from the aggregation
order in this path.

## Verification limits

The source task was a read-only test run. The repair was not applied or
re-tested. The evidence supports the diagnosis and the fixture-isolation rule.
Use a repository's normal focused test procedure to verify a repair.

## Privacy

The source repository, job identifiers, configuration names, host paths, and
numeric production settings are omitted.
