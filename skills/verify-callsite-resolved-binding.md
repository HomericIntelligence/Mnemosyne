---
name: verify-callsite-resolved-binding
license: BSD-3-Clause
description: "Resolve a cited call site's module-local symbol binding to its actual implementation before you accept or reject a behavior claim. Use when a review or an ownership manifest cites a source line as the writer, validator, or guard for a declared mode, owner, group, or behavior; when the called name in that module is an import alias, re-export, assignment, or wrapper for a function with different behavior; when a same-named function in the apparent defining module would make the claim look false or true without the alias; or when a review finding says a write site does not enforce the declared policy."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - code-review
  - call-site
  - import-alias
  - symbol-binding
  - name-resolution
  - manifest
  - mode-source
  - provenance
  - source-claim
  - false-finding
  - callee
  - exact-head
---

# Verify the Resolved Binding of a Cited Call Site

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Judge a behavior claim about a cited call site from the function that the call actually invokes, not from the name at the call site or a same-named function in another module. |
| **Outcome** | Successful. An ownership-manifest review started to reject a declared `0600` mode and administrator group because the call-site name matched a weaker writer in the apparent defining module. Resolving the module-local import alias showed that the call bound a strict core writer that forces `0600` and group ownership. The claim held and the review verdict stayed GO. |

A Python import can bind a familiar name to a different function.
`from core import write_strict_json as write_json` makes the call `write_json(...)`
invoke `write_strict_json`, not the `write_json` function in the module that
shares the name. A reviewer who reads only the call-site name, then opens the
module that defines the same name, measures a function that the reviewed module
never calls. The claim can then fail in either direction: a correct policy looks
wrong, or a weak write looks like the strict one.

## When to Use

- You accept or reject a claim that a cited call site enforces a mode, owner, group, guard, validation, or other behavior. Examples are a manifest row with a `source` or `mode_source` line reference and a review finding about a writer or validator.
- The called name at the cited line is imported, re-exported, assigned to a local name, or wrapped in the module that contains the line.
- A same-named function exists in the apparent defining module with different behavior, so the claim flips on the binding.
- A review finding says a write site uses a weaker or stronger implementation than the declared policy.
- You verify a citation on a branch or unmerged head, and the working tree or another branch can differ from the reviewed commit.

Do not use this skill for a claim that has no cited implementation site. Use the
identifier and citation skills in References for those cases.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the exact reviewed line, not the working tree.
git show <reviewed-sha>:<path> | nl -ba | sed -n '<line>p'

# 2. Find the module-local binding of the called name.
git show <reviewed-sha>:<path> | grep -nE 'import|<called-name> *='

# 3. Read the resolved function's body at the same reviewed SHA.
git show <reviewed-sha>:<resolved-module> | grep -n 'def <resolved-name>'
git show <reviewed-sha>:<resolved-module> | nl -ba | sed -n '<start>,<end>p'
```

### Suggested Approach

1. **Bind the citation to the reviewed commit.** Read the cited line with
   `git show <reviewed-sha>:<path>`. Do not read an ambient checkout. Confirm
   that the cited line is the path definition or the call that the claim names.
2. **Resolve the called name in the module that contains the line.** Search that
   module for the binding of the name: `from <module> import <function> as
   <name>`, `import <module> as <name>`, a local assignment, a re-export, or a
   wrapper definition. Record the resolved module and symbol.
3. **Read the resolved implementation.** Open the resolved function at the same
   reviewed commit and check the claimed effect: the create mode, the explicit
   `fchmod`, the `fchown`, the group, the validation, or the exception path. Do
   not stop at the function signature or docstring.
4. **Follow the actual call's arguments into the branch that runs.** A resolved
   function can differ only when the caller omits an optional argument. In one
   observed case, the core writer forced `0o600` and group ownership because the
   call passed no mode and the core variant set them when a group was present,
   while the same-named plain writer left `0o666 & ~umask` when both were
   omitted. Read the branch that the actual arguments reach.
5. **Use the same-named symbol only to explain the trap.** Do not use the
   same-named function in the apparent defining module as evidence for the call.
   It can make a true claim look false and a false claim look true.
6. **State the binding and the effect in the verdict.** Cite the call-site line,
   the binding line, and the resolved implementation line. Report a blocking
   finding when the resolved implementation contradicts the declared policy.
   When it confirms the policy, record why the apparent same-named function is
   not the evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Judged the declared mode from the call-site name | Read the generic writer call at the cited line, then read the plain writer with the same name in the apparent defining module, which used `0o666 & ~umask` and set no group | The reviewed module imported the strict core writer under the same local name; the declared `0600` mode and administrator group were correct | Resolve the module-local binding of the called name before judging a behavior claim |
| Stopped at the signature | Confirmed that the resolved function accepted a `mode=None` parameter and concluded that it inherited the caller's umask | The resolved core variant applied `0o600` and its group when a group was present and the mode was `None`, so the omitted argument reached the strict branch | Read the resolved body and the default-argument branch that the actual call reaches |
| Read line numbers from the checkout | Opened the cited file in the shared checkout while reviewing an unmerged head | The checkout was on another branch; line numbers and imports can differ from the reviewed SHA | Read cited lines with `git show <reviewed-sha>:<path>` and resolve the binding from that same blob |

## Results & Parameters

### Configuration

```bash
# Citation and writer binding
git show <reviewed-sha>:<path> | nl -ba | sed -n '<cited-line>p'
git show <reviewed-sha>:<path> | grep -nE 'import .*<called-name>|<called-name> *='

# Resolved implementation
git show <reviewed-sha>:<resolved-module> | grep -n 'def <resolved-name>'
git show <reviewed-sha>:<resolved-module> | nl -ba | sed -n '<start>,<end>p'
```

### Expected Output

- The cited line contains the path definition or call that the claim names, read at the reviewed SHA.
- One line shows the module-local binding of the called name to a resolved module and symbol.
- The resolved function body shows the claimed mode, group, guard, or validation on the branch that the actual call reaches.
- The verdict cites the call-site line, the binding line, and the resolved implementation line.
- A finding is blocking only when the resolved implementation contradicts the declared policy.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| An anonymized service repository | Follow-up commit that classified a per-pool state journal in a path-ownership manifest with a source-backed mode sample | The call-site name matched a plain writer in a module whose function defaulted to `0o666 & ~umask`; the reviewed module imported the core writer under that name and forced `0600` with the administrators group. See [notes](verify-callsite-resolved-binding.notes.md). |

## References

- [identifier-citations-source-lookup.md](identifier-citations-source-lookup.md): verify that a cited identifier exists and means what the text says at the reviewed revision.
- [audit-doc-consistency-fix-verify-coordinates-on-disk.md](audit-doc-consistency-fix-verify-coordinates-on-disk.md): verify cited coordinates and code anchors against the named object.
- [agents-pr-review-evidence-discipline.md](agents-pr-review-evidence-discipline.md): reproduce a review finding on the reviewed head before you raise it or act on it.
- [verify-issue-premise-against-code-before-planning.md](verify-issue-premise-against-code-before-planning.md): resolve a claimed symbol to the component or caller that actually runs.
- [git-unmerged-branch-file-access.md](git-unmerged-branch-file-access.md): read cited content at an immutable revision without a checkout change.
