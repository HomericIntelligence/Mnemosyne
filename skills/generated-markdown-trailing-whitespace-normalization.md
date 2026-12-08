---
name: generated-markdown-trailing-whitespace-normalization
description: "Normalize trailing whitespace in generated Markdown before publication. Use when strict whitespace checks, lint, or diff validation reject generated artifacts containing invisible line-end spaces."
category: ci-cd
date: 2026-12-08
version: "1.0.0"
user-invocable: false
tags:
  - ci-cd
  - markdown
  - generated-artifacts
---
# Generated Markdown Trailing Whitespace Normalization

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-08 |
| **Objective** | Prevent generated Markdown from failing strict whitespace checks |
| **Outcome** | Normalize at the source writer, regenerate affected artifacts, then validate the full changed set |

## When to Use

- Generated Markdown in pull requests fails `git diff --check`, markdownlint, or CI whitespace checks.
- A report generator renders text copied from user, model, or source-derived evidence and can preserve invisible line-end whitespace.
- A generator change affects committed generated artifacts that are checked in beside the code.

Do not use this fix to suppress real lint findings. Do not change unrelated line content, indentation, or meaning.

## Verified Workflow

### Quick Reference

```bash
# Safe per-line normalization at the writer boundary
python3 - <<'EOF'
text = open(path).read()
normalized = "\n".join(line.rstrip() for line in text.splitlines()) + "\n"
open(path, "w").write(normalized)
EOF
git diff --check
```

### Suggested Approach

1. Find every emitter that writes public Markdown, not only the file that failed.
2. Normalize once at the final writer boundary. Strip trailing spaces and tabs from each line while preserving content and newlines. Do not collapse intentional leading spaces or content in examples.
3. Regenerate all committed artifacts affected by the emitter change. One successful file does not clear the rest of the generated set.
4. Run the strict whitespace validation and the normal markdown validation for the changed set and the repository paths the CI job checks.
5. Review any failures separately. A pre-existing repo-wide finding is not hidden by regenerating one generator path. Confirm the failing check, the head commit covered by CI, and the emitted text before approving a fix.
6. Commit the emitter change and the regenerated artifacts together when both belong to the same fix.

Use a deterministic renderer where possible. A regenerated artifact should be byte-identical on repeated runs for the same input.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Patch only reported files | Corrected the few files that failed while leaving the generator unchanged | Later generated artifacts again contained invisible whitespace and could fail later checks | Normalize at the emitter and regenerate the whole affected set |
| Suppress the whitespace check | Weakened strict checking or ignored files | Hidden the real regression from all otherwise valid artifacts | Keep the check enabled; fix the generated content and report pre-existing findings honestly |
| Regenerate only one failing artifact | Patched the failing report without correcting the emitter | The next generated Markdown could reintroduce the same line ending problem | Correct generation before publication |

## Results & Parameters

### Configuration

```yaml
normalization:
  rule: per_line_trailing_space_or_tab_strip
  scope: every newly generated Markdown artifact
validation:
  local: git diff --check
  repository: markdown or whitespace checks for the changed paths and checked-in generated artifacts
publishing:
  include: emitter change + regenerated artifacts
  check_status: verify CI evidence against the exact proposed head
```

### Expected Output

- Generated Markdown contains no trailing whitespace.
- `git diff --check` and the selected markdown rules pass for the changed set.
- Generated artifacts are idempotent and match the emitted content.
- Pre-existing findings are reported separately, not disguised as fixed.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A generated-report repository | Bulk reports published through pull requests | Writer-boundary normalization, regeneration, and repository-wide validation removed the whitespace-check failures |

## References

- Use strict checks as authority for the changed artifacts; do not lower rules merely to make a merge ready.
- Keep generated Markdown and its source inputs distinct; validate both, and regenerate the artifact after a source-rule change.
