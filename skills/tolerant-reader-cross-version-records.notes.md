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

## Decision value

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

## Decision value

Path-level versioning has two sides. The writer must keep the predecessor shape
at the old path for deployed strict readers. Every current reader must resolve
the old path, its alias, and a bare relative name to the versioned sibling
before it reads identity. A writer-side projection alone leaves current readers
on the predecessor record. A reader-side resolver alone cannot help deployed
strict readers that cannot be rebuilt.
