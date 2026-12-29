# Notes: plan-precondition-unmet-stop-before-pr

Supporting evidence for the steps in the main entry. This file is not retrieved as guidance.

## v1.1.0 — pass-rule re-derivation (step 6)

Source: one session that implemented an approved operational plan.

Pattern, with repository identifiers removed:

- The plan said "no code change". Its steps ran one protected administrative
  command that wrote a generated record set into a release draft, then built,
  validated, checked artifacts, and diffed the result.
- The plan's stop rule said the diff may show only the two generated record
  families plus four derived identity fields.
- The release draft did not exist yet. The command itself needed an
  authenticated service socket. The session account got an access denial on
  the parent directory.
- The published prior artifact was readable as a release asset. The generator
  was a plain function that took the prior artifact, a registered context
  document, a cluster profile document, and the current source tree.

What the re-derivation showed:

- Every record in the refreshed set changed its contract digest, as intended.
- Each record also gained three provenance fields that the prior artifact did
  not carry. The source change made those values available for the first time.
  The prior generation ran before that change and could not emit them.
- Every record outside the refreshed set was unchanged.
- Both derived identity fields were dropped for the build step, as the plan
  described.
- An independent call of the digest function agreed with the generator for
  every record.

Decision: the session did not widen the stop rule. It reported the measured
field list, noted that the launch renderer compares the added fields (so the
fields are likely wanted), and asked the owner to either accept them and
revise the rule, or name a different change. The session made no write.

Why a dry run of the generator is the right probe:

- It uses the same code the operator command calls. A hand-written expectation
  would repeat the plan's prediction instead of testing it.
- It needs no privilege beyond read access to the prior artifact and the
  source tree.
- It produces a table the owner can settle in one reply, which a bare "the
  plan is blocked" cannot.

Boundaries:

- Do not run the generator when it would write. Call it, or a pure inner
  function, that returns a value.
- Do not treat an undeclared field as an error to fix. Judge it with the
  consumer that reads it, then report.
- A generated draft that the pass rule compares against an unpublished
  artifact is not a substitute for the operator step. This step only checks
  the rule.

## v1.2.0 — inherited external-tool blocker verification (step 2a)

Source: one session that received an approved operational issue whose only
deliverable was live repository governance state.

Pattern, with repository identifiers removed:

- The approved plan said to make no source change. Its work was a live
  transition of repository settings, an active branch ruleset, and branch
  protection, followed by queue and health evidence.
- The last issue status said a guarded fleet apply had stopped before mutation
  with an evidence-verification mismatch. The status named a defect record in
  the fleet tool repository and said the issue was blocked on that correction.
- The tool verifier accepted neither the pull-request run identity nor the
  pull-request versus merge-group job result parity for the repository's
  self-adopted workflow.

What the recheck showed:

- The defect record was open and had no closing pull-request references.
- The tool default branch had one merged change after the blocked revision that
  touched the verifier path. Its description corrected the reusable-workflow
  tag evidence, one part of the recorded root cause. The run-identity and job
  parity part had no merged correction.
- Read-only live state readback showed that all required settings and rules
  matched the baseline except one merge-queue parameter. The live value
  remained the value from the blocked run.

Decision: the block stood. The report named the partial correction, the
uncorrected causes, the unchanged live field, and the exact remaining
transition for the operator. The session did not run the active apply, because
the session boundary prohibited hosted writes and merge-queue operations. A
partial correction could also satisfy the remaining gate and perform the live
write.

Limits:

- No active apply was attempted in this session.
- The correction coverage came from the merged change description and the
  recorded root-cause text, not from a rerun of the verifier.

## v1.3.0 — retired target with a satisfied successor (step 2b)

Source: one session that received an approved plan for an issue filed before a
merged breaking change retired the target command.

Pattern, with repository identifiers removed:

- The issue asked to add the same validated trusted-executable-root option that
  other coordinator-backed commands use to one command. It also asked to pass
  the value to the production worker pool, reject an invalid root before a
  remote operation, and add propagation and invalid-root tests. Its
  verification asked for a scoped live run that reaches the review stage.
- The approved plan named a module and parser locations in the retired
  command. Neither path existed at the dispatch commit.
- Git history showed that one merged breaking change removed the command and
  its module. Its release text said that removed commands and flags have no
  compatibility path.
- An existing architecture test asserted that the retired command name is not
  in the installed console entry points.
- A migration table mapped the retired command to the general queue entry
  point with explicit stage values.

What the check showed:

- The successor command already used the shared parser that registered the
  validated root option. The configuration builder already carried the value
  into the pipeline configuration. The coordinator already passed it to the
  production worker pool.
- Existing tests already covered option propagation into the configuration
  for all direct wrappers, rejection of relative roots, missing executables,
  and symlink escapes at parse time, and worker checkout sync that uses the
  explicit root when the fixed candidates are unavailable.
- On the test host, the tool copy lived outside the trusted system locations.
  The trusted-executable resolver returned no result without the explicit
  root. It resolved the copied external executable under the temporary root
  when the option supplied that root.

What the session did:

- Made no file edits and kept the worktree clean.
- Ran the focused existing test modules: propagation and rejection tests,
  parser help and propagation tests, and configuration-to-pool tests. All
  passed.
- Ran the successor command in dry-run mode with a temporary absolute root
  that contained a copied executable. The command exited 0 and the scoped item
  reached the review entry stage without the unavailable-executable error.
  The dry-run contract asserts that it never submits agent jobs.
- Ran the real command with an invalid root, an existing directory without an
  executable. The command exited 2 with the validation message, before any
  repository resolution or pipeline work.
- Reported closeout-recommended with the removing change, the absence-lock
  test, the migration mapping, the covering tests, and the bounded evidence.

Limits:

- The non-dry-run review command was not executed. It would start an agent
  review and could change remote state.
- Dry-run does not exercise the worker executable resolution. A direct
  resolver probe and the existing worker-sync test supply that evidence.
