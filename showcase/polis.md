# Polis

![Polis from the air at golden hour: the city and its towers along a winding river that runs out to the bay](../media/polis/city.jpg)

A world and city simulation made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU. It is not a game: there are no scores, budgets or goals. A region's land is shaped by geology and water, and a town is founded where the land says it should be and grows into a city over about 900 years, from a village in 1100 to the modern city, with its economy, its transport, a great fire, its ships and its nights. The place is invented.

- **Watch it happen:** a tour of about two and a half minutes.
- **Shape a world:** eight sliders and drawing tools (paint land or sea, draw a mountain spine, nudge a river) seed a coast, and millions of years run on the GPU in under a minute while you watch. The address holds the world's short code, so anyone who opens it gets the same world.
- **Explore:** fly from high over the region down to the street, or walk; choose the year and the time of day; overlays show geology, rain, biome, the flood zone and the city's own layers.

## What is simulated

The land:

| What | How |
|---|---|
| Plates and their uplift: belts where they converge, rifts at sea where they part, ridges you draw | `daedala/solvers/tectonics` |
| Deep time: rivers cutting back into rising land, lakes filling, sediment to floodplains, deltas and the shelf, hillslope creep, valley glaciers, the sea falling in an ice age and drowning the valleys after | `daedala/solvers/streampower` (the stream-power law), live in the page |
| Rain from the prevailing wind over the relief, a dry lee, temperature with height, the snowline, biomes | `daedala/solvers/climate` |
| Lakes at their spill level, discharge and stream orders, rivers with their width and depth from their flow | `daedala/solvers/hydrology` |
| Forests, heath, marsh and beaches where the climate puts them | `daedala/solvers/ecoscatter`; trees grown with `conifer`, `colonize`, `treeskeleton`, `sweep` and `needles`, impostors to 3.5 km (`daedala/nodes/impostor`, `daedala/nodes/forest`) |
| The ground from 20 km up to a metre from the camera; the sky's light and haze | `daedala/nodes/terrain`, `daedala/nodes/sky` |
| The sea, and ships floating on it | `daedala/solvers/ocean` |
| A 100-year storm flooding the river through the city, with its buildings and walls as obstacles | `daedala/solvers/swe` |

The city:

| What | How |
|---|---|
| Streets, plots and buildings by era, from a walled town to planned grids, railways, a port and a ring road | `daedala/city` (streets, parcels and building typologies); the scenes check that streets never cross, railways keep their gradients and nothing is built on a street |
| The economy, decade by decade: what the land holds decides the trades (mills on fast water, quarries on stone, brickworks on clay, steam works by the railway), sites close when their era or resource ends, jobs pull housing and shops follow footfall | `daedala/city` economy; smoke and steam by shift from `daedala/nodes/plumes` |
| Transport: junction control by era (a constable on point duty, early signals, roundabouts), car-following traffic that obeys it, horse trams to light rail, a canal with working locks, ferries | `daedala/city` junctions, traffic, transit and canals; tram wires sagging by `daedala/solvers/cables`; crowds by `daedala/solvers/crowd` |
| The great fire of about 1690 through the timber old town, the rebuilt quarter in brick, and later fires answered by each era's fire service | `daedala/solvers/urbanfire` (building to building: view factors, flames leaning with the wind, party walls, brands), `daedala/solvers/embers`, `daedala/nodes/fire`, and bells and sirens by era from `daedala/sound` |
| Buildings falling in as they burn | `fracture` and `rigid`, baked into rigid vertex animation textures by `vat`, played by `daedala/nodes/vat` |
| Ships by era, from fishing boats and cogs to steamers and container ships: in along fairways, berthing, working cargo, out again; wakes, funnel smoke and navigation lights | Hulls from their lines (`daedala/kit`), cut and rounded with `boolean` and `bevel`, far levels from `remesh`; sails from `cloth` baked by `vat`; `daedala/solvers/particles` |
| The city's walls weathered by years of rain | `facade` and `weather`, baked into tiles |

## Daedala ops and solvers

- **Ops in its scenes:** `facade`, `weather`, `fracture`, `rigid`, `vat`, `cloth`, `boolean`, `bevel`, `remesh`, `box`, `conifer`, `colonize`, `treeskeleton`, `sweep`, `needles`, `generate`, `blast`, `transform`, `merge`, `wrangle`, `assert`.
- **Live in the page:** `daedala/solvers/tectonics`, `daedala/solvers/streampower`, `daedala/solvers/climate`, `daedala/solvers/hydrology`, `daedala/solvers/ecoscatter`, `daedala/solvers/ocean`, `daedala/solvers/swe`, `daedala/solvers/urbanfire`, `daedala/solvers/embers`, `daedala/solvers/particles`, `daedala/solvers/cables`, `daedala/solvers/crowd`, `daedala/solvers/boids`, `daedala/city`, `daedala/sound`.
- **Page nodes:** `daedala/nodes/terrain`, `daedala/nodes/sky`, `daedala/nodes/forest`, `daedala/nodes/impostor`, `daedala/nodes/fire`, `daedala/nodes/plumes`, `daedala/nodes/vat`.
- **Modules:** `daedala/kit` (the ships' hulls).

## Pictures

![The walled town of 1450 on its hill among woods and fields, roads leading out of its gates and the bay beyond](../media/polis/walled-town.jpg)

The walled town in 1450.

![The great fire at night: the timber old town burning inside its walls, smoke columns leaning with the wind](../media/polis/great-fire.jpg)

The great fire of about 1690.

![The modern city at night along the bay: lit streets and buildings, piers, and a lit ship in the harbour](../media/polis/harbour-night.jpg)

The harbour at night in 2020.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
