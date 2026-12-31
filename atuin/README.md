# Atuin Debian packages

Build or download Atuin for Debian Bookworm, Trixie and Sid or Ubuntu Noble, on
amd64 or arm64. Each package includes the official Linux musl binary with
upstream AI support.

## Install a release

Select an [Atuin release](https://github.com/cosgroveb/personal-packaging/releases?q=atuin%2Fv)
and download the package for your suite and architecture with its
`SHA256SUMS`. For example, on Ubuntu Noble arm64:

```sh
grep -F '  atuin_18.20.0-1~noble_arm64.deb' SHA256SUMS | sha256sum -c - &&
  sudo apt install ./atuin_18.20.0-1~noble_arm64.deb
atuin --version
```

Debian's `18.20.0+ds-1` sorts above the local `18.20.0-1~sid` version. Use an
APT pin to control version selection if the machine must keep the upstream
build. Upgrade through APT.

Add `eval "$(atuin init zsh)"` to your zsh configuration,
`eval "$(atuin init bash)"` for Bash, or `atuin init fish | source` for fish.
For a new user, enable the daemon in `~/.config/atuin/config.toml` so Atuin can
create the encryption key it needs to record history.

```toml
[daemon]
enabled = true
autostart = true
```

## Build and test

On Linux, install `ca-certificates`, `curl`, `dpkg`, `gzip`, and `make`.
Run these commands from the repository root:

```sh
make atuin build SUITE=noble ARCH=arm64
make atuin test SUITE=noble
```

Find packages in `atuin/dist/`. The build accepts either architecture. The
test runs on the host architecture and checks the extracted executable and
its Bash setup. GitHub Actions installs, checks, and removes the package in
each suite and architecture.

## Update upstream

1. Select a release at [atuinsh/atuin](https://github.com/atuinsh/atuin/releases).
   Verify the SHA-256 digests for both Linux musl archives. Update
   `UPSTREAM_VERSION`, the two `SHA256` values, and the default
   `PACKAGE_REVISION` in [scripts/build-package](scripts/build-package). Start a
   new upstream version at packaging revision `1`. Increment the revision
   for a change to an existing package.
2. Check the archive layout and upstream license. Update the release URL in
   [packaging/copyright](packaging/copyright) and record any license changes
   from upstream.
3. Run `make atuin test` on Linux. Merge the update and wait for the Atuin
   workflow on `main` to pass. To rerun the build matrix, use
   `gh workflow run atuin.yml --ref main`.
4. Tag the tested commit with `atuin/v<upstream-version>-<revision>` and push
   the tag. After the matrix passes, check the package-specific release for
   the eight `.deb` files and `SHA256SUMS`.
