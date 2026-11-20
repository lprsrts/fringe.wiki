Building for development is on [Building from source](Building-from-source).

## Steps

1. Bump `version` in `Cargo.toml`, then run `cargo build` so `Cargo.lock` follows,
   and `cargo build` in `wasm/` (or `sh wasm/build.sh`) so `wasm/Cargo.lock` does too.
   The tag is `v<Cargo.toml version>`: `scripts/release.sh` stops if that tag
   already exists, locally or on origin, and the CLI workflow refuses a release
   whose tag doesn't match `Cargo.toml`.
2. Set `version` and `date-released` in `CITATION.cff`. Commit. Keep `license`
   out of `CITATION.cff`: Zenodo's reader takes one license string and fails on
   a list ("Citation metadata load failed", which is what happened to 0.4.0), so
   Zenodo uses the license GitHub detects for the repo instead. Zenodo reads the
   file at the release tag, so a fix only helps the next release.
3. `scripts/release.sh`. It builds everything into `dist/` and prints the commands
   for the next steps.
4. Tag and push:
   ```sh
   git tag -a v<version> -m "Fringe <version>" && git push origin v<version>
   ```
5. Publish the release:
   ```sh
   gh release create v<version> dist/Fringe-<version>-macos-arm64.dmg \
       dist/fringe-cli-<version>-aarch64-apple-darwin.tar.gz dist/SHA256SUMS --title "Fringe <version>"
   ```
   Publishing (not a draft) starts the "Attach to release" job in
   `.github/workflows/cli.yml` and Zenodo's DOI for the release.
6. Wait for the workflow to attach the Linux and Windows archives
   (`fringe-cli-<version>-x86_64-unknown-linux-gnu.tar.gz`,
   `fringe-cli-<version>-aarch64-unknown-linux-gnu.tar.gz`,
   `fringe-cli-<version>-x86_64-pc-windows-msvc.zip`) and add their checksums to
   `SHA256SUMS`.
7. `scripts/bump-tap.sh` (or `scripts/bump-tap.sh <version>`; the default is the
   version in `Cargo.toml`).
8. The Mac App Store build, `scripts/appstore.sh`, below.

## scripts/release.sh

`scripts/release.sh` builds with the build machine's paths remapped
(`FRINGE_RELEASE=1`), signs the app and `fringe-cli` with the Developer ID
identity in the keychain (hardened runtime, secure timestamp), packs the DMG,
notarizes and staples it, and writes `SHA256SUMS`; tagging and `gh release` are
left to you. Notarization needs a stored `notarytool` profile, once:
`xcrun notarytool store-credentials fringe-notary --apple-id … --team-id …`.
`FRINGE_NOTARIZE=0` does a dry run without it, `FRINGE_SIGN_IDENTITY` and
`FRINGE_NOTARY_PROFILE` override the defaults, and `FRINGE_ALLOW_DIRTY=1` allows
uncommitted changes.

It also checks that `THIRD-PARTY-LICENSES.txt` matches `Cargo.lock`
(`scripts/third-party-licenses.py --check`) and that neither binary still contains
paths under `$HOME`. The `fringe-cli` binary is notarized (submitted in a zip) but not stapled (a bare
Mach-O can't be); Gatekeeper looks the ticket up online the first time it runs.

## Linux and Windows

`.github/workflows/cli.yml` runs on `release: published`, not on a tag push, so
the release exists by the time it runs. It builds and tests `fringe-cli` for
x86_64 and aarch64 Linux (glibc 2.35 or later) and x86_64 Windows, uploads the
three archives to the release, and merges their checksums into the release's
`SHA256SUMS`, replacing any lines for the same files from an earlier run.
Re-running the workflow for a release replaces its Linux and Windows assets.
These archives are unsigned. They exist from 0.4.0.

## Homebrew tap

After the release is public, `scripts/bump-tap.sh` sets the cask's
version and DMG checksum and the formula's source tarball and checksum in
`lprsrts/homebrew-tap`, taking both checksums from GitHub, and pushes
(`FRINGE_TAP_PUSH=0` only shows the change). It refuses a draft or prerelease and
checks that the DMG downloads without credentials. `FRINGE_TAP_DIR` uses an
existing clean checkout of the tap on `main` instead of a fresh clone.

## Mac App Store

`scripts/appstore.sh` builds the Mac App Store variant: the same bundle, signed
with the App Sandbox entitlements in `appstore/Fringe.entitlements`, an Apple
Distribution identity and the Mac App Store provisioning profile named by
`FRINGE_PROVISIONING_PROFILE`, then packed with `productbuild` and the Mac
Installer Distribution identity. It checks the profile against the identity and
bundle ID first, lists anything missing, and uploads with `altool` only when
`FRINGE_APPSTORE_UPLOAD=1`. `FRINGE_APPSTORE_DRY=1` builds an ad hoc signed
sandboxed app without any of the Apple-side setup.
