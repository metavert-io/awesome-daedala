# Liquid Lab

![A dam-break wave curling back along a tiled test tank, its crest breaking into white foam and spray](../media/liquid-lab/dam-break.jpg)

The daylight test tank that Daedala's 3D liquid solver and its drawing were developed in, shown live in three.js WebGPU. The tank is 3 m by 1.5 m with a tiled pool floor and low concrete walls. In it a released column of water surges round a block and up the far wall, two jets arc into a shallow pool, and wooden crates float at the draft the water's own pressure gives them. Each scene can be drawn as a smooth surface made in screen space, as a mesh the GPU builds every frame, or as the particles themselves, with switches for the surface, the whitewater and the coupling to the floating bodies. A second part puts the liquid at sea: a notch in a sea cliff and a pier's piling in open swell.

The project has no scenes or bakes: its page runs Daedala's solvers live. The built-in [liquid lab example](https://github.com/metavert-io/daedala/tree/main/examples/liquid-lab) grew out of it, with a glass tank, checks against known physics and baked runs for machines that cannot run the solver live.

## What is simulated

| What | How |
|---|---|
| Water as particles on a staggered grid (APIC or FLIP), a pressure solve that converges, a free surface between cells, the volume kept | `daedala/solvers/liquid` |
| The dam's block and the cliff as obstacles | Signed-distance volumes (`daedala/solvers/sdf`) |
| Crates floating and tumbling, pushed by the water's own pressure and pushing back | `daedala/solvers/liquid-rigid` |
| Spray, foam and bubbles where the water churns and breaks | `daedala/solvers/liquid-whitewater` |
| The water drawn as a surface: lit, refracting what is behind it, tinted by its depth, white with foam | `daedala/solvers/liquid-surface` |
| The water as a mesh, for close-ups | `daedala/solvers/liquid-mesh` |
| A box of liquid set into the open sea, its sides taking the waves in and out | `daedala/solvers/liquid-ocean` with `daedala/solvers/ocean` |

## Daedala ops and solvers

- **Live in the page:** `daedala/solvers/liquid`, `daedala/solvers/liquid-rigid`, `daedala/solvers/liquid-whitewater`, `daedala/solvers/liquid-surface`, `daedala/solvers/liquid-mesh`, `daedala/solvers/liquid-ocean`, `daedala/solvers/ocean`, `daedala/solvers/sdf`.

## Pictures

![The released column of water climbing the tank's far wall in a sheet of water and spray](../media/liquid-lab/far-wall.jpg)

The dam break reaching the far wall.

![Two jets of water arcing into a shallow pool in the tank, white water where they land](../media/liquid-lab/jets.jpg)

Two jets.

![Three wooden crates tossed and floating on the surging water in the tank](../media/liquid-lab/crates.jpg)

Floating crates, coupled to the water both ways.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
