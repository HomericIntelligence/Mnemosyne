# Tolerant reader cross-version records — supporting evidence

## Breaking change with a deployed strict reader

A service published a discovery record with a new schema version. The new
record removed four required fields and added several fields that an older
deployed reader forbade. That reader was installed on worker hosts and could
not be rebuilt before the publisher rolled out. Calls failed with a missing
key error in one path and a strict validation error with ten findings in
another path.

The repair kept the predecessor field set at the original public path and
published the complete new record at a separate versioned path. Current
readers use the versioned path. An older strict reader keeps parsing the
path it already knows. A behavior test parses the predecessor projection
with a strict reader and the new record with the current reader.

### Decision value

A tolerant read model fixes additive-field failures in readers that can be
rebuilt. It cannot repair a reader already deployed with a strict model and
different required fields. In that condition, treat the public path as a
versioned interface: preserve the old shape at the old path and add a new
path for the new schema.

## Reader path selection with dual records

The writer-side repair was not sufficient. Current standalone readers still
derived the predecessor path. That path kept the predecessor projection, which
had no deployment identity. A schema-2 credential lookup therefore received an
empty identity and failed, even after a successful login wrote the credential
under its deployment key.

The reader-side repair made every standalone reader resolve a selected
predecessor path to the versioned sibling beside the predecessor target. It
covered an absolute path, a root alias symlink, and a bare relative name
selected from the record directory. It applied the resolution before selector
conflict checks and after lazy refresh assignments. When no versioned sibling
exists, the reader keeps the predecessor path. Tests published both records,
exercised every reader boundary, and compared the predecessor bytes before and
after each run. A predecessor-only deployment kept its existing behavior.

### Decision value

Path-level versioning has two sides. The writer must keep the predecessor shape
at the old path for deployed strict readers. Every current reader must resolve
the old path, its alias, and a bare relative name to the versioned sibling
before it reads identity. A writer-side projection alone leaves current readers
on the predecessor record. A reader-side resolver alone cannot help deployed
strict readers that cannot be rebuilt.

## Deferred consumer path stability

The reader-side repair resolved a bare relative predecessor name to the
versioned sibling, but it kept the result relative. The install-time path worked
because the process ran in the directory that held the name. A generated
credential helper then stored that relative path. A later invocation from
another working directory could not open the record and resolved an empty
identity. A generated plugin with the same stored path fell back to the
deployment and endpoint from install time.

A path rewrite is not a stable canonical value when it keeps the selecting
process's working directory. A reader that writes a path into a generated
helper, plugin, refresher, or scheduled job must store an absolute path, or
resolve the path at read time against a stable base. The behavior test must
execute the generated consumer from a different working directory. A test that
runs only in the selection directory does not show this failure.

## Preserved values during a runtime-policy migration

Source evidence: a reviewed and merged runtime-policy migration moved per-record
scaling limits to one global budget. Two supported predecessor releases still
read paired per-record limits and enforced dependent floors. The first design
kept the old record shape but recalculated the old limit from the new budget.
Review showed that this could reduce work that the older release had accepted.
Zero and sub-unit current values also had no valid representation under the old
validation contract.

The accepted design captured the exact old values before the first current
write and carried those values through later compatibility projections. The
current release ignored the old policy fields. Changes to the global budget did
not rewrite predecessor records. A deployment with no supported predecessor
reader emitted no compatibility record. A record first created during the
mixed-release window used the documented predecessor initialization contract,
validated before any externally visible side effect, while the current release
continued to use only the global budget.

## Shared dependent fields and legacy writers

A later review found that preserving the old maximum was insufficient when a
shared minimum or dependent offset changed. A current write could be valid
under the global budget but leave the old minimum above its preserved maximum,
remove one member of a required pair, or make minimum plus offset exceed the
maximum. Direct field writes and unset operations bypassed the grouped command
that had previously checked the pair.

The accepted design validated both generations before the existing atomic
compare-and-swap publication. A rejected shared write published nothing and
left both generations on their previous valid record. It did not clamp the old
constraint or silently remove one member of a pair. Older writers retained
their own behavior. Current readers used tolerant last-good handling for an
invalid current candidate, and a later current writer started from the actual
older-writer document.

A deprecated record-scoped command also retained its old validation, scope, and
single-document grouped write. Translating that command into a global write
would have changed other records and broken its failure contract.

Verification: **verified-ci**. The merged implementation exercised both real
predecessor generations, old and new writers, intermediate publication states,
zero and sub-unit current values, dependent-floor refusals, and no-side-effect
failures. The required hosted checks passed.

### Decision value

Shape compatibility does not preserve runtime behavior when the old reader
enforces values. Preserve the accepted old values, not a conversion of the new
policy. Treat every shared dependent-field write as a two-generation contract
check before one atomic publication. Keep a legacy compatibility writer's
scope and validation until that interface retires.

## Source links

- Public requirements and design reviews: https://github.com/LLM360/comet/issues/7220
- Public merged implementation and verification: https://github.com/LLM360/comet/pull/7239

The evidence above is generalized. It omits environment, user, cluster, and
credential identifiers. The links identify the public source review and merged
change; no secret or private payload is copied here.

## New values in an existing field (2026-12-30)

- A control loop changed from one-replica steps to steps of several replicas. The event record kept its field names and types.
- The collector that stores the events checked that an "up" event moves by exactly one, skipped any other item with `continue`, and answered success for the batch. The sender then removed the queued events.
- A code review of the reader found this before release. The writer now records one event for each replica. A unit test covers the writer output and the unique identities.
- The writer's duplicate filter builds an identity from an evidence identifier when a step has one. No current path sets that identifier on a new step, so the split events get distinct identities.

Verification limit: the older reader was not run against the new writer output. The result comes from reading its checks.
