# Monsoon Alley

![Monsoon Alley at night: paper lanterns and pink and green neon signs over a rain-soaked, reflective street, with cars and steam further down the block](../media/monsoon-alley/street.jpg)

A street at night in a monsoon cloudburst, made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU. Daedala generates the street (the buildings, their weathering, the wires, the rubbish) and checks it; in the page its solvers run live: the flood, the wind, the cables, the cloth, the spray and the falling sign.

**Watch the storm** plays a directed storm of about 70 seconds with captions and sound. **Explore** hands you the camera and the controls.

## What is simulated

Live in the page:

| What | How |
|---|---|
| Water on the road: puddles, gutters, drains, and the surge when they block | The shallow-water solver over the street (`daedala/solvers/swe`); the street's shader reads its depth per pixel |
| The wind channelled down the street and eddying in the alley; steam from vents, a manhole and a food cart's pot | The smoke solver as moving air (`daedala/solvers/smoke`); rain, spray, cables, cloth and steam are all blown by it |
| 99 overhead cables, the utility poles' wire tangles, lantern strings and a pair of sneakers hanging by their laces | The cable solver (XPBD), settled in the bake and swinging live (`daedala/solvers/cables`) |
| Awnings, laundry, banners, and a tarp that fills with rain and dumps it | The cloth solver (`daedala/solvers/cloth`), each fabric beading or soaking up the rain |
| Splashes, downspout streams, drips off the cables and window units, sparks | GPU particles (`daedala/solvers/particles`) |
| The hanging sign tearing loose and breaking where it lands | The cables, then rigid bodies glued from pieces cut in the bake by `fracture` (`daedala/solvers/rigid`) |
| Water in 3D where flat water cannot do it: the tarp's load falling into the gutter, the nearest downspouts pouring, the surge shoving the scooters and floating the rubbish | The liquid solver in regions set into the street's shallow water, handing water back and forth with it (`liquid`, `liquid-swe`); scooters and rubbish as bodies the water pushes (`liquid-rigid`); spray and foam (`liquid-whitewater`); one surface drawn in screen space (`liquid-surface`) |

Made in the bake:

| What | How |
|---|---|
| The buildings in six styles: storeys, bays, recessed windows, shopfronts, balconies, bay windows, grilles, cornices and roofs; air conditioners on the sills | `facade`, with settings per building as attributes |
| Streaks under sills, rust under units, moss low down, soot over the kitchen exhausts | `weather`, with `smoke` carrying the exhaust fumes |
| Silt where water lay still, tide marks and washed channels | `shallow` recording a three-minute storm, which the page starts from |
| Rubbish piled by the poles and the shut shops | `rigid`: 110 bodies dropped and settled |
| Covers draped over things on the street | `cloth` |
| Conduits up the façades | `shortestpath` over a wall grid costed by what is behind it (windows cost more), swept into pipes |

## Daedala ops and solvers

- **Ops in its scenes:** `heightfield`, `fieldwrangle`, `facade`, `weather`, `smoke`, `shallow`, `cables`, `cloth`, `rigid`, `fracture`, `shortestpath`, `sweep`, `extrude`, `generate`, `load`, `sample`, `wrangle`, `merge`, `normal`, `points`, `assert`.
- **Live in the page:** `daedala/solvers/swe`, `daedala/solvers/smoke`, `daedala/solvers/cables`, `daedala/solvers/cloth`, `daedala/solvers/particles`, `daedala/solvers/rigid`, `daedala/solvers/liquid`, `daedala/solvers/liquid-swe`, `daedala/solvers/liquid-rigid`, `daedala/solvers/liquid-whitewater`, `daedala/solvers/liquid-surface`.
- **Page nodes:** `daedala/nodes/impostor` (wall units, sill pots and plants beyond 12 to 18 m, baked at load from the same wet materials).

## Pictures

![Low over the wet asphalt: a puddle reflecting the neon, rain falling, a red cover over a scooter by the kerb and traffic cones in the mist down the street](../media/monsoon-alley/flood.jpg)

The street's shallow water: puddles in the potholes and water along the gutter.

![The street from above a crossing: lit signs, air conditioners and wires on the walls, the wet road shining under the street lights](../media/monsoon-alley/above.jpg)

From above: the cables and the façades' units, signs and windows.

![At street level: a bookshop's lit shelves and a pharmacy sign, cables overhead and the pavement shining in the rain](../media/monsoon-alley/shopfronts.jpg)

Shopfronts from `facade`, with interiors drawn behind the glass.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
