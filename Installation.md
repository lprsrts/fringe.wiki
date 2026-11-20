The macOS app and `fringe-cli` are installed separately. To try Fringe without
installing anything, use the [Browser viewer](Browser-viewer) at
[fringe.lprsrts.com/web/](https://fringe.lprsrts.com/web/).

## macOS

Fringe needs macOS 26 or later on Apple silicon.

With [Homebrew](https://brew.sh):

```sh
brew install --cask lprsrts/tap/fringe      # the app
brew install lprsrts/tap/fringe-cli         # the command-line tool, built from source
```

Or download `Fringe-<version>-macos-arm64.dmg` from
[Releases](https://github.com/lprsrts/fringe/releases) and drag Fringe to
Applications. The app is signed with a Developer ID and notarized by Apple, and
it works offline. Each release also has a prebuilt `fringe-cli` tarball and
`SHA256SUMS`.

## Linux and Windows

The app is macOS only, but `fringe-cli` runs on Linux (x86_64 and aarch64,
glibc 2.35 or later) and Windows (x86_64). From the release after 0.3.0, download
`fringe-cli-<version>-<target>.tar.gz` (Linux) or `.zip` (Windows) from
[Releases](https://github.com/lprsrts/fringe/releases), unpack it and run
`fringe-cli --help`. These builds are not signed. They are built and attached
to each release by `.github/workflows/cli.yml`, which also adds their checksums
to the release's `SHA256SUMS`.

## From source

`cargo build --release --bin fringe-cli` builds the command-line tool on any of
these platforms; see [Building from source](Building-from-source) for the app
and the rest.
