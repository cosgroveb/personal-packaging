# GBrain Debian packages

Build [GBrain](https://github.com/garrytan/gbrain) binary packages for Debian
Bookworm, Trixie, and Sid, and Ubuntu Noble on `amd64` and `arm64`. See
[`packaging/pins.env`](packaging/pins.env) for the upstream version, commit,
Debian revision, and Bun version.

## Install a release

Download and verify a package for your suite and architecture.

```sh
mkdir gbrain-deb-0.60.453.0
gh release download gbrain/v0.60.453.0 \
  --repo cosgroveb/personal-packaging \
  --dir gbrain-deb-0.60.453.0
(cd gbrain-deb-0.60.453.0 && sha256sum -c SHA256SUMS) &&
  sudo apt install ./gbrain-deb-0.60.453.0/gbrain_0.60.453.0-1.noble_arm64.deb
```

Replace `noble_arm64` with one of the published suite and architecture pairs.
Package metadata uses Debian version `0.60.453.0-1~<suite>` even though release
filenames use `0.60.453.0-1.<suite>`.

## Build locally

Run these commands from the repository root on Ubuntu Noble arm64. The build
requires `mise` to install the pinned Bun version, plus `git`, `dpkg-deb`,
`gzip`, Node.js, and `make`. Set `SUITE` for a different target environment
and use the generated filename for that suite and architecture.

```sh
. gbrain/packaging/pins.env
mise install "bun@$PINNED_BUN_VERSION"
mise exec "bun@$PINNED_BUN_VERSION" -- make gbrain build SUITE=noble
```

The Noble arm64 package is written to:

```text
gbrain/dist/gbrain_0.60.453.0-1.noble_arm64.deb
```

The build verifies the package metadata, files, and executable. Inspect the
package with these commands.

```sh
dpkg-deb -I gbrain/dist/gbrain_0.60.453.0-1.noble_arm64.deb
dpkg-deb -c gbrain/dist/gbrain_0.60.453.0-1.noble_arm64.deb
```

The builder fetches the exact upstream commit, verifies `package.json`, installs
the frozen lockfiles with lifecycle scripts disabled, runs the selected upstream
checks, rebuilds the admin UI, and compiles one standalone executable. It verifies
embedded native locks and persistent writes with that executable. Lifecycle
scripts stay disabled because upstream postinstall can run
`gbrain apply-migrations` through an older executable found on `PATH`.

## Package contents

Each package installs:

- `/usr/bin/gbrain`
- `/usr/share/doc/gbrain/README.md`
- `/usr/share/doc/gbrain/changelog.Debian.gz`
- `/usr/share/doc/gbrain/copyright`
- `/usr/share/lintian/overrides/gbrain`
- `/usr/share/man/man1/gbrain.1.gz`

The package contains unmodified upstream GBrain code and its compiled Bun
runtime. Manage client configuration outside the package.

Lintian checks Debian packages. Its embedded-library overrides cover libjpeg in Bun and libxml2 in
PGLite's WebAssembly module. Bun `1.4.4` also produces the existing PIE,
RELRO and BINDNOW hardening findings.
The executable stays unstripped because GNU strip removes Bun's
embedded application marker and makes the file run as the Bun CLI.

## Package an upstream update

1. Resolve the upstream release tag to its full commit SHA. Read
   `package.json` and the upstream build configuration at that commit to verify
   the version and Bun requirement.
2. Update [`packaging/pins.env`](packaging/pins.env). Set the Debian
   revision to `1` for a new upstream version. Increment it when you change
   the packaging for the same upstream version.
3. Review upstream changes to the build commands, native modules, and license
   before updating
   [`scripts/build-package`](scripts/build-package) or
   [`packaging/copyright`](packaging/copyright). Build a local package and
   inspect its metadata.
4. Dispatch [the GBrain workflow](../.github/workflows/gbrain.yml) on the
   commit you want to release. The manual run uploads workflow artifacts.
   Confirm that all eight builds pass.

```sh
gh workflow run gbrain.yml --repo cosgroveb/personal-packaging --ref main
gh run list --repo cosgroveb/personal-packaging --workflow gbrain.yml --event workflow_dispatch
```

Use `gh run watch <run-id> --repo cosgroveb/personal-packaging --exit-status`
with the matching run ID. A trial run can override `upstream_ref` and
`package_revision`. Use the committed pins for the release.

After the manual run passes, tag the tested commit as
`gbrain/v<upstream-version>` for revision `1` or
`gbrain/v<upstream-version>-<revision>` for a packaging revision. Push that
tag to `cosgroveb/personal-packaging`. The tag workflow builds the same
matrix and publishes the eight packages and `SHA256SUMS` to the matching
GitHub release.

Verify the release assets with the install procedure before updating consumers
to the new tag.

## License

Upstream and packaging files use the [MIT license](packaging/copyright).
