# Notes: containerized-tup-build-fuse-mount

Privacy-safe supporting evidence for the main entry. Project, image, host,
account, and path identifiers are generalized away. No credential, digest, or
internal address is retained here.

## Source evidence for the FUSE requirement

- The tup server implementation defines its mount point as `.tup/mnt` and
  runs every job command inside that mount (upstream `fuse_server.c`, public
  source). The server process must therefore be able to mount a FUSE
  filesystem inside the container.
- The runtime requirements that follow: the FUSE device in the container
  (`--device /dev/fuse`) and the right to mount inside the container
  (`--cap-add SYS_ADMIN` under the default capability set). The verified run
  used both flags and completed with exit 0.
- `SYS_ADMIN` grants the mount right inside the container. Record this
  boundary in the run documentation. Environments that cannot grant it should
  use the script-generation fallback.

## Verified receipt (generalized)

- A fresh tree built with a container-only toolchain: tup v0.8 (built from a
  pinned source tarball), g++ 14.2, clang-tidy 19.1.7, Python 3.13, Debian 13
  (trixie). Build exit 0; the tup run took about six seconds; the project's
  include-rule gate and static-analysis gate both reported clean.
- The same build rules (the Tupfile) drove the host run and the container
  run. The compile database regenerates from the Tupfile flags, so the lint
  command line matches the build command line. This single-source property is
  adjacent context; the FUSE, state-isolation, and fallback rules are the
  subject of this entry.
- Verification ran on 2026-12-15.

## tup packaging and bootstrap

- The tup source tarball was pinned with the SHA-256 checksum that the
  upstream release publishes for that tarball.
- tup was built from source inside the image build with the upstream
  `build.sh`. No existing tup binary was required.
- An empty `Tupfile.ini` file bootstraps the `.tup/` directory on the first
  run.

## Distribution package fact

- Debian trixie ships the FUSE runtime as the `fuse3` package. The
  shared object it provides is `libfuse3-4`. Older guidance that names
  `libfuse3` or `libfuse3-3` does not match the current release. Check the
  shared-object name that the package provides before you pin a package name.

## Fallback

- `tup generate build.sh` produces a plain shell script that runs the build
  rules without the tup server process. Upstream documents this as the path
  for environments without FUSE, such as some CI runners.

## Runtime device check

- If the container engine runs inside a virtual machine, verify that the
  guest kernel exposes `/dev/fuse` (for example, `ls /dev/fuse` in the
  runtime environment). In the verified setup the guest kernel exposed the
  device. A missing device is a runtime problem; no image change fixes it.

## Evidence boundary

- The failure modes in the main entry derive from the tup server architecture
  (upstream source) and the container build design work. The receipts record
  successful runs after the rules were applied. No failed container run is
  quoted here.
- Tool and distribution names and version numbers are public. No host,
  account, repository, or environment identifier is included.
