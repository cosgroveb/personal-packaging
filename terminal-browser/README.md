# terminal-browser

Build Ubuntu 24.04 Noble and Debian 12 Bookworm packages from the upstream Linux
release archives.
The package keeps the Node and Electron bundle under
`/usr/lib/terminal-browser` and links the launcher from `/usr/bin`.

Run `make terminal-browser build` from the repository root on Linux with curl,
Python 3, and dpkg-deb. The build writes the package to `terminal-browser/dist/`.
Set `SUITE=bookworm` for Debian 12. Set `ARCH=amd64` or `ARCH=arm64` to build for
a specific architecture.
Run `make terminal-browser test` with Docker on a matching architecture to
install the package, check the version, and remove the package.

## Update the upstream release

1. Set `VERSION` and `REVISION` in the [Makefile](Makefile). Start at Debian
   revision 1 for a new upstream version.
2. Update the two SHA-256 pins in [scripts/build](scripts/build) from the
   [upstream release](https://github.com/zenbu-labs/terminal-browser/releases).
   Review the archive layout and license.
3. Add an entry to [changelog.Debian](changelog.Debian). Check the bundled
   executables and libraries with `dpkg-shlibdeps` on each suite if upstream changes
   the Node or Electron runtime. Update the dependency list as needed.
4. Run the package workflow for the commit. After both suites and architectures pass on
   main, push an annotated tag such as `terminal-browser/v0.20.0-1`. The tag
   run repeats the tests and publishes the four packages with `SHA256SUMS`.
