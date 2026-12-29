# Plan-Mandated Probe Evidence in the Acceptance Record — Notes

Supporting evidence for `plan-mandated-probe-evidence-in-acceptance-record`.
All identifiers are generalized. Repository names, request numbers, review
numbers, commit identifiers, hostnames, and local paths stay out of the
durable record.

## Source session evidence

An independent code review of one delivered change found a single required
finding: a retained terminal acceptance record declared `coverage_complete:
true` but contained no evidence for the verification probe that the approved
plan's decision table made binding for the selected fallback row.

### Plan requirement (generalized)

- The approved plan (revision 2) had a five-row decision table. Each row maps
  one probe outcome to one action and one request-closing rule.
- The fallback row covered the outcome where the probe could not run because of
  missing allocation or missing access. Its deliverable: record the exact probe
  command and the error in the pull request, make no recipe change, and
  reference the open issue instead of closing it.
- The plan's verification section gave the probe command and named the
  read-only inputs that the probe uses.

### What the delivery contained

- Four changed files, additions only: a Python source module, a job-script
  template, and two test files.
- The recipe file named by the fallback row was unchanged, as the row
  requires.
- The commit was signed, carried the DCO sign-off, and referenced the open
  issue instead of closing it.
- A retained terminal acceptance record declared complete coverage for the
  delivery.
- The record did not contain the exact probe command or the observed error.

### Read-only re-verification

- Installed scheduler version: the container-image option that the probe used
  was absent from the installed version's option list.
- Production weights path: the directory permission bits gave the reviewing
  account no read or execute access, and the access check returned `EACCES`.
- The recipe file was byte-unchanged from the base revision.
- These results showed that the probe facts the plan anticipated were true.
  The finding was the missing record evidence, not a code defect.

### Review outcome

- Verdict: NO-GO, 84/100 (grade B), with one required finding: the retained
  terminal acceptance record lacked the plan-mandated probe evidence.
- The change merged through another route under a prior terminal acceptance
  record before a new terminal record could be published. No duplicate
  terminal record was posted. The actionable gap stayed with the open issue
  that held the remaining plan scope.
- The review also validated the rendered script variants and the code
  behavior. That review method has its own entry:
  [template-render-variant-review.md](../skills/template-render-variant-review.md).

## Limits

- One plan and one review round supplied this evidence. The reusable part is
  the plan-to-record comparison and the read-only re-verification decision, not
  the specific decision table.
- The probe touched a production permission boundary and an installed
  scheduler version. No scheduler allocation ran the full container probe.
- The review bound one review head of one change. Earlier and later revisions
  were not reviewed.
