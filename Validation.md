The solvers themselves are described on [Solvers](Solvers).

`fringe-cli validate --case all --solver all --slow` runs every case against an
analytic reference: Mie series for cylinders (PEC, dielectric, lossy, high
index, silver and gold), the series by Graf's addition theorem for a line
source next to a cylinder, the Airy formula for a slab under a Gaussian beam,
and the image method for a flat PEC mirror. The error is the relative L2 norm of the total
field over the case region, at final quality; FDTD leaves out points within
two cells of an interface. The metal cylinders are small, so `validate` also
prints the error of the scattered field alone (FDTD 1.9e-3 to 9.9e-3, FEM
6.0e-4 to 6.9e-4, MoM 2.3e-5 to 3.0e-4). The line-source cases leave out a
disc of λ_b/4 around the emitter. Measured on the release build:

| Case | MoM | FEM | FDTD |
|---|---|---|---|
| `mie_pec` (PEC cylinder r = 1, FDTD at 30 cells/λ) | 3.2e-5 | 4.3e-4 | 6.8e-3 |
| `mie_pec_37` (same, incidence 37°) | 3.1e-5 | 4.3e-4 | 4.1e-3 |
| `mie_pec_resonance` (PEC at an interior resonance, CFIE, 9 radii) | 3.8e-5 | – | – |
| `mie_diel` (n = 1.5, r = 1) | 1.1e-4 | 4.0e-4 | 8.9e-3 |
| `mie_lossy` (n = 1.5 + 0.05i) | 4.7e-5 | 3.0e-4 | 4.0e-3 |
| `mie_high_index` (n = 3.5, r = 0.5) | 7.5e-5 | 5.4e-4 | 1.8e-2, unsettled |
| `slab_airy_0` (slab, Gaussian beam, 0°) | 1.3e-6 | 1.1e-3 | 5.6e-4 |
| `slab_airy_30` (30°) | 1.0e-5 | 8.5e-4 | 1.1e-2 |
| `slab_lossy` (k = 0.05) | 8.6e-7 | 9.2e-4 | 2.6e-3 |
| `mirror_0` (flat PEC mirror, Gaussian beam) | 1.8e-6 | 5.0e-4 | 2.7e-3 |
| `mirror_25` (25°) | 1.1e-5 | 4.7e-4 | 1.1e-2 |
| `mirror_off_grid` (`mirror_0` with the face Δ/4 off the FDTD grid) | 1.8e-6 | 5.4e-4 | 4.1e-3 |
| `mom_self` (12 against 16 panels/λ) | 2.5e-4 | – | – |
| `pml_hygiene` (domain 8 µm against 16 µm; FEM at 25 per λ) | – | 5.2e-5 | 9.4e-7 |
| `balance` (energy balance, lossy cylinder) | 1.1e-4 | 8.0e-5 | 1.0e-3 |
| `mie_silver` (silver r = 0.1 µm, λ0 = 0.5 µm) | 3.1e-5 | 2.2e-4 | 7.6e-4 |
| `mie_gold` (gold r = 0.15 µm, λ0 = 0.633 µm) | 8.9e-6 | 2.3e-4 | 7.2e-4 |
| `mie_silver_plasmon` (silver r = 0.06 µm at ε′ ≈ −1, λ0 = 0.345 µm) | 6.5e-5 | 1.5e-4 | 2.1e-3 |
| `bk7_plain` (BK7 preset against the plain index at λ0 = 1 µm) | 0 | 9e-15 | 3.8e-5 |
| `line_pec` (line source 0.9 µm from a PEC cylinder r = 1, FDTD at 30 cells/λ) | 4.1e-5 | 5.1e-4 | 6.8e-3 |
| `line_diel` (same, n = 1.5) | 1.4e-4 | 4.7e-4 | 4.5e-3 |
| `line_plane_diel` (the line source and a plane wave at 30° together) | 1.4e-4 | 4.4e-4 | 4.5e-3 |
| `free_beam`, `transparent`, `line_free` (no scattering) | 0 | 0 | 0 |
| `detector_plane` (line flux and box mean intensity in a plane wave at 30°, n_b = 1.33) | 2.6e-6 | 2.6e-6 | 9.8e-9 |
| `slab_power` (|R + T − incident| / incident, slab with R ≈ 0.15, Gaussian beam) | 1.2e-6 | 4.7e-4 | 7.3e-8 |
| `slab_lossy_power` (absorbed fraction ≈ 0.82 against the Airy field's) | 6.5e-7 | 1.8e-4 | 2.3e-3 |

The detector rows measure readings rather than fields. In `slab_power` the
solvers conserve power to the errors shown; the split into R and T is less
exact for FDTD (R = 0.1442 against the Airy field's 0.1484 at 24 cells/λ;
the field itself is off by 4.2e-3 in this scene) than for FEM (0.1485) and
MoM (0.1484). Both slab rows also bound the larger of |R − R_Airy| and
|T − T_Airy| at final quality, at twice the measured 1.1e-6 (MoM), 5.4e-4
(FEM) and 4.2e-3 (FDTD).

Convergence: FEM P3 between 9 and 15 per λ converges at order 5.8; FDTD with
sub-pixel averaging converges at order 2.0 (least squares over 12–30 cells/λ)
and is 4.1 times more accurate at 24 cells/λ than without it. The MoM EFIE at
the PEC resonance is ill-conditioned (condition number 7.9e5) where the CFIE
stays at 4.7.

Each case passes if its error is within the bound in `src/analytic/cases.rs`:
twice the value above, or the accuracy target the case was written with if
that is smaller. A change that makes a solver less accurate therefore fails
`validate` and `cargo test`.

The three solvers are also compared with each other
(`cargo test --release --test cross_solver -- --ignored`). On the default lens
scene, against MoM at 20 panels/λ (itself within 4.8e-5 of 16 panels/λ):

| | FEM | FDTD | MoM |
|---|---|---|---|
| final, relative L2 difference | 1.4e-3 | 7.6e-3 | 4.8e-5 |
| final, focal peak x (reference 5.62 µm) | 5.57 µm | 5.57 µm | 5.62 µm |
| final, peak \|E\|² (reference 2.415) | +0.14 % | +0.08 % | 0 |
| preview, relative L2 difference | 3.4e-2 | 4.3e-2 | 8.4e-3 |
| preview, focal peak x | 6.13 µm | 5.35 µm | 5.62 µm |
| energy balance of the lossless lens | 1.4e-4 | 4.0e-5 | 5.5e-6 |

The intensity maximum along the axis is very flat (it changes by 0.1 % over
±0.1 µm), so the focal peak position moves by a few hundredths of a micrometre
with errors of 1e-3 in the field. On the double slit (x ≥ −4 µm), FEM is
within 2.0e-2 of MoM and FDTD within 4.3e-2.

The paraxial focus that the app marks for a lens (and `fringe-cli check`
reports) is the thick-lens geometric focus, x ≈ 9.0 µm on the default
scene. The computed intensity peak is near 5.6 µm: a 3 µm waist in a 10 µm
aperture is far from the paraxial limit.
