# Supporting Evidence: Git Branch Name Validation with Git

## Privacy-safe observed case

During an independent review of a branch-name validation change, the validator
used a narrow character class and explicit constraints for leading slash, empty
components, dot-leading components, `.lock` components, `..`, `@{`, and
backslash. Focused tests covered many invalid names and passed.

An independent probe called both public validators with `branch="HEAD"`. Both
accepted the value. The comparison command was:

```bash
git check-ref-format --branch 'HEAD'
```

It exited 128 and reported that `HEAD` is not a valid branch name. The general
refname constraints did not expose this branch-specific rejection. The repaired
implementation added an explicit `HEAD` rejection and public regression cases
for both the command and result validators. The focused suite then contained 84
passing tests, and a broader oracle probe found no name that the contract
accepted while Git rejected it.

The source repository, project name, file paths, commit identifiers, and issue
identifiers are omitted here as private session details.

## Safe narrowing versus an admission defect

The original contract intentionally accepted a subset of Git-valid names. In a
probe set, Git accepted names such as `a-`, `a@b`, `@`, `a]b`, `a!b`, and a
201-character name, while the contract rejected them. Those conservative
rejections do not admit a name that Git cannot use, so they are not the same
defect as accepting `HEAD`. Treat them as a contract decision. If the
requirement is to accept every Git-valid branch name, the validator must instead
match Git acceptance for those values or delegate the decision to Git.

The defect class is: application accepts a name and Git rejects it.

## Probe matrix used to reproduce the decision

Invalid values should include:

- `HEAD`
- `/foo`, `foo/`, and `a//b`
- `a/./b`, `/./a`, `a/.b/c`, and `.a/b`
- `a/b.lock`, `feature.lock`, and `a/b.lock/c`
- `a..b`, `a@{b`, and `a\b`
- `a.`, `..`, `.`, and `a/b/c.`
- control characters, spaces, and invalid refname punctuation

Valid controls should include:

- `main`
- `feature/x`
- `v1.2.3`
- `a.b/c-d_e`

Run both sides through the expected public entry points. A test of the helper
alone misses callers that accept or transform the value before the helper runs.
Each negative fixture should violate its named rule so removal of that rule
turns the matching public test red.

## Evidence limits

The observed command comparison used the local Git implementation on a Linux
host. Older Git releases can differ in which unusual names they accept, so a
validator that must follow the deployment's Git version should use that
version's `git check-ref-format --branch` as the oracle. The conservative
rejection list above is evidence from one probe set, not a specification of all
names that Git accepts.
