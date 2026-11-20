Publishing a release is on [Releasing](Releasing).

## Core, CLI and app

You need a Rust toolchain and the Xcode command-line tools (no Xcode). The
app needs macOS 26.

```sh
cargo test --release                       # fast tests
cargo test --release -- --ignored          # slow tests (validation, cross-solver)
FRINGE_PERF=1 cargo test --release -- --ignored --test-threads=1   # with timing asserts
scripts/build.sh                           # static library, then the Swift app
scripts/bundle.sh                          # the above, then target/Fringe.app, signed ad hoc
                                           # (or with FRINGE_SIGN_IDENTITY="Developer ID Application: …")
scripts/release.sh                         # signed, notarized DMG + CLI tarball + SHA256SUMS in dist/
scripts/bump-tap.sh                        # after gh release create: point lprsrts/homebrew-tap at it
scripts/appstore.sh                        # sandboxed Mac App Store build + signed .pkg in dist/
scripts/check-schema.sh                    # build, then check that the app and the core agree on the scene JSON
scripts/ui-shots.sh [PREFIX]               # render app window states offscreen to target/ui-shots/, without opening the app
scripts/sound.sh                           # render the puzzle sounds to target/sound/wav and check them, without playing them
```

The app's minimum macOS is tied to the Rust toolchain: Homebrew's `rustc`
ships its standard library built for macOS 26, and the Swift target must not
claim anything older or `ld` warns about every std object.

`fringe-cli` alone builds on Linux and Windows too (`cargo build --release --bin fringe-cli`).
The workflow `.github/workflows/cli.yml` builds and tests it for x86_64 and aarch64
Linux (on Ubuntu 22.04, so glibc 2.35 or later) and x86_64 Windows on every pull
request and push to main.

## App icon

The app icon is a Liquid Glass icon, `icon/AppIcon.icon`: a double slit with
its fan of interference maxima, the rays at the true angles sin θ = m λ/d. Its
SVG layers come from `icon/layers.py`. `icon/build.sh` writes them, compiles the
icon with `actool` into `icon/compiled` and renders `icon/preview.png`; it needs
Xcode, or open the `.icon` in Icon Composer. The compiled files are checked in,
so `scripts/bundle.sh` works with the command-line tools alone.

## Browser viewer

The browser viewer runs the same Rust solvers compiled to WebAssembly. It has two parts:
`wasm/`, the crate `fringe_wasm` (fringe_core behind wasm-bindgen, in its own
workspace so the main crate's build and lockfile are untouched), and `web/`, a
Vite + React app on Astryx that bundles it.

`wasm/build.sh` needs a Rust toolchain with the `wasm32-unknown-unknown` target
(Homebrew's rust has none) and wasm-bindgen-cli 0.2.130. With rustup:

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130
```

The script uses `$CARGO` if set, else rustup's stable toolchain in `$RUSTUP_HOME`
when there is one, else `cargo` on `PATH`; `wasm-bindgen` is looked up on `PATH`
and in `$CARGO_HOME/bin`. It builds with SIMD128 into `web/src/pkg` (the ES module
the viewer bundles) and `wasm/pkg-simd/` (for `node bench.mjs 3 pkg-simd`). With
`--plain` it also builds without SIMD into `wasm/pkg/` for comparison.

Then build the viewer with Node:

```sh
sh wasm/build.sh
cd web
npm ci
npm run dev                                # local dev server
npm run build                              # type check, then build into site/public/web/
npm run check                              # type check only
```

`npm run build` writes to `site/public/web/` (served at `/web/`), which git ignores,
as it does `web/src/pkg/`. The site's deploy runs the same steps; see
[Architecture](Architecture).

## Images

The images in the README (the header, the gallery GIFs and the app screenshots)
are served by the website from `site/public/assets/`, so they live in one place,
for example `https://fringe.lprsrts.com/assets/...`.
