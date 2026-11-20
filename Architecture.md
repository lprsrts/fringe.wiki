Building is on [Building from source](Building-from-source).

The crate `fringe_core` builds as an rlib (for the CLI and tests) and a static
library. The Swift package links `target/release/libfringe_core.a` through the
`CFringeCore` module, which wraps `include/fringe_core.h`. The header exists twice
(`include/` and `swift/Sources/CFringeCore/include/`); a test checks that the
copies are identical, so change both.

The browser viewer at [fringe.lprsrts.com/web/](https://fringe.lprsrts.com/web/)
uses the same crate: `wasm/` wraps `fringe_core` with wasm-bindgen as the crate
`fringe_wasm`, in its own workspace with its own `wasm/Cargo.lock`, and `web/`
is the Vite + React app that runs it in a worker and handles share links and
embeds. On wasm32 there are no threads (faer's rayon feature and `ctrlc` are
native only), and `std::time::Instant::now` panics, so the crate uses
`src/time.rs`, which reads `performance.now()` through `web-time` there.

## Layout

```
src/scene/          scene JSON types, validation, examples, derived values
src/geometry/       shapes, curved contours, inside tests, intersections
src/source/         incident fields: plane wave, angular-spectrum Gaussian, line source, Yee matching
src/special/        Bessel and Hankel functions, Green's function, quadrature
src/solver/fdtd/    FDTD
src/solver/fem/     FEM
src/solver/mom/     MoM
src/solver/         shared solver interface, field grid, cancellation
src/analytic/       Mie, Graf (line source), Airy slab, PEC image references; validation cases and metrics
src/render/         colormaps, field to RGBA, PNG, .npy and .npz export
src/detectors.rs    detector readings (flux, |E|² over a box) from a field on a grid
src/puzzle/         puzzle types, the bundled catalog, rule checks and scoring
puzzles/            the puzzles, one JSON file each (listed by build.rs)
src/problem.rs      a scene compiled for one solve: bodies, incident field, settings per quality
src/check.rs        the check report: issues, cost estimates, derived values
src/types.rs        complex numbers, 2D vectors, rectangles
src/time.rs         Instant that also works on wasm32 (web-time there)
src/linalg.rs       dense and sparse LU (faer)
src/job.rs, ffi.rs  background jobs and the C ABI
src/lib.rs          crate root and re-exports
src/bin/fringe_cli.rs fringe-cli
include/            C header for the ABI
swift/              SwiftUI app (Swift package "Fringe")
wasm/               fringe_core for WebAssembly (wasm-bindgen), its build script and a Node benchmark
web/                browser viewer: Vite + React app on Astryx, built into site/public/web/
scripts/            build, bundle, release, App Store, tap and schema-check scripts
appstore/           App Sandbox entitlements for the Mac App Store build
icon/               app icon: the Icon Composer document, its layer generator and the compiled icon
site/               fringe.lprsrts.com: the app page, privacy and support (a static Worker), the README's images and the browser viewer
tests/              integration tests; tests/fixtures holds example scenes and Bessel references
.github/workflows/  cli.yml: fringe-cli for Linux and Windows, built and tested on each PR and push to main, attached to each published release
CITATION.cff        citation metadata (version and release date)
```

## Site

`site/` is a Worker that only serves `site/public/` (static files, no code).
Deploy with `npx wrangler@4 deploy` from `site/`. Before each deploy, the build
step in `site/wrangler.jsonc` compiles the solver to WebAssembly and builds the
viewer into `site/public/web/`, which git ignores:

```sh
sh ../wasm/build.sh && cd ../web && npm ci --no-audit --no-fund && npm run build
```

It needs Node and the Rust toolchain described in `wasm/build.sh`. The privacy
and support pages are written from `PRIVACY.md` and `SUPPORT.md` by `site/pages.py`.

## CLI on Linux and Windows

`.github/workflows/cli.yml` builds `fringe-cli` for `x86_64-unknown-linux-gnu`,
`aarch64-unknown-linux-gnu` (both on Ubuntu 22.04, glibc 2.35) and
`x86_64-pc-windows-msvc` (C runtime linked statically), with the runner's paths
remapped as for a macOS release, and runs the tests. When a release is published,
it attaches the archives to it and merges their checksums into its `SHA256SUMS`.
These archives are unsigned. macOS builds stay local (`scripts/release.sh`), since
they are signed and notarized. See [Releasing](Releasing).
