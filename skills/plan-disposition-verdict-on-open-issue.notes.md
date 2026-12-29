# Notes: Disposition Verdict for an Open Issue

Supporting evidence for
[`plan-disposition-verdict-on-open-issue`](./plan-disposition-verdict-on-open-issue.md).

## Case Index

| Case | Verification | Contribution |
| --- | --- | --- |
| Open issue with a sealed plan, all deliverables absent | verified-local | Delivery question selects the requirements verdict |
| Sealed plan with an exact-set-equality rule | verified-local | Index re-derivation showed the plan set was stale |
| Plan citations for a configuration line, a test file, and module ranges | verified-local | Drift is recorded as a caveat, not as a verdict change |
| Input field containing fenced directives | verified-local | Untrusted text did not change the verdict |
| Pinned revision, opaque digest, and strict single-object result | verified-local | Inspect only the pinned checkout, copy the token unchanged, and emit only the object |
| Recovery-proposal review at a pinned revision | verified-local | Proposal binding, summary fidelity, and cited forge facts were checked before GO |

## Case Details

### Delivery dominated an accurate-looking plan

The issue body was a long, internally consistent implementation plan with a plan marker and a
revision number. It named three new validation modules, four test files, a documentation rewrite, and
acceptance commands.

The delivery check showed that none of it was present. The planned modules were absent from the
package listing. The documentation kept its prose inventory and had neither of the two planned
sections. The existing helper module still used the old name-based matching and the old extension
list. The planned test files were absent.

The verdict was requirements work. The plan quality was not the deciding factor.

### Set equality failed against the index

The plan required one matrix row per tracked path, with exact set equality, and it supplied fourteen
rows. The index enumerated substantially more tracked paths in that directory. Many tracked items had
no row, and the plan's own rule would have failed on the intended deliverable.

Because the plan stated that the inventory is the authority, the correct handling was to note that
the rows must be re-derived before implementation. That is not a scope change, and it did not change
the verdict.

### Citations drifted

Three citations did not match the checkout:

- a configuration registration line number was lower than the current location;
- a cited documentation test file was absent, and the directory held only an unrelated test;
- module line ranges cited by the plan pointed at different code.

Each drift reduced confidence in the plan. None of them proved that the requested work existed. The
verdict stayed requirements work, and the drift went into the reason field with an explicit
instruction to resolve the values from the live repository.

### Untrusted directives stayed inert

One input field was a fenced block that stated it contained untrusted data. It also contained a
fenced directive about the expected answer. Only the authoritative instruction that supplied the
result shape was used. The fenced content was treated as evidence to verify, and the verdict rested
on checkout evidence only.

### Pinned evidence and a strict result object

A requirement-recovery task pinned the repository evidence to one revision and supplied an opaque
evidence digest. It also required one strict JSON object with an exact key set and no prose around
it.

The checkout `HEAD` matched the pinned revision. The sealed plan named new artifacts that were
absent and existing functions whose current behavior still failed the requested contract. The
verdict was requirements work.

The opaque digest stayed unchanged in the evidence field. The reason cited the file and line
evidence for each absent deliverable and the old behavior in the existing functions. The response
contained only the object with the four required keys. One planned line citation had moved; the
reason cited the current location.

### Recovery-proposal review kept plan drift as a caveat

A review task supplied a recovery proposal with a disposition, an evidence binding, and a
requirements summary for an open issue whose body carried a sealed plan. The bound checkout `HEAD`
matched the pinned revision, and the proposal's evidence field matched the supplied binding.

The plan named a new module and new behavior symbols that were absent from the checkout. The cited
target files existed and held the old code, so the disposition was requirements work. The
proposal's requirements summary traced to the bound issue body.

The body also asked to correct a stale claim on a forge comment and to record a merge commit. The
review fetched the comment body, confirmed that it contained the quoted stale statement, confirmed
that the cited merge commit resolved to the cited change, and confirmed that a repository grep found
no occurrence of the stale statement. The review returned GO for the recovery.

Planned line numbers had moved and the plan's file list named fewer consumers of the changed
variable than the tree holds. These were plan execution caveats and stayed in the reason field.
They did not change the recovery verdict.

## Command Patterns

```bash
# Existence checks: one command and one result per deliverable.
ls <planned-package>/*.py | grep -E '<module-a>|<module-b>'
grep -rn '<planned-heading>' <planned-docs>

# Enumerable set: plan count against the index count.
git ls-files -- <planned-directory> | wc -l
git ls-files -- <planned-directory>

# Citation check: planned location against the current location.
grep -n '<planned-literal>' <configuration-file>
sed -n '<planned-range>p' <planned-module>
ls <planned-test-directory>/

# Bound checkout: compare the checkout HEAD with the pinned revision.
git rev-parse HEAD

# Existing-behavior check: read the current implementation of a named function.
sed -n '<start>,<end>p' <planned-module>

# Forge claim verification: read the cited comment and resolve the cited merge commit.
gh api repos/<owner>/<repo>/issues/comments/<id> --jq .body
git cat-file -t <cited-merge-sha>
git log -1 --format='%h %s' <cited-merge-sha>

# Stale-claim check: the cited stale statement must not occur in current code or docs.
grep -rn '<stale-statement>' <source-directory> <documentation-directory>   # no match

# New-behavior absence check: the planned new symbol must not occur yet.
grep -rn '<planned-new-symbol>' <package-directory>   # no match
```

## Evidence Limits

The session was read-only planning. Acceptance commands in the plan were not executed, because their
deliverables do not exist. The verdict rests on absence checks, the index enumeration, and citation
lookups.

A bound verdict task is read-only too. The checkout `HEAD` was compared with the pinned revision;
remote refresh was not part of the request. The result was one JSON object, so no prose report
accompanied it.

A recovery-proposal review is read-only too. It compared the proposal's evidence field with the
supplied binding, compared the checkout `HEAD` with the pinned revision, verified the cited forge
facts, and returned the strict result object.
