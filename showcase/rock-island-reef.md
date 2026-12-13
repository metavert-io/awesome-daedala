# Rock Island Reef

![Two clownfish over the pale green tentacles of an anemone, with brain corals and sea fans behind them](../media/rock-island-reef/clownfish.jpg)

A dive on an invented tropical reef, made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU. Limestone islands are cut under at the waterline by the tide, with jungle spilling down their sides, over a turquoise lagoon; below are a reef of spurs and grooves in sunlight, a wall dropping into blue, and a corner where the current runs. Daedala grows the reef and its life beforehand; the water, the light, the current and the animals are simulated live in the page.

**Take the dive** is a directed tour of about two and a half minutes, with captions: from dawn above the islands, through the surface, to a hold 45 cm from an anemone and its clownfish, down a groove, under an arch, along the wall to the corner and up into the golden hour. **Swim on your own** starts by the anemones, and the free camera flies anywhere, above or below the water. Time of day runs from dawn to night, when a torch comes on, and sliders set the current and the visibility.

## What is simulated

Grown in the bake:

| What | How |
|---|---|
| The reef: spurs and sand-floored grooves 2 to 5 m deep, terraced steps to the flat, coral heads in rings of sand, the lagoon's slope; heads undercut into mushrooms and arches over the grooves; a wall down to 90 m with buttresses, gullies and overhangs | One height function (`heightfield`, `fieldwrangle`), and `generate` for the rock a height field cannot fold |
| The islands, each its own mushroom with a lumpy top and a deep tidal notch under a sharp lip | Surfaces of revolution from `generate` |
| How far every point is from the rock, which the fish, the current, the seagrass and the camera keep out of | `sdf` |
| Every colony, sponge, clam, anemone, fan, sea star and urchin standing on the bottom, neither floating nor buried, crowded ones made smaller, moved or left out; the scene's check counts overlaps | `settle` |
| Staghorn, bushy and table corals, fans held across the current, whips | `coral`, swept into tubes by `sweep` |
| Brain corals' grooves, sponges' pores and worm patterns | Reaction and diffusion with `pattern` |
| The gorgonians' polyps on fans, whips and soft corals | `polyps` |
| The jungle on the islands: broadleaf trees, figs and snags | `colonize` and `treeskeleton` |
| The dive's camera path, kept off the reef and even in speed; the big animals' routes, cleared for their whole bodies against the rock | `daedala/solvers/path` and the distance field |

Live in the page:

| What | How |
|---|---|
| The sea from above, and from below: Snell's window and the reef mirrored in the surface | `daedala/solvers/ocean` |
| What the water does to light: reds lost first, visibility, the water's own colour at each depth, light shafts | `daedala/solvers/medium` |
| The bright net the waves throw on the bottom, at any depth | `daedala/solvers/caustics` |
| The current over the wall and round the corner: faster where squeezed, eddies behind heads, slower near the bottom | The smoke solver in water mode (`daedala/solvers/smoke`); it carries the fish, the snow and the bubbles and bends the seagrass |
| Tens of thousands of fish keeping apart, steering round rock and splitting round the sharks; jacks milling in one tall column bent by the current | `daedala/solvers/boids`, the nearest fish drawn finer each frame (`daedala/nodes/fish`) |
| Sharks, a manta, a turtle, a grouper, a trevally, a barracuda, a moray, an eagle ray, comb jellies, sea stars | Bodies from `creature` presets, moved by its swim node (`daedala/solvers/creature`) |
| Anemones of 800 tentacles parting round the clownfish; seagrass swaying with the surge | `daedala/solvers/strands` |
| The diver's bubbles swelling as they rise and popping at the surface; marine snow | `daedala/solvers/particles` |
| The reef's 25,000 colonies | Meshes near the camera, impostors beyond about 12 m (`daedala/nodes/impostor`) |
| Water in 3D slapping into the islands' notch (experimental) | `daedala/solvers/liquid` at sea, with `liquid-ocean`, `liquid-surface` and `liquid-whitewater` |

## Daedala ops and solvers

- **Ops in its scenes:** `heightfield`, `fieldwrangle`, `generate`, `sdf`, `settle`, `coral`, `polyps`, `pattern`, `sweep`, `colonize`, `treeskeleton`, `sample`, `wrangle`, `transform`, `normal`, `merge`, `assert`.
- **Live in the page:** `daedala/solvers/ocean`, `daedala/solvers/medium`, `daedala/solvers/caustics`, `daedala/solvers/smoke`, `daedala/solvers/boids`, `daedala/solvers/creature`, `daedala/solvers/strands`, `daedala/solvers/particles`, `daedala/solvers/sdf`, `daedala/solvers/liquid`, `daedala/solvers/liquid-ocean`, `daedala/solvers/liquid-surface`, `daedala/solvers/liquid-whitewater`.
- **Page nodes:** `daedala/nodes/fish`, `daedala/nodes/impostor`, `daedala/nodes/trees`.
- **Bakes:** the reef and its life (`bake.mjs`), the dive's path (`daedala/solvers/path`) and the animals' routes, each a bake in `daedala.json`.

## Pictures

![Limestone islands at dawn with jungle over their tops, each cut under at the waterline by a notch, above a clear lagoon](../media/rock-island-reef/islands.jpg)

The islands at dawn, where the dive starts.

![The reef flat in sunlight: brain corals, sponges, fans and branching corals on pale rock, a sand-floored groove, and a coral head beyond](../media/rock-island-reef/reef-flat.jpg)

The reef flat, every colony placed by `settle`.

![A tall column of silver jacks milling in open blue water at the reef's corner](../media/rock-island-reef/jacks.jpg)

The jacks' column at the corner.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
