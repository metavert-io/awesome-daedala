# Night Burn

![A crown fire running up a forested slope at night, its smoke lit orange from below under a full moon](../media/night-burn/crown-fire.jpg)

A conifer forest on a mountain slope, a wildfire through it at night, and the years after, made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU. Daedala grows the forest (every tree from a species preset, with its fuel by size class) and the valley, and checks them; in the page its solvers run the fire's spread over the ground, the flames and smoke as a fluid, the lightning, the creek, the embers, the air tanker's load, the birds, and the ecology that brings the burn back. The place is invented.

There are three ways in, and a tour of under two minutes through all three:

- **The forest:** golden evening into a moonlit night; look round, or walk in among the trees.
- **The burn:** call lightning, or light a fire by clicking the ground; change the wind, its direction and the drought, dig a firebreak by dragging, or call the air tanker.
- **After the burn:** the morning after, then any year: fireweed on the ash, shrubs and seedlings, the snags coming down, the forest coming back.

## What is simulated

| What | How |
|---|---|
| Douglas fir, ponderosa pine, subalpine fir, lodgepole pine, saplings and snags | `conifer` species presets, `treeskeleton`, `sweep` and `needles`; levels of detail from one skeleton, then impostors beyond 95 m (`daedala/nodes/impostor`) |
| The fuel on every tree: mass by size class, surface to volume, moisture | `fuel` |
| The valley: shaped, eroded and layered into rock, damp ground, meadow, litter and the creek's bed | `heightfield`, `erode`, `fieldwrangle` |
| The trees moving in the wind: trunks leaning in gusts, limbs bobbing, needles fluttering | `daedala/nodes/trees` |
| The forest floor: rocks, stumps, logs, shrubs and cones placed so nothing passes through anything else | `daedala/solvers/settle` |
| The fire's spread: surface fire in the litter, torching, crown fire running uphill, embers starting spot fires | `daedala/solvers/firespread` (Rothermel's surface fire, Van Wagner's crown fire, Albini's spotting) on a 1 m grid |
| Flames and smoke as a fluid: fuel gas burning where it is hot and meets air, soot glowing and then smoke, the column | `daedala/solvers/combustion`, drawn by `daedala/nodes/fire` |
| Trees burning piece by piece: needles flashing off, limbs burning through, the bole charring in cracked blocks that glow while hot and grey over the years | Each tree's burn state in the page, drawn by `daedala/nodes/char` |
| Burned limbs breaking off and tumbling down the slope, trees toppling | `daedala/solvers/rigid` |
| Embers lifted by the fire's updraft, carried by its wind, glowing and cooling | `daedala/solvers/embers` |
| A stepped leader that branches and finds the tallest thing near it; thunder from the bolt's own channel, late by its distance | `daedala/solvers/lightning`, `daedala/sound` |
| The air tanker's drop: the load pouring from the doors and breaking into drops, caught by the crowns, staining the ground, holding the line where it lands thick enough | `daedala/solvers/liquid` in the plane's frame, handed to `daedala/solvers/particles` |
| The creek | `daedala/solvers/swe` |
| Mule deer browsing, bolting from the fire and coming back in the years after | `daedala/solvers/body` (one skin from shapes hung on the bones) and `daedala/solvers/gait` (a four-beat walk, a bound) |
| Swallows over the clearing, put up by the fire, back over the burn later | `daedala/solvers/boids` |
| The years after: fireweed and lupine on the ash, grasses resprouting, morels the first spring, aspen suckers, lodgepole from serotinous cones, firs shading the rest out, snags falling | `daedala/solvers/succession` in a worker, read back for any year |
| Wind in the pines, the creek, birds and crickets, the fire's roar, limbs breaking, the tanker passing | `daedala/sound`, made from what the simulation does |

## Daedala ops and solvers

- **Ops in its scenes:** `heightfield`, `erode`, `fieldwrangle`, `conifer`, `treeskeleton`, `sweep`, `needles`, `fuel`, `blast`, `generate`, `sample`, `assert`.
- **Live in the page:** `daedala/solvers/firespread`, `daedala/solvers/combustion`, `daedala/solvers/embers`, `daedala/solvers/lightning`, `daedala/solvers/succession`, `daedala/solvers/swe`, `daedala/solvers/liquid`, `daedala/solvers/liquid-surface`, `daedala/solvers/particles`, `daedala/solvers/rigid`, `daedala/solvers/boids`, `daedala/solvers/body`, `daedala/solvers/gait`, `daedala/solvers/settle`, `daedala/solvers/path`, `daedala/sound`.
- **Page nodes:** `daedala/nodes/fire`, `daedala/nodes/char`, `daedala/nodes/trees`, `daedala/nodes/impostor`.

## Pictures

![A single fir torching in the forest at night, flames running up its crown and burning litter on the ground round it](../media/night-burn/torching.jpg)

A tree torching: the fire climbing from the litter into one crown.

![A lightning bolt striking a tree on a forested ridge under a grey sky, the tree starting to burn](../media/night-burn/lightning.jpg)

Lightning finding the tallest tree near it.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
