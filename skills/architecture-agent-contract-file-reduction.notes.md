# architecture-agent-contract-file-reduction — Notes

Privacy-safe supporting detail for the main entry. No repository names, issue
numbers, commit identifiers, or internal paths are stored here.

## Provenance

- Derived from one repository's agent-contract file reduction that deleted more
  than half of its content and kept the contract substance: goals, boundaries,
  authority, policies, contribution sequence, and the topology map.
- The reduction moved reference material to the dedicated docs that own it:
  installation and common commands to the README, development setup to the
  contributor guide, and the topology/design rationale to the architecture
  reference.

## Verification performed during derivation

- Relative links in the reduced contract (README, contributor guide,
  architecture reference, release guide) resolve to files that exist.
- Each moved section has exactly one owner; no rule is duplicated between the
  contract and the dedicated docs.
- The contract still declares that it is the single authority for the
  repository's agent expectations.

## Limits

- One repository ran this reduction. No second repository ran the pattern, so
  the full effect (agent compliance, readability, drift-prevention) is
  unmeasured beyond the link and ownership checks above.
- Failure modes are not evidenced in the source; the source was a successful
  direct reduction. No failure evidence was recorded.
