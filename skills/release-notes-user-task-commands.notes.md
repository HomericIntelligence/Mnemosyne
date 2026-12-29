# Release Notes User Task Commands — Notes

Supporting evidence for the main entry. All names, versions, identifiers, paths, and counts are generalized.

## Source case shape

- A release page had a short implementation-oriented body. The owner asked for notes that users can understand, with the user command or admin command for each feature.
- The change set was derived from the release tag range with `git log <previous-tag>..<release-tag>` and merged pull request (PR) metadata. A date-window forge query returned PRs outside the tag range, so the commit range was the binding source.
- User and admin command names and options were checked against the released client's help output before publication. The published task sections used fenced command blocks with placeholders for credentials and endpoints.
- The published structure was: feature sections grouped by user or admin task, a major bug fixes section stated as user-visible outcomes, and a separate complete non-bug-fix PR appendix grouped by type. Promotion PRs were omitted from the appendix.
- The release tag pointed to an integration bridge commit whose tree matched an earlier integration commit, while the deployment branch had one later promotion commit. The notes stayed with the tagged range, and the difference was reported separately instead of moving the published tag.
- The release page was updated from a file and read back to confirm the structure and links.

## What changed after review

- The first draft described internal implementation work in feature and bug-fix bullets and gave no commands. The owner rejected that form as not meaningful to users.
- The rewrite made the user or admin task the feature heading, used the exact released command for each task, and moved internal detail out of the user-facing sections.
- The complete non-bug-fix PR list stayed in the page for maintainers, but moved to the appendix with type-based groups.

## Verification limits

- Commands were verified against the released client's help output and one published release page was read back. No independent user comprehension test or separate documentation preview harness ran.
- The general rule is observed once. The tag-scope branch is a release-topology property; the workflow also applies when the tag and the live branch name the same commit.

## Privacy scrub

- The product and project names, release version, tag, PR numbers, command names, hostnames, paths, and exact counts were removed or replaced with placeholders.
- No credential, allocation key, token, or user identifier is included.
