For the player's side, see [Puzzles](Puzzles).

## Files

A puzzle is a scene with fixed parts, sources and detectors, a goal and rules
for what the player may add: which shapes and materials, how many, and where.
The puzzles are JSON files in `puzzles/`, one per puzzle, named
`<chapter>-<slug>.json`; they are built into the library and listed by
`fringe-cli puzzle list` and the app. The chapters are Steering light,
Interference, Logic with light, and Metals and emitters (file prefixes
`steering`, `interference`, `logic`, `metals`).

`build.rs` lists the files in `puzzles/` for `include_str!` (`src/puzzle`), so
a new puzzle is a new file and nothing else.

## Scoring

A design is scored at a fixed method and resolution (the method's preview
setting, so a few tenths of a second per source for the bundled puzzles). The
solvers are linear, so each enabled source is solved once on its own and every
case, one setting of the input sources switched on and off, is the sum of
those fields; the detectors are read on each sum. The goals:

| goal | score |
|---|---|
| `truth_table` | contrast in dB between the weakest output that should be 1 and the strongest that should be 0 |
| `maximize` | a line detector's power in % of a reference (by default the source's power; for an emitter, the power it gives off with the design in place), or a box's mean \|E\|² as a multiple of one |
| `minimize` | suppression in dB, −10 log10 of the measured fraction (scattered power, power or \|E\|²) |
| `target` | a split between two detectors: the share must be within a tolerance, and the score is the weaker side's power over its due, in % |

## Thresholds and verification

Each puzzle has a pass threshold and three star thresholds, and one known
solution; `fringe-cli puzzle verify` checks that every known solution passes
with at least one star and that no puzzle passes as it opens.

```sh
fringe-cli puzzle show logic-xor -o xor.json
fringe-cli puzzle score logic-xor design.json
fringe-cli puzzle verify --all
```

The format and the metrics are described in `src/puzzle/mod.rs` and
`src/puzzle/eval.rs`.

## Sounds

`scripts/sound.sh` renders every sound to WAV files in `target/sound/wav`
without playing them, and checks their loudness, timing and peaks.
