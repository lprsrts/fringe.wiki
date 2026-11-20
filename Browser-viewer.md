The browser viewer at [fringe.lprsrts.com/web/](https://fringe.lprsrts.com/web/)
runs the same Rust solvers, compiled to WebAssembly, in the page. Solves in the
browser are always at preview quality. It opens the
built-in examples, lets you edit and move elements and sources, and can share a
scene as a link or embed it in another page with an `<iframe>`.

## Solving

A solve runs in a Web Worker, off the page's main thread, on a single thread,
one request at a time. Stopping a solve replaces the worker, since a solve
can't be interrupted. The solver is the scene's own unless you pick another:

| Solver | In the browser |
|---|---|
| FDTD | Time domain on a grid: fast for most scenes. |
| MoM | Method of moments: exact radiation, solves only on the elements. |
| FEM | The slowest in a browser: a few seconds and a lot of memory for larger scenes. |

A solve may plan for at most 1024 MB in the browser. A scene can raise its own
limit (`solver.memory_limit_mb`), which the native app allows; here it is
capped, so a link can't ask for a multi-gigabyte solve.

## Links

The page keeps its state in the URL hash, so a link or an iframe carries the
scene. The hash never reaches a server.

| Parameter | Meaning |
|---|---|
| `ex=<name>` | a built-in example, unmodified (e.g. `ex=lens`) |
| `s=<data>` | any scene, as compressed scene JSON (deflate-raw, base64url) |
| `m=fdtd\|mom\|fem` | solver override |
| `q=intensity\|real\|magnitude\|phase` | displayed quantity |
| `c=<colormap>` | colormap, one of `inferno`, `viridis`, `plasma`, `turbo`, `laser_glow`, `spectral_glow`, `asympton`, `rdbu`, `twilight`, `phase_wheel` |
| `a=1` | animate over one optical cycle |
| `embed` | only the field, for an `<iframe>` |

For example, `https://fringe.lprsrts.com/web/#ex=talbot&m=fdtd&c=laser_glow`.

Links are capped and checked before use. The page reads at most 32,000
characters of `s=` and stops inflating once the scene passes 1,000,000 bytes.
The scene is then parsed and its shape checked; if it can't be used, the page
says why and opens the lens example instead. Unknown values of `m`, `q` and
`c` are ignored, and an unknown `ex` opens the lens example.

## Share and Embed

**Share** copies a link that opens the scene exactly as it is now (on a phone it
opens the system share sheet).

**Embed** shows HTML to paste into a page. The iframe is 640 pixels wide and as
tall as the scene's aspect ratio makes it. For the lens example:

```html
<iframe src="https://fringe.lprsrts.com/web/#embed&amp;ex=lens" width="640" height="360" style="border:0;border-radius:8px" loading="lazy" title="Fringe simulation"></iframe>
```

An embedded simulation solves when it scrolls into view, and has an "Open in
Fringe" button that opens the same scene in the full viewer.
