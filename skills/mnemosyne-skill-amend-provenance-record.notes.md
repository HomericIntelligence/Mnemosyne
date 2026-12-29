# Notes: mnemosyne-skill-amend-provenance-record

Supporting evidence for the main entry. Collected during a learn delivery to Mnemosyne on 2026-12-29.

## Corpus measurements (delivery revision c0ad8155)

| Observation | Value | Command |
| --- | --- | --- |
| `.history` files under `skills/` | 0 | `ls skills/*.history 2>/dev/null \| wc -l` |
| Main files carrying `history-source` frontmatter | 606 | `grep -l history-source skills/*.md \| wc -l` |
| Notes files with `Old/new version` records | 20 | `grep -l 'Old/new version' skills/*.notes.md \| wc -l` |

The migration links pin commit `1956c91d...`; entries keep that link through subsequent amendments.
For example `git-branch-state-triage-and-recovery` reached v2.10.0 with the link still pinned to the
migration blob.

## Delivery-revision base move

During the 2026-10-07/08 delivery of the `git-branch-state-triage-and-recovery` v2.2.0 amendment, the
write-mode refresh advanced the knowledge base from `e072f310...` to `b61956fd...`. The pre-edit blob
at the new base carried version 2.1.0 while a discovery-time note had misrecorded 2.2.1. The bump and
the superseded SHA-256 (`3905c17e...`) were derived from the bound blob, and the record was appended to
`git-branch-state-triage-and-recovery.notes.md`. Later amends (v2.2.0 to v2.3.0, v2.4.0, v2.5.0)
appended further records to the same section.

## Write-mode refresh blocked by a diverged shared checkout

During this 2026-12-29 learn run, the shared knowledge checkout's `main` carried an unpushed commit
from a parallel learn lane on top of the upstream tip. The write-mode helper reported
`refresh_state: unavailable` with the limitation "The local knowledge revision is not an ancestor of
the upstream revision." The shared checkout was left untouched; a fresh clone of the canonical
repository was validated with the write-mode helper (after clearing the clone's `remote.origin.tagopt`
key, which the helper's safe-config check rejects), reported `refresh_state: updated`, and the
delivery worktree was bound to that verified revision.

## Provenance

- New entry v1.0.0, 2026-12-29; no prior version.
- Delivery revision: `c0ad8155c4ae0cb84e2d1ec6de05f1f9c50f19d6`.
