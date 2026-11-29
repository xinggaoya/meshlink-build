# meshlink-build

The build of [MeshLink](https://github.com/xinggaoya/meshlink), not its source.

MeshLink's source is private. This repository is public, and that is the whole
point: a public repository builds on GitHub-hosted runners for free, while a
private repository spends a small monthly pool of build minutes. The desktop
artifacts are the expensive part -- a macOS artifact can only be built on
macOS -- so they are built here, on runners that cost the private repository
nothing.

## What lives here

* `.github/workflows/ci.yml` -- the quality gates (fmt / clippy / test on three
  platforms, plus the frontend type check and unit tests).
* `.github/workflows/build-release.yml` -- builds the release artifacts for
  Windows, macOS, Linux and Android, and publishes them as a Release here.

That is all. There is no source in this repository, and there never will be:
the workflow checks out the private repository with a read-only token, builds
it, and publishes the resulting binaries.

## How a release works

```
private repository                    this repository
──────────────────                    ───────────────
scripts/publish-release.ps1
  ├─ check-version.ps1 (6 places)
  ├─ git tag v0.2.0 && git push
  └─ gh workflow run ───────────────▶ build-release.yml
                                        ├─ checkout the private source
                                        ├─ build desktop (3 platforms)
                                        ├─ build the Android APK
                                        └─ publish the Release
```

The build scripts live in the private repository (`scripts/ci/**`) and are
called after the checkout -- two copies of a script would drift apart.

## The update manifest

Every release carries a `manifest.json` next to the installers:

```json
{
  "version": "0.2.0",
  "notes": "* 修了一堆东西",
  "published_at": "2026-11-29T12:00:00Z",
  "assets": {
    "windows-x86_64": { "file": "…", "url": "…", "sha256": "…", "size": 123 }
  }
}
```

The clients read exactly one URL --
`https://github.com/xinggaoya/meshlink-build/releases/latest/download/manifest.json`
-- so no GitHub API call (it is rate limited) and no authentication (the assets
of a public repository are downloadable anonymously). Every file carries a
sha256 that the client verifies after downloading.

The asset keys are platform-architecture pairs, and they match
`updater::asset_key_for` in the private repository:
`windows-x86_64` / `macos-aarch64` / `linux-x86_64` / `android-universal`.

## Triggering it

Both workflows take a `workflow_dispatch` input, and both can be triggered
with a `repository_dispatch` from the private repository.

```sh
# Quality gates for a ref in the private repository.
gh workflow run ci.yml --repo xinggaoya/meshlink-build -f ref=main

# A release.
gh workflow run build-release.yml --repo xinggaoya/meshlink-build \
  -f ref=v0.2.0 -f version=0.2.0
```

The private repository's own scripts (`scripts/ci.ps1`,
`scripts/publish-release.ps1`) do exactly this.

## Security notes

* The source is read with a **read-only** token (`MESHLINK_SOURCE_TOKEN`). It
  cannot write to the private repository.
  **The token in use right now is a full-access personal token -- replace it
  with a fine-grained PAT that has only `Contents: Read` on
  `xinggaoya/meshlink`** before the first public release.
* The workflow logs are public. A build failure prints the offending source
  line, which is a few lines of private source in a public log. Releases are
  expected to build clean; this is the accepted cost of free runners.
* Do not accept contributions here. A pull request from a branch in this
  repository would run with the read-only token, and the token can read the
  private source.
