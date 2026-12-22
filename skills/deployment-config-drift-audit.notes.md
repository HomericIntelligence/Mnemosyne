# Deployment Config Drift Audit — notes

## Verification record

The audit ran against a production model-serving deployment whose editable
config tree held 52 recipe files beside a source repository and a deployed
release tree. The three versions were compared with read-only Git object
commands and a read-only file walk.

Counts by class (files):

- clean, equal to both source versions: 5;
- deployed equals the release tree, default branch ahead: 2 (sync);
- stale deployed copies with no deployed-originated line in a 30-revision
  history window: about 30 (sync);
- deployed-originated content: 13 files, of which 6 carried real local
  drift and 7 were byte-identical to their last living source version
  (retired identities retained by design);
- mixed files with both directions: 4, including the three largest recipes.

The blob membership test used `git hash-object --stdin` for the deployed
bytes and a `git rev-list --all` walk of the path. The line-origin test
used `git cat-file --batch` over the last 30 revisions that touched the
path and compared line sets. The rename check used `git log --follow` and
`git log --diff-filter=AM -1` to find the last living source version.

## The rename trap case

The audit first classified one recipe file as "deploy-only" because the
current default branch had no file at that path. A rename-aware history
check showed that the file was the pre-rename copy of a canonical recipe;
the source had dropped a type qualifier from the visible model ID (a
precision token moved into the recipe fields). The deployed file was the
serving copy of that identity. The correct action was an identity
migration in the deployment and a retirement record, not a commit of the
old name. This case changed the audit method, so the check is a numbered
rule and a failed attempt in the main entry.

## The stale-copy-with-edits case

A serving recipe showed a large diff against the default branch. The blob
test found no equal version. The line-origin test showed 22
deployed-originated lines against 138 source-ahead lines. The file was
mixed and source-ahead: the deployment had never received a later recipe
change that the source had already merged. A wholesale copy in either
direction was wrong. The fielded list was the deliverable.

## Validation for this entry

- `python3 scripts/validate_plugins.py` (run in the delivery worktree):
  the new files pass the frontmatter schema and the corpus checks.
- `python3 scripts/check_pii.py`: no direct PII patterns found.
- The lesson was generalized before delivery: no source repository, model
  name, cluster name, hostname, internal path, issue ID, or operational
  metric appears in the main file or these notes. The evidence stays
  bounded to counts and method.

## Limits

- The history window was 30 revisions per path. A deployed line older than
  that window can be misclassified as deployed-originated. State the window
  and widen it for a file whose history is long.
- The method classifies files. It does not judge whether a field is correct.
  A mixed file still needs an owner decision on each field.