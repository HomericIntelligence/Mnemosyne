---
name: mnemosyne-skill-amend-provenance-record
description: "Record superseded-version provenance when amending a Mnemosyne skill entry: the corpus keeps no .history files, so the record goes into the entry's .notes.md Provenance section with the superseded main SHA-256, the amendment base, and the old/new version. Derive the version bump, hash, and base from the blob at the bound delivery revision. Use when: (1) a generic learn contract tells you to create or update a .history snapshot in Mnemosyne, (2) you amend a skills/*.md entry and must record which version it replaced, (3) frontmatter history-source and history-cleanup-date fields need a decision, or (4) the checkout base advanced after discovery and the version to bump from is uncertain."
category: tooling
date: 2026-12-29
version: "1.0.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags: [mnemosyne, learn, amend, provenance, notes, history-source, superseded-version, sha256, version-bump, delivery-revision, skill-corpus]
---

# Mnemosyne Skill Amend Provenance Record

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Record truthful superseded-version provenance for an amended Mnemosyne skill entry under the corpus Git-provenance convention, without creating companion history snapshots. |
| **Outcome** | Operational — the corpus has zero `.history` files after the 2026-09 migration, 606 main files carry a frozen `history-source` frontmatter link, and 20 notes files keep append-only provenance records. The superseded hash and version bump derive from the blob at the bound delivery revision. |
| **Verification** | verified-local — corpus state, validator rules, and conventions inspected at the bound delivery revision; the delivered amendment (v2.1.0 to v2.2.0) merged 2026-10-13 and later amends to the same entry extended its notes provenance records. |

## When to Use

- A generic learn or amend contract tells you to create or update a `.history` file in Mnemosyne, and you need the conventional alternative.
- You amend a `skills/<name>.md` entry and must record which version the change superseded.
- You must decide whether to change, keep, or add the frontmatter `history-source` and `history-cleanup-date` fields.
- The write-mode refresh advanced the checkout base after discovery, and the version to bump from or the superseded hash is uncertain.
- A plan proposes a `.history` snapshot or duplicates prior content that Git already preserves.

## Verified Workflow

### Quick Reference

```bash
# Corpus state: no companion history files
ls skills/*.history 2>/dev/null | wc -l                 # expect 0

# Version of record and pre-edit hash at the bound delivery base
git show <bound-sha>:skills/<name>.md | sed -n '1,25p'
sha256sum skills/<name>.md                              # before the first edit; worktree HEAD == bound-sha

# Gate checks before commit
wc -c skills/<name>.md                                  # <= 30,000 bytes for an amended main file
python3 scripts/validate_plugins.py
```

### 1. Let the delivery repository convention resolve the .history conflict

The generic learning contract may require a `.history` snapshot. This corpus removed companion history
files; `CONTRIBUTING.md` states that Git history preserves prior versions and that snapshot duplication
does not belong in companion files. Confirm the current state before writing: count `.history` files
under `skills/` (expect zero), read the `Skill Structure` section of `CONTRIBUTING.md`, and inspect
recent amend commits with `git log --oneline -5 -- skills/<name>.md`. When the two contracts disagree,
the delivery repository convention governs the write. Do not create a `.history` file, and do not copy
the superseded body into notes or the main entry: the immutable Git blob at the delivery base is the
archive.

### 2. Derive the version and hash from the bound delivery-revision blob

After write-mode revalidation returns the delivery base SHA, read the version of record from that blob
(`git show <bound-sha>:skills/<name>.md`). Compute the superseded main-file SHA-256 from the pre-edit
worktree file, whose HEAD equals the bound SHA (`sha256sum` before any edit), or hash the blob content
directly. Do not reuse version numbers or hashes from discovery-time notes or earlier working-tree reads:
the refresh can advance the base mid-workflow, and the blob at the bound revision is the version of
record.

### 3. Leave pre-migration frontmatter fields frozen

Entries that existed before the history migration carry `history-source` (a link pinned to the
migration commit) and `history-cleanup-date`. An amendment leaves both fields unchanged: do not
retarget the link, do not point it at the new version, and do not remove the fields. Entries created
after the migration omit both fields.

### 4. Append the provenance record to the entry's notes

Keep every earlier record and append the new one under the notes `## Provenance` section:

```text
- Superseded main SHA-256 (v<OLD>): `<sha256 of the pre-amend main file>`
- Amendment base: `<bound delivery base SHA>`
- Old/new version: `<OLD>` → `<NEW>`
```

A short or full base SHA is acceptable (some records link the base blob). Privacy-safe supporting
detail belongs in the same notes file: an optional case-index row and, when worth rechecking, a
paragraph in `## Detailed Verification`.

### 5. Validate and report

Keep the main file within 30,000 bytes, keep the five required `##` sections, run
`python3 scripts/validate_plugins.py`, and record which checks ran. Notes files stay outside normal
retrieval and are excluded by the validator.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Followed the generic archive rule literally | Planned a `.history` snapshot per the generic learn contract before inspecting the repository | The corpus deleted companion history files in the 2026-09 migration; CONTRIBUTING forbids duplicated snapshots and points at Git | Check the delivery repository convention first; keep the record in notes and treat the immutable Git blob as the archive |
| Reused the version from discovery-time notes | Planned the bump from a version recorded during discovery | The write-mode base advanced mid-workflow and the bound blob carried a different version | Read the version and compute the superseded hash from the blob at the bound delivery revision immediately before editing |
| Retargeted history-source to the new version | Updated the frontmatter link to point at the amendment base | The field is a frozen migration record; later amends left it pinned while the entry reached many newer versions | Leave pre-migration fields unchanged; append to the notes provenance records instead |

## Results & Parameters

### Provenance record schema (notes)

```text
## Provenance
- Superseded main SHA-256 (v<OLD>): `<64-hex>`
- Amendment base: `<full or short base SHA>`
- Old/new version: `<OLD>` → `<NEW>`
```

### Expected Output

- Zero `.history` files created; the superseded body stays retrievable at the immutable blob of the delivery base in Git history.
- The notes `## Provenance` section has one new record; all earlier records remain.
- The main file frontmatter carries only the new `version`; no version history text lives in the main file.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Mnemosyne | Amend of `git-branch-state-triage-and-recovery` (2.1.0 → 2.2.0), merged 2026-10-13; notes provenance extended by later amends to 2.5.0 | [notes](mnemosyne-skill-amend-provenance-record.notes.md) |

## References

- [CONTRIBUTING.md - Skill Structure](https://github.com/HomericIntelligence/Mnemosyne/blob/main/CONTRIBUTING.md)
- [learn-parallel-amend-version-collision](learn-parallel-amend-version-collision.md) — parallel-lane version stamp rules that pair with this provenance record.
- [mnemosyne-skill-pr-ci-gate-first-pass-green](mnemosyne-skill-pr-ci-gate-first-pass-green.md) — CI gates that validate the amended files.
