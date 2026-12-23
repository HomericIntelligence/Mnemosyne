# Checkpoint Duplicate Content Identity — Notes

## Evidence summary

- A read-only duplicate census compared local model and checkpoint directories against a
  canonical shared model store.
- Grouping directories by relative weight-shard names and byte sizes produced many layout
  collisions. Successive training steps and fine-tuned derivatives of the same architecture had
  identical shard counts, filenames, and per-shard byte sizes while their weight values differed.
- Sealed manifest entries supplied per-file SHA-256 values. Local download-cache tree metadata
  supplied content hashes keyed by relative path. Confirmed duplicates required every weight file
  digest to match the canonical manifest.
- Where download metadata was absent, hashing a single-file checkpoint and comparing the digest
  with the canonical manifest confirmed exact weight equality.
- Marker-only directories that recorded archived payloads, and tiny state files such as
  random-number or scheduler state, were not local weight copies. Canonical directories that the
  current account could not read stayed unverified.
- A provenance-only manifest field named a local source directory. Deployment configuration,
  repository search, and open-file inspection found no live consumer of that path.

## Practical checks

- Compare each weight file's modification time with the recorded download metadata time before
  trusting a cached content hash. Re-hash a file that changed after the metadata record.
- Treat partial hash coverage as unverified. A confirmed duplicate needs every weight file to
  match the canonical manifest.
- Read the canonical copy before classifying candidates. An inaccessible canonical directory is
  an evidence limit, not proof of duplication.
- Check parent directory permission separately from target directory permission before expecting
  a top-level directory entry to be removed.
