# jj-starship Debian packages

Build and install [jj-starship](https://github.com/dmmulroy/jj-starship) on
Debian Bookworm, Trixie, and Sid or Ubuntu 24.04 Noble. The build compiles the
upstream source with the pinned Rust toolchain in `package.env` and produces a
binary `.deb` for `amd64` or `arm64`.

## Build and install

Run the build from the repository root on the target suite with Git, Cargo, `dpkg-dev`, `build-essential`,
`pkg-config`, and `zlib1g-dev`. Install the Rust toolchain in `package.env`
when you build without rustup.

```sh
make jj-starship build
```

The build writes the package to `jj-starship/dist/`. Install the file for your
suite and architecture, then run `jj-starship --version` to check the install.
For example, use this file on Noble arm64.

```sh
sudo apt install ./jj-starship/dist/jj-starship_0.7.1-1~noble_arm64.deb
jj-starship --version
```

A published release uses a period before the suite in its asset names. Download
the release assets into an empty directory and check their hashes before
installing a package.

```sh
gh release download jj-starship/v0.7.1 --repo cosgroveb/personal-packaging
sha256sum -c SHA256SUMS &&
  sudo apt install ./jj-starship_0.7.1-1.noble_arm64.deb
```

## Update the upstream version

1. Review the upstream release tag and its `Cargo.toml` and `Cargo.lock`. Set
   `UPSTREAM_REF` in `package.env` to the new tag. Reset `PACKAGE_REVISION` to
   `1` when the upstream version changes. Increase the revision when you change
   only the Debian packaging. Set `RUST_TOOLCHAIN` if upstream requires a newer
   compiler. Review `packaging/` for changes to runtime dependencies, the
   manual page, or the license.
2. Build on a target suite. Push the reviewed packaging changes, then run
   `gh workflow run jj-starship.yml --ref main` from this repository. Leave
   both inputs blank to test the checked-in pins. Wait for the eight
   suite and architecture jobs to pass. You can supply a candidate
   `upstream_ref` or `package_revision` to test before updating the pins.
3. Copy the commit SHA from the successful workflow run. For upstream v0.7.1
   and revision 1, use
   `git tag -a jj-starship/v0.7.1-1 <verified-commit> -m "Release jj-starship 0.7.1-1"`
   and `git push origin refs/tags/jj-starship/v0.7.1-1`. The tag run repeats
   the builds and tests before publishing the eight packages and
   `SHA256SUMS`. Check the release by its full tag.

The package installs `/usr/bin/jj-starship`, the manual page, and upstream
documentation. The Debian metadata declares `libc6`, `libgcc-s1`, and
`zlib1g` as runtime dependencies.
