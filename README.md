# GBrain Debian packages

Private binary Debian packaging for
[garrytan/gbrain](https://github.com/garrytan/gbrain).

This repository pins:

- GBrain `0.60.453.0`
- upstream commit `baf304c816b9a00d65ee5983e0801a4f5a123294`
- package revision `1`
- Bun `1.4.4`

It builds packages for Debian 12 Bookworm, Debian 13 Trixie, Debian Sid, and
Ubuntu 24.04 Noble on `amd64` and `arm64`.

## Install a release

Download and verify all release assets before installing the package for the
local suite and architecture:

```sh
mkdir gbrain-deb-0.60.453.0
gh release download v0.60.453.0 \
  --repo cosgroveb/gbrain-deb \
  --dir gbrain-deb-0.60.453.0
(cd gbrain-deb-0.60.453.0 && sha256sum -c SHA256SUMS)
sudo apt install ./gbrain-deb-0.60.453.0/gbrain_0.60.453.0-1.noble_arm64.deb
```

Replace `noble_arm64` with one of the published suite and architecture pairs.
Package metadata uses Debian version `0.60.453.0-1~<suite>` even though release
filenames use `0.60.453.0-1.<suite>`.

## Build locally

Local builds require `git`, `dpkg-deb`, `gzip`, Node.js, and `mise`. Install
Bun `1.4.4` with mise, then run:

```sh
mise install bun@1.4.4
mise exec bun@1.4.4 -- env SUITE=noble scripts/build-package
```

The Noble arm64 package is written to:

```text
dist/gbrain_0.60.453.0-1.noble_arm64.deb
```

Verify it with:

```sh
scripts/verify-package \
  dist/gbrain_0.60.453.0-1.noble_arm64.deb \
  0.60.453.0 1 noble arm64 1.4.4
dpkg-deb -I dist/gbrain_0.60.453.0-1.noble_arm64.deb
dpkg-deb -c dist/gbrain_0.60.453.0-1.noble_arm64.deb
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

The package contains unmodified upstream GBrain code. It does not include an
authentication patch, thin-client credentials, configuration, or local database
setup. Managed client configuration belongs outside this repository.

This is a private binary-only package, not a Debian archive source package.
Vendored JavaScript dependencies and the compiled Bun runtime are intentional.
Lintian's embedded-library overrides cover libjpeg in Bun and libxml2 in
PGLite's WebAssembly module. Bun `1.4.4` also produces the existing PIE,
RELRO and BINDNOW hardening findings.
The executable stays unstripped because GNU strip removes Bun's
embedded application marker and makes the file run as the Bun CLI.

## GitHub Actions

[`.github/workflows/build-debs.yml`](.github/workflows/build-debs.yml) builds
Bookworm, Trixie, Sid, and Noble packages on native `amd64` and `arm64` runners.
A manual run builds and uploads workflow artifacts but cannot publish a GitHub
Release:

```sh
gh workflow run build-debs.yml \
  --repo cosgroveb/gbrain-deb \
  -f upstream_ref=baf304c816b9a00d65ee5983e0801a4f5a123294 \
  -f package_revision=1
run_id="$(gh run list \
  --repo cosgroveb/gbrain-deb \
  --workflow build-debs.yml \
  --limit 1 \
  --json databaseId \
  --jq '.[0].databaseId')"
gh run watch "$run_id" --repo cosgroveb/gbrain-deb --exit-status
```

After the complete manual matrix passes, tag the same package commit:

```sh
git tag -a v0.60.453.0 -m "Release GBrain 0.60.453.0 packages"
git push upstream v0.60.453.0
```

The tag run repeats all eight builds. It publishes the packages and
`SHA256SUMS` only after every matrix job passes.

## License

Upstream and packaging files use the [MIT license](packaging/copyright).
