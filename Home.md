# Fringe

![Interference fringes behind a double slit, solved with Fringe](https://fringe.lprsrts.com/assets/social.png)

Fringe solves 2D optics scenes with full-wave electromagnetics and draws the
field. You place lenses, slabs, prisms, mirrors, slits, gratings, cylinders
and waveguides in Gaussian beams, plane waves or the light of point emitters,
pick one of three solvers (FDTD, FEM or MoM), and get the complex field Ez on
a grid. The core is a Rust library. It runs in the browser at
[fringe.lprsrts.com/web/](https://fringe.lprsrts.com/web/) (compiled to
WebAssembly), in a native macOS app, and in `fringe-cli`, which solves scene
files and writes PNG and NumPy output.

## Using Fringe

- [Installation](Installation): the Mac app, `fringe-cli` on macOS, Linux and Windows
- [Browser viewer](Browser-viewer): the solvers in the browser, share links and embeds
- [Command-line tool](Command-line-tool): `fringe-cli` commands and examples
- [Gallery](Gallery): animated solves, one solve per frame
- [Puzzles](Puzzles): the 20 puzzles and their sound

## How it works

- [Physics and conventions](Physics-and-conventions): the 2D Ez model, time convention, materials
- [Solvers](Solvers): FDTD, FEM and MoM compared
- [Validation](Validation): the cases checked against analytic references

## Contributing

- [Building from source](Building-from-source): the library, CLI, app, wasm and website
- [Architecture](Architecture): the repository layout
- [Puzzle authoring](Puzzle-authoring): writing and checking puzzle files
- [Releasing](Releasing): version bumps, tags and release builds
