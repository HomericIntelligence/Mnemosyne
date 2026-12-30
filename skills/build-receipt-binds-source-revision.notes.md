# Notes: build-receipt-binds-source-revision

Supporting evidence for the main entry. One session, one build pipeline.

## The failure

- The source revision was declared in a committed pin file in the build repository.
- Before the build, the operator changed the pin in a working tree and did not commit it.
- The build job received a clean clone of the branch head. The clone read the committed pin file, which still held the previous source revision.
- The build completed. The artifact probe printed PASS: the main module imported, the launch entrypoint imported, and the decoder imports resolved. The build log printed an artifact sha256 digest.
- An independent `sha256sum` on the artifact matched the build-log digest.
- The build log printed the source revision that it cloned. The value was the previous revision. `git status --short` in the working tree showed the edited pin file as modified.
- After a commit and push of the pin file, a new clone and build ran. The build log printed the new source revision, the probe passed again, and the artifact digest changed.

## What each receipt item proves

| Item | Evidence | What it proves |
| --- | --- | --- |
| Job outcome | scheduler record: COMPLETED, exit 0:0 | the build job completed |
| Probe | log block: module import, entrypoint import, decoder imports, PASS | the artifact starts and its modules load |
| Artifact digest | build-log sha256 equals `sha256sum <artifact>` | the artifact is the file that the log describes |
| Source revision | build-log line that names the cloned revision | the source revision that the build cloned |

Only the source revision item binds the artifact to a source revision. The other three items are true for any source revision that builds and starts.

## Later head movement

- A later cleanup commit moved the source branch head after the first successful build. The pin then named the previous head.
- The pin was updated to the new branch head, and the build was repeated. The receipt then named the same revision that `git ls-remote origin refs/heads/<branch>` reported.
- The build script also printed a warning when the base-image digest in the registry differed from the reviewed digest. That warning is separate from the source revision binding and did not change the probe result.

## Boundary

This entry covers how a build receipt binds its source revision. For a receipt that must contain an explicit positive success record, see acceptance-check-receipt-requires-explicit-success. For the pre-build commit check in an experimental foundation image build, see experimental-foundation-image-build.
