# Daedala Garden

![An autumn garden: a red maple overhangs a pond with a stone lantern, a slab bridge, stepping stones and a koi by the lilies](../media/daedala-garden/pond.jpg)

A Japanese pond garden made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU. Every stone, plant, texture, model and map in it comes from Daedala graphs: the ground and the pond, the standing stones and the pebbles, the maples, the pine, the bamboo and the azaleas, the leaf and blossom atlases, the moss, the lantern, the bridge, the deer scarer, the koi and a heron. The stream, the waterfall, the ripples on the pond and the heron's walk run live in the page.

The page has seasons, the time of day and rain, a tour, and a walker: walk the paths, click things, and throw pebbles into the water.

## What is simulated, and what is made

Made in the bake:

| What | How |
|---|---|
| Ground, pond, stream bed, hills and their masks; the pond's current | `heightfield` and `fieldwrangle` (the current as potential flow) |
| The standing stones and the dressed stone the water falls over | The `stone` op (layers, breaks, ledges, chips, sharp edges) and a dressing `wrangle` |
| Pebbles bedded on the ground, none overlapping, floating or buried | `settle` |
| Maples, the pine, bamboo, azaleas, ground cover and the backdrop | `colonize`, `treeskeleton`, `sweep`, `scatter` |
| Leaf, needle, blossom, frond and bare-twig atlases | `twig` and `bake` |
| Grass and iris blades | `blades` and `generate` |
| Moss tiles and tufts | `moss` and `bake` |
| The stream's bed and beach: grain sorted by the flow, scour round stones, ripples, gravel | `streambed` |
| Lantern, bridge, basin, deer scarer, veranda, fence, koi, lilies, insects, bell, a songbird and a heron skinned to 31 bones | `generate` with the modelling kit, written by `export` (parts, pivots, materials, empties, skins, morph targets) |
| How much sky each point of the ground, the stones and the wood sees | `occlusion` |
| The steady stream, the waterfall's lip, its pool and its tongue | `shallow` |
| The stonework's distance field | `sdf` |
| Icicles in winter | `icicles` |

Live in the page:

| What | How |
|---|---|
| The stream over its real bed, every frame | `daedala/solvers/swe` |
| The waterfall: drops leaving the live stream's own brink, clinging to the stone, bursting and landing | `daedala/solvers/particles` against the distance field (`daedala/solvers/sdf`) |
| The pool's rings and foam, the pond's ripples, rain on the water | `daedala/solvers/ripples` |
| Stone darkening where water touches it and drying again | `daedala/solvers/wet` |
| The fall as a liquid, the panel's other two ways to run it: solved in the bake at 1.5 cm and played back, or solved live at 3 cm | `daedala/solvers/liquid` (FLIP), the same module headless and in the page |
| The heron wading: footholds in the shallows, feet planted until they lift | `daedala/solvers/gait` |
| Walking, clicking and thrown pebbles | `daedala/collide`, `daedala/walk`, `daedala/pick` |
| The tour, planned clear of solids and even in speed | `daedala/solvers/path` |
| Water, rain, wind in the leaves, the bell, the deer scarer's knock, footsteps by surface, birds and crickets | `daedala/sound` |

## Daedala ops and solvers

- **Ops in its scenes:** `heightfield`, `fieldwrangle`, `fieldnoise`, `stone`, `settle`, `colonize`, `treeskeleton`, `sweep`, `scatter`, `copytopoints`, `twig`, `blades`, `moss`, `bake`, `streambed`, `shallow`, `sdf`, `icicles`, `occlusion`, `export`, `generate`, `grid`, `line`, `sphere`, `points`, `resample`, `smooth`, `blast`, `merge`, `normal`, `sample`, `wrangle`, `assert`.
- **Live in the page:** `daedala/solvers/swe`, `daedala/solvers/particles`, `daedala/solvers/ripples`, `daedala/solvers/wet`, `daedala/solvers/liquid`, `daedala/solvers/sdf`, `daedala/solvers/gait`, `daedala/solvers/path`, `daedala/collide`, `daedala/walk`, `daedala/pick`, `daedala/sound`.
- **Page nodes:** `daedala/nodes/wood` (wood grain board by board).

## Pictures

![The waterfall between two standing stones, falling into a pool and running down a stream bed of rounded pebbles between ferns](../media/daedala-garden/waterfall.jpg)

The waterfall and the head of the stream.

![The stone lantern lit at night beside the pond, irises and lily pads on dark water under the maple](../media/daedala-garden/lantern.jpg)

The lantern at night.

![The stream winding down from the waterfall between ferns, moss and bamboo, with a bamboo fence behind](../media/daedala-garden/stream.jpg)

The stream, solved live over the bed `streambed` made.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
