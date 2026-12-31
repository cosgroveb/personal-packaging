# Personal packaging

Run `make` to list packages. Run `make live-serve help` for package commands.

| Package | Upstream updates | GitHub Actions |
| --- | --- | --- |
| Atuin | [Atuin instructions](atuin/README.md) | [atuin](.github/workflows/atuin.yml) |
| GBrain | [GBrain instructions](gbrain/README.md) | [gbrain](.github/workflows/gbrain.yml) |
| jj-starship | [jj-starship instructions](jj-starship/README.md) | [jj-starship](.github/workflows/jj-starship.yml) |
| live-serve | [live-serve instructions](#live-serve) | [live-serve](.github/workflows/live-serve.yml) |
| terminal-browser | [terminal-browser instructions](terminal-browser/README.md) | [terminal-browser](.github/workflows/terminal-browser.yml) |

## Package an upstream update

1. Update the upstream pins and Debian revision using the package instructions.
   Review the upstream release and record any changes to the license, toolchain,
   runtime dependencies, or archive layout.
2. Run the package checks and push the change to main. Dispatch GBrain or
   jj-starship from its workflow page or use `gh workflow run <workflow>.yml
   --ref main`. The other workflows run on a push to main. Check the run
   for your commit and use its artifacts to try a package before release.
3. From the verified commit on main, push the package tag described in its
   instructions. The tag run repeats the build and publishes the packages only
   after verification passes.
4. Open the release for that exact tag. Download the packages and `SHA256SUMS`
   together, run `sha256sum -c SHA256SUMS`, then install the package for your
   Linux release and architecture with `apt install ./<filename>.deb`.

Preserved releases from the standalone repositories use the
[`gbrain/v0.42.65.0`](https://github.com/cosgroveb/personal-packaging/releases/tag/gbrain/v0.42.65.0),
[`gbrain/v0.60.453.0`](https://github.com/cosgroveb/personal-packaging/releases/tag/gbrain/v0.60.453.0),
and [`jj-starship/v0.7.1`](https://github.com/cosgroveb/personal-packaging/releases/tag/jj-starship/v0.7.1)
tags.

## live-serve

Build Debian packages from the pinned upstream Linux binaries inside the target containers:

```sh
make live-serve test
```

This needs Docker and network access. It installs, serves a 3.2 MB HTML file, checks the WebSocket reload event, and removes the package in Debian bookworm, trixie and sid and Ubuntu noble for amd64 and arm64. Results are written to `live-serve/dist`. Containers share the host kernel.

`make live-serve build SUITE=bookworm ARCH=amd64` builds one package on a Linux host with curl, Python 3 and dpkg-deb. Other suites are `trixie`, `sid`, and `noble`. Other architecture is `arm64`. Review upstream release assets, license and hashes before updating pins.

`make live-serve release` checks the clean default branch against origin, runs the matrix, creates an annotated `live-serve/v<version>-<revision>` tag, and pushes it. The tag starts CI, which publishes a GitHub Release after all eight jobs pass. If CI fails, rerun the workflow on the same tag. Consume a specific tag's release URL, not the repository-wide latest release.

Set `PACKAGECLOUD_TOKEN` and `PACKAGECLOUD_REPOSITORY=cosgroveb/<repository>`, install the `package_cloud` CLI, then run `make live-serve publish` to upload the validated packages. The command checks Packagecloud's distribution list before uploading. It stops on the first failure and reports prior successes. Uploads are not atomic. Resolve duplicates and ambiguous failures manually before retrying. The publication path has not been tested against an authenticated Packagecloud account.
