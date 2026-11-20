`fringe-cli` solves scenes, renders PNGs and frames, writes the field as NumPy data, checks scenes, runs the validation cases and scores puzzles.

## Getting it

On macOS, `brew install lprsrts/tap/fringe-cli` builds it from source, and each release has a prebuilt, signed and notarized `fringe-cli-<version>-aarch64-apple-darwin.tar.gz`. From the release after 0.3.0, each release also has unsigned archives for Linux (x86_64 and aarch64, glibc 2.35 or later) and Windows (x86_64): `fringe-cli-<version>-<target>.tar.gz` (Linux) or `.zip` (Windows), built and attached by `.github/workflows/cli.yml`. Unpack it and run `fringe-cli --help`. See [Installation](Installation).

To build it yourself:

```sh
cargo build --release --bin fringe-cli
target/release/fringe-cli --help
```

## Examples

```sh
# List the example scenes, then solve one and write a PNG (final quality).
fringe-cli example
fringe-cli example lens | fringe-cli solve - -o lens.png

# The real part with a diverging map, at a given phase, 3000 px wide, with outlines.
fringe-cli example double_slit > slit.json
fringe-cli solve slit.json -o slit.png --quantity real --phase-deg 90 --width 3000 --outlines

# A quick preview with another solver, plus the complex field as NumPy data.
fringe-cli solve slit.json -o slit_fem.png --solver fem --quality preview --npy slit.npy

# 24 frames over one optical cycle (one solve).
fringe-cli frames slit.json -o frames/ --frames 24 --quantity real

# Detector readings (printed after the solve, and in the --stats JSON).
fringe-cli example emitter_mirror | fringe-cli solve - -o mirror.png --stats mirror.json

# Check a scene: validation issues, cost estimates, derived values.
fringe-cli check slit.json

# The material presets with n + ik at 633 nm, and gold as scene material JSON.
fringe-cli materials --wavelength 0.633
fringe-cli materials gold

# Solve one scene with all three solvers: time, the intensity peak on the axis
# past the last element, and the difference between each pair.
fringe-cli compare slit.json

# The validation cases (add --slow for all of them).
fringe-cli validate --case mie_diel,balance --solver all

# Puzzles: list them, print one, score a design, check every reference solution.
fringe-cli puzzle list
fringe-cli puzzle show logic-xor -o xor.json
fringe-cli puzzle score logic-xor design.json
fringe-cli puzzle verify --all
```

`SCENE` may be `-` for standard input. Colormaps: `viridis`, `inferno`,
`plasma`, `turbo`, `laser_glow`, `asympton`, `spectral_glow` (sequential),
`rdbu` (diverging, for the real part), `twilight`, `phase_wheel` (cyclic, for
phase). Exit codes: 0 ok, 1 check or validation failure, 2 usage, 3 solve
error or a file that could not be read or written, 130 cancelled (Ctrl-C).

## Field data

The `.npy` file is complex128 with row 0 at the top (y_max); a `.npy.json`
sidecar next to it records the grid.

The app's Export Field Data writes the same field as one NumPy archive instead,
which a sandboxed app can save through a single save panel:

```python
import json, numpy as np
f = np.load("fringe-fdtd-total.npz")
field, x, y = f["field"], f["x"], f["y"]   # (ny, nx) complex128; x[i], y[row] in µm, y[0] = top row
info = json.loads(f["info"].item())        # grid, solver and run info
```

Puzzles are described in [Puzzles](Puzzles) and [Puzzle authoring](Puzzle-authoring).
