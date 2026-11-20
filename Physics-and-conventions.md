The three solvers are compared on [Solvers](Solvers).

- **2D, Ez only.** Every element is an infinite extrusion along z, so a "lens"
  is a cylindrical lens. The only unknown is the out-of-plane field
  `E = Ez(x, y)` (TM_z, s-polarised in optics terms), which obeys the scalar
  Helmholtz equation `∇²E + k0² εr E = 0`. There is no Brewster angle, and an
  Ez-polarised slit in a conductor narrower than λ/2 is cut off, as it should be.
- **Time convention** `E(r, t) = Re{E(r) e^{+jωt}}`. A wave travelling along
  ê is `e^{−jk ê·r}`; outgoing waves are H⁽²⁾ and the Green's function is
  `G = −(j/4) H0⁽²⁾(kR)`.
- **Materials** are entered as `n + ik` (optics convention, `k ≥ 0` absorbs)
  and used internally as `ε = (n − jk)²`. Dielectrics need `1 ≤ n ≤ 6`,
  `0 ≤ k ≤ 1` and `n² − k² ≥ 1`; conductors are perfect (PEC). The background
  index `n_b` is real, from 1 to 4.
- **Dispersive materials** (`"type": "dispersive"`) are Lorentz–Drude models,
  `ε(ω) = ε∞ − Σ ωp²/(ω² − jγω) + Σ Δε ω0²/(ω0² − ω² + jγω)` with frequencies
  as photon energies in eV (ħω = 1.239841984/λ0[µm]). They allow metals
  (ε′ < 0). FEM and MoM use ε at the scene wavelength; FDTD integrates the
  poles in time (one auxiliary current per pole) and matches ε at the scene
  wavelength exactly. Mesh and grid sizes follow |n|, so a metal is resolved by
  its skin depth; FDTD run lengths follow Re n, since light does not cross a
  metal. The preset library (`fringe-cli materials`) has gold, silver,
  aluminium and copper (Rakić et al., Appl. Opt. 37, 5271 (1998)) and BK7 and
  fused silica (Sellmeier formulas as lossless poles). The fits differ from
  Johnson & Christy by up to about 13 % in k. With E along z there is no
  localised surface plasmon on a cylinder: that resonance needs E in the plane.
- **Sources.** A scene has a list of sources, all coherent at the scene
  wavelength; their incident fields add. Each is a plane wave, a Gaussian
  beam or a line source (`"type": "line_source"`): a line current along z,
  which in the plane is a point emitter of cylindrical waves,
  `E = A e^{jφ} H0⁽²⁾(k_b r) / |H0⁽²⁾(2π)|`, so that |E| ≈ A one background
  wavelength away. An emitter must sit in the background, inside the domain
  and at least 0.1 λ_b from every body.
- **Detectors.** A scene may list detectors, read from the solved field
  without another solve. A line detector (`"kind": "line"`, end points p1 and
  p2) gives the time-averaged power flux through the segment per µm in z,
  `S = −Im(E* ∇E) / (2 k0)` with η0 = 1, positive along the normal to the
  right of p1 → p2; a plane wave of amplitude A in background index n_b
  carries `n_b A² / 2` per µm. It reports the total, incident and scattered
  flux (flux is quadratic, so the total is not their sum). A box detector
  (`"kind": "box"`, centre, width and height) gives the mean, integral and
  largest sample of |E|² over the box, for the total and the incident field.
  Values and gradients come from a degree-7 local polynomial on the output
  grid: a plane wave's flux is within 0.15 % at preview resolution and 1e-5
  at final. Detectors must lie inside the domain; near an emitter their
  readings are rough (a warning says so).
- **Units.** Lengths are in µm, angles in degrees in the JSON. The source
  amplitude A sets the field scale; intensity is `|E|²`, shown as `|E|²/A²`
  when normalised to the incident field (with several sources, A is the sum
  of their amplitudes). The automatic colour scale leaves out a disc of
  λ_b/4 around each emitter, where its field is singular.
- **Scattered-field formulation.** The incident field is an exact solution of
  the background: a plane wave, or a Gaussian beam built from propagating
  plane waves (so it is exact, not paraxial; `E_inc` at the waist centre is
  exactly `A e^{jφ0}`), or the Hankel function of a line source. Each solver
  computes the scattered field `E_s`, and `E_tot = E_inc + E_s`, with
  `E_tot = 0` inside conductors.
- **Geometry rules.** Bodies are closed, do not touch or overlap (gap at least
  0.05 λ_b), and lie inside the domain. The domain is the interior rectangle;
  FDTD and FEM add a perfectly matched layer (PML) around it, `pml_wl`
  background wavelengths thick.

## Scene files

Scenes are JSON, schema version 3 (`fringe-cli example lens` prints one);
version 2 files are read and upgraded (their single `source` becomes the
first entry of `sources`, with id `source-1`; they have no detectors). The app
and the CLI read and write the same files. The
[browser viewer](https://fringe.lprsrts.com/web/) shows the current scene as
this JSON under Scene file, where a version 3 scene can be pasted and applied,
and its share links carry the scene JSON compressed.
