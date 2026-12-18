# Supporting notes for benchmark-history-validation-ledger

These notes record generalized evidence and details that do not belong in the main retrieval entry.

## Source evidence

- A closed optimization campaign contained hundreds of structured records across multiple campaign stores, including accepted, promoted, checkpoint, diagnostic, and rejected states.
- A keyword scan over decision prose over-counted accepted cases because rejected decisions often contained words such as "retain" or "keep".
- Grouping by structured status and source identity reduced accepted records to canonical cases while preserving aliases.
- Historical revision identifiers in accepted records were often still readable as Git commit objects even when no saved working copy existed. Other accepted cases had preserved source-root artifacts or patch archives.
- Some accepted cases had no recoverable exact source. Recording those explicitly was necessary to avoid presenting the validated subset as complete.

## Ledger shape used

Each canonical entry included:

- case identifier and canonical name;
- campaign lineage;
- source record paths or aliases;
- decision and mechanism description;
- candidate revision or source root when available;
- source state;
- validation state;
- path to final validation and result artifacts when reproduced.

The report used separate totals for strict-chain reproduced cases, source-available pending cases, and source-unavailable cases.

## Validation boundary

The campaign used more than one acceptance contract over time. A clean rebuilt state under an old contract was not described as passing a newer strict final-token or numerical gate. Each lineage must retain the acceptance gate that originally qualified it, and any cross-contract result must be reported separately.

## Privacy boundary

Project identifiers, internal paths, job identifiers, host names, and proprietary measurements are omitted. The reusable rule is the accounting, source-resolution, and validation-state separation.
