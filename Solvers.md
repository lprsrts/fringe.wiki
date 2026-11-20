The app, `fringe-cli` and the browser viewer run the same three solvers; the browser runs them compiled to WebAssembly.

| | FDTD | FEM | MoM |
|---|---|---|---|
| Method | Yee grid in time, run to steady state, then a DFT | P3 Lagrange triangles (P2 optional), curved boundaries, sparse LU | boundary integrals on curved panels, dense LU |
| Boundaries | staircased, with sub-pixel ε averaging and conductor surfaces placed between grid nodes | exact to the mesh | exact |
| Open space | CPML | complex-stretch PML | exact (Green's function) |
| Default resolution, preview / final | 10 / 24 cells per λ | 9 / 15 per λ | 8 / 16 panels per λ |

Limits worth knowing:

- **FDTD** has trouble with high-Q resonances. It ramps the source in over
  four periods and waits for the field to settle; a mode that rings for longer
  than the period cap (ramp + 3 transit times + 30 periods) stops it unsettled,
  and the result then carries a "not fully settled" warning. The validation
  case `mie_high_index` (n = 3.5, r = 0.5 µm, with a Q ≈ 240 resonance near
  the drive) is one: the field is still within 2 % of Mie, but it does not
  settle. A conductor's surface is placed between grid nodes along each grid
  line, so a flat face is accurate wherever it falls on the grid (the
  `mirror_off_grid` case checks this), but corners are still staircased, and
  on PEC scenes FDTD is the least accurate of the three solvers. Conductors
  thinner than a cell are rejected. The grid's phase velocity depends on the
  direction; FDTD corrects it exactly along one axis, the beam's when there is
  one beam, and otherwise (an emitter, or beams in different directions)
  along 22.5°, half-way between the grid axes and the diagonals, which halves
  the worst error. An emitter's incident field uses the grid's wavenumber in
  each direction from it; with the remaining anisotropy it is within 9.4e-3
  of the exact Hankel function over the 8 µm `line_free` domain at
  24 cells/λ, and the error grows with the distance in wavelengths. An
  emitter close to a high-index body can excite modes that ring past the
  period cap (it then warns as above).
- **FEM** factorises one sparse matrix. That factorisation cannot be
  interrupted: Cancel takes effect before or after it, not during, so a large
  final solve can take a few seconds to stop.
- **MoM** needs piecewise-homogeneous bodies in a homogeneous background:
  every body is one material, separated from the others. The dense LU grows as
  N³ in the number of panels, so it suits scenes with a modest total perimeter
  in wavelengths. It needs no PML, and it is the most accurate of the three on
  the scenes it handles, which is why it is the reference on the [Validation](Validation) page.

`fringe-cli check` and the app show the estimated unknowns, time and memory
before solving; a scene whose estimate is over the memory limit is refused
(`too_large`) rather than started. A preview over the limits first drops its
resolution, to no less than 60 % of the default, and the check says so
(`preview_coarsened`); a preview resolution set in the scene is never lowered.

## Timings

Timings for the default lens scene on an M-series Mac, release build, best
of three runs (other jobs on the machine make single runs noisy):

| | FDTD | FEM | MoM |
|---|---|---|---|
| preview | 0.19 s | 0.64 s | 0.08 s |
| final | 1.38 s | 2.30 s | 0.98 s |
| final, memory | 76 MB (estimate) | 1.6 GB (measured peak) | 50 MB (estimate) |

Most of the FEM time is the sparse LU; most of the MoM final time is
evaluating the field on the output grid. Cancelling takes under 30 ms in
every stage except inside the FEM factorisation.
