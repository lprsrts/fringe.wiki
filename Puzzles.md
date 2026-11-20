A puzzle is a scene with fixed parts, sources and detectors, a goal and rules
for what you may add: which shapes and materials, how many, and where. The
puzzles are in the macOS app and in [fringe-cli](Command-line-tool).

![The Fringe window in puzzle mode: an XOR gate built from one glass slab, with its truth table and contrast chart](https://fringe.lprsrts.com/assets/puzzle.jpg)

## Chapters

The chapters are Steering light, Interference, Logic with light, and Metals
and emitters.

## Goals

A design is scored at a fixed method and resolution (the method's preview
setting, so a few tenths of a second per source for the bundled puzzles). In
a logic puzzle each case is one setting of the input sources switched on and
off, and the detectors are read in each case. The goals:

| goal | score |
|---|---|
| `truth_table` | contrast in dB between the weakest output that should be 1 and the strongest that should be 0 |
| `maximize` | a line detector's power in % of a reference (by default the source's power; for an emitter, the power it gives off with the design in place), or a box's mean \|E\|² as a multiple of one |
| `minimize` | suppression in dB, −10 log10 of the measured fraction (scattered power, power or \|E\|²) |
| `target` | a split between two detectors: the share must be within a tolerance, and the score is the weaker side's power over its due, in % |

## Stars

Each puzzle has a pass threshold and three star thresholds. No puzzle passes
as it opens, and every puzzle has a known solution that earns at least one
star.

## In the app

View > Puzzles (⌘2) opens the puzzle browser and ⌘1 goes back to
the simulator, which keeps its own scene. A puzzle shows its goal, the parts
you may place and the allowed region. Check (⌘R) scores the design. For a
logic puzzle you can then switch the inputs on and off to see each case
without another solve. Progress and your last design for each puzzle stay in
the app's preferences on your Mac.

## Sound

A Check does not show its numbers at once. Each case of a truth table is
measured in turn, with a soft tap, and you hear its detector: the more light
reaches it, the louder and brighter the tone. When a second input cancels the
first, as in XOR's 1 1 case, the tone dims while you listen. Then the score
bar fills and its tone climbs; each star you earn is a note of a chord, and a
near miss stops just under the pass note and beats slowly against it (the
slower the beat, the closer you were). Later Checks of the same puzzle play
only what changed. A click, Space or Esc skips to the result and plays the
verdict once.

All of it is synthesized while the app runs from a few sine partials, from
the values the Check measured; no audio files are bundled. Fringe ▸ Settings…
(⌘,) has the switch, a volume slider with Play Sample, "Animate puzzle
results", and an opt-in tone for a Run Final that took 5 s or more (otherwise
the Dock icon bounces once if Fringe is in the background). View ▸ Puzzle
Sounds is the same switch. Fringe stays silent when "Play user interface
sound effects" is off in System Settings ▸ Sound, unless you choose Play
anyway, and the simulator itself makes no sound. The audio engine starts at
the first Check and stops when nothing has sounded for 4 s.

## From the command line

```sh
fringe-cli puzzle list
fringe-cli puzzle show logic-xor -o xor.json
fringe-cli puzzle score logic-xor design.json
```

To write your own puzzles, see [Puzzle authoring](Puzzle-authoring).
