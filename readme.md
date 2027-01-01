# Awesome Daedala [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of scenes, simulations, plugins and tools made with Daedala, the agent-first procedural and simulation engine for three.js and WebGPU.

AI agents write Daedala scenes as TypeScript graphs of ops and GPU solvers. The same scenes cook headless in Node, where they are checked and baked, and run live in the browser.

<table>
<tr>
<td width="25%" align="center"><a href="https://github.com/metavert-io/monsoon-alley"><img src="media/monsoon-alley/card.jpg" alt="A rain-soaked street at night under paper lanterns and pink and green neon signs."></a><br>Monsoon Alley</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/ledge-cove"><img src="media/ledge-cove/card.jpg" alt="A pier and its float over green water at golden hour, granite ledges to the right and gulls overhead."></a><br>Ledge Cove</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/rock-island-reef"><img src="media/rock-island-reef/card.jpg" alt="Two clownfish over the pale green tentacles of an anemone, with corals behind them."></a><br>Rock Island Reef</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/night-burn"><img src="media/night-burn/card.jpg" alt="A crown fire running up a forested slope at night, its smoke lit orange from below under a full moon."></a><br>Night Burn</td>
</tr>
<tr>
<td width="25%" align="center"><a href="https://github.com/metavert-io/daedala-garden"><img src="media/daedala-garden/card.jpg" alt="An autumn garden: a red maple over a pond with a stone lantern, a slab bridge and stepping stones."></a><br>Daedala Garden</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/polis"><img src="media/polis/card.jpg" alt="A city from the air at golden hour along a winding river that runs out to the bay."></a><br>Polis</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/clockmaker"><img src="media/clockmaker/card.jpg" alt="A lamplit workbench by a window at dusk, a half-built clock movement on it and a longcase clock beside it."></a><br>The Clockmaker's Workshop</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/icefall"><img src="media/icefall/card.jpg" alt="Looking north from high on an invented peak on a clear day: snowy slopes in front, a green valley and layered ranges beyond."></a><br>Icefall</td>
</tr>
<tr>
<td width="25%" align="center"><a href="https://github.com/metavert-io/rigmarole"><img src="media/rigmarole/card.jpg" alt="An attic workbench by a sunlit window: wooden rails and a brass wire helix, a line of dominoes up to a book, a candle, and a copper urn steaming over a teacup."></a><br>Rigmarole</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/ember-wash"><img src="media/ember-wash/card.jpg" alt="Two campers in folding chairs roasting hot dogs over a campfire at night, a lantern on the cooler between them and a dark desert range under the stars."></a><br>Ember Wash</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/wrackline"><img src="media/wrackline/card.jpg" alt="Dawn on a pocket beach: rippled pale sand down to the swash, the low sun over the sea and a dark cliffed headland on the right."></a><br>Wrackline</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/gather"><img src="media/gather/card.jpg" alt="A clear glass bowl with cobalt flecks and wound white stripes on a stone table in low sun, a net of blue light in its long shadow."></a><br>Gather</td>
</tr>
<tr>
<td width="25%" align="center"><a href="https://github.com/metavert-io/kumiko"><img src="media/kumiko/card.jpg" alt="A star of wooden lattice hanging in a dark tea room, lit from inside, its hemp-leaf pattern thrown over the walls and the table."></a><br>Kumiko</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/shatterlab"><img src="media/shatterlab/card.jpg" alt="A steel ball just through a pane of window glass in a metal frame: cracks run out from the hole to every edge and the first shards are coming loose."></a><br>Shatterlab</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/ebru"><img src="media/ebru/card.jpg" alt="A wooden tray of marbled colour seen from above, blue, black, red, ochre and white drawn into arches and wound into twelve nests."></a><br>Ebru</td>
<td width="25%" align="center"><a href="https://github.com/metavert-io/peggys-cove"><img src="media/peggys-cove/card.jpg" alt="Computer picture of granite ledges in low winter sun, a white lighthouse with a red lantern on the ridge, white water to the right."></a><br>Peggys Cove</td>
</tr>
</table>

## Contents

- [Official](#official)
- [Built-in examples](#built-in-examples)
- [Showcase](#showcase)
- [Plugins](#plugins)
- [Tools and integrations](#tools-and-integrations)
- [Learning](#learning)

## Official

- [Daedala](https://github.com/metavert-io/daedala) - Procedural 3D and physics simulation for AI agents to drive: scenes are TypeScript graphs, cooked, inspected and tested from the command line, with solvers on the GPU in Node and in the page.
- [The Daedala guide](https://github.com/metavert-io/daedala/blob/main/docs/guide.md) - From install to a first project, scenes, projects, plugins, the console and agents, each step a command to copy with the output it prints; also `daedala guide`.
- [Catalog](https://github.com/metavert-io/daedala#documentation) - Everything Daedala can do (ops, the solvers and nodes pages import, page modules, commands, plugins and presets) with how to use each from a scene, a page, the command line and MCP; `daedala catalog` and the console's Catalog page.
- [MCP server](https://github.com/metavert-io/daedala#using-daedala-from-an-agent) - Three tools over stdio from `daedala mcp` (`daedala_find`, `daedala_describe`, `daedala_run`) that give the same answers as the command line, with renders returned as images.

## Built-in examples

Each ships in the Daedala repository with its scenes, checks, bake and page. The console bakes it and builds its page the first time you open it.

- [Wind tunnel](https://github.com/metavert-io/daedala/tree/main/examples/wind) - Air at 2 m/s past a twisted, pierced sculpture: the smoke solver baked into looping velocity slices, and about 1.5 million smoke particles carried through them on the GPU every frame.
- [Growth](https://github.com/metavert-io/daedala/tree/main/examples/growth) - Gold veins routed by shortest paths from about 3,000 tips to three roots over a ceramic figure, then beads and small white blossoms; time is a slider that loops.
- [Scrubbable destruction](https://github.com/metavert-io/daedala/tree/main/examples/destruction) - A Doric porch built stone by stone with the hard-surface ops, cut into Voronoi pieces and knocked down by a boulder with the rigid solver; the page plays the collapse in the vertex shader, so time runs either way.
- [Sand figure](https://github.com/metavert-io/daedala/tree/main/examples/sand) - A seated figure of 67,786 grains lets go as a front sweeps through it, blows downwind under the MPM solver and builds itself again, drawn as about a million lit grains you can brush loose.
- [Eroded world](https://github.com/metavert-io/daedala/tree/main/examples/erosion) - An 8 km island raised by colliding plates, carved by rivers over three million years and worn by rain, with half a million raindrops running down its flow field into rivers and lakes.
- [First scenes](https://github.com/metavert-io/daedala/tree/main/examples/hello) - The starter: hills with a pond, rocks and a vine, a city block from the `facade` op, tower impostors and baked vertex animation, each shown beside the code that made it and its checks.
- [Liquid lab](https://github.com/metavert-io/daedala/tree/main/examples/liquid-lab) - Water in 3D solved live on the GPU: a dam break, jets and floating crates in a glass tank, a notch in a sea cliff and a pier's pile in swell, drawn as a surface, a mesh or particles.

## Showcase

Sample projects made with Daedala by its authors. Each links to its repository, whose README has the demo reel, pictures, what is simulated, and the ops and solvers the project uses.

- [Monsoon Alley](https://github.com/metavert-io/monsoon-alley) - A street at night in a monsoon cloudburst: the flood, the wind, 99 swinging cables, awnings and laundry, spray and a falling sign, all solved live in the page.
- [Ledge Cove](https://github.com/metavert-io/ledge-cove) - A granite cove at the turn of the tide: a pier and a float with a dinghy on its lines, tide pools that fill and drain, rockweed and spray, from calm to a gale.
- [Rock Island Reef](https://github.com/metavert-io/rock-island-reef) - A dive from limestone islands down a coral wall: reef life grown and settled without overlaps, schools of fish in a current, caustics and light lost by wavelength under water.
- [Night Burn](https://github.com/metavert-io/night-burn) - A conifer forest before, during and after a wildfire at night: lightning, fire spread, flames and smoke as a fluid, embers, an air tanker's drop and the years of regrowth.
- [Daedala Garden](https://github.com/metavert-io/daedala-garden) - A Japanese garden whose stones, plants, textures and models all come from Daedala graphs, with the stream, the waterfall, the ripples and a wading heron running live.
- [Polis](https://github.com/metavert-io/polis) - A world and city simulation, not a game: deep time shapes a region, then a town grows into a city over about 900 years, with its economy, transport, a great fire, ships and night.
- [The Clockmaker's Workshop](https://github.com/metavert-io/clockmaker) - A clockmaker's bench at evening, every wheel, plate and case board made with the hard-surface ops; the pendulum, the escapement and the gear train run live.
- [Icefall](https://github.com/metavert-io/icefall) - A climb up an invented peak and its glacier: crevasses and a long snowbridge, an icefall of seracs, a craggy headwall with water ice, cornices built by the wind, and fixed ropes where a climber would clip in, with snow and wind that follow the weather you set.
- [Rigmarole](https://github.com/metavert-io/rigmarole) - A chain-reaction machine of twenty-six stages on an attic bench that makes a cup of tea at dawn, simulated in one run of the machine op: rigid bodies, ropes, gears, fuses and bellows, with cloth, water and sand coupled, every part colliding as it is drawn.
- [Ember Wash](https://github.com/metavert-io/ember-wash) - A desert campfire built from kindling at dusk: two campers build and tend the fire stick by stick while a dog waits for the hot dogs, the fire burning through fuel, air and heat piece by piece, under an invented desert's ranges and the Milky Way.
- [Wrackline](https://github.com/metavert-io/wrackline) - A pocket beach the morning after a storm, on surf solvers ported from Swash: the swell breaking over the bar and on the shore, run-up and backwash over sand that wets and dries, swash marks and foam lines, and a driftwood log and a float carried up the beach as the tide rises.
- [Gather](https://github.com/metavert-io/gather) - A glass bowl made from the furnace to the morning sun: hot glass solved as a stiffening liquid, twisted, blown and spun open, with light traced through its walls, and a turn at the pipe to make your own.
- [Kumiko](https://github.com/metavert-io/kumiko) - Lanterns and a screen of Japanese wooden lattice in a tea room, their light traced live through every strip by the lattice solver: a star, a drum, a vase, a tower, twenty hinged panels that fold shut, and how a panel is made.
- [Shatterlab](https://github.com/metavert-io/shatterlab) - A materials lab where an air cannon fires one steel ball through glass, porcelain, ice and wood, with metal, clay, concrete and brick beside them: crack networks, solids that split along their grain, mortar that gives before the bricks, metal that folds, checked against published measurements, and a live shot of your own.
- [Ebru](https://github.com/metavert-io/ebru) - Turkish marbling on a bath of thickened water, on the marbling solver: colours that push each other aside as crowded films do, drawn with a needle or a comb and lifted off on paper, with six traditional patterns to watch and a bath to make your own.
- [Peggys Cove](https://github.com/metavert-io/peggys-cove) - A 3D simulation modeled after Peggys Cove, Nova Scotia: the granite below the lighthouse to walk on, rebuilt from public map and survey data and photographs of one December morning, with the surf solved live on the surveyed sea bed, from calm to storm and from clear sky to rain.

## Plugins

Plugins add ops, solvers, page nodes, commands and presets. A plugin is listed here when it loads with `daedala plugin add <source>` and passes its own checks; see [Contributing](#contributing).

- [contours](https://github.com/metavert-io/daedala/tree/main/examples/plugins/contours) - Example plugin made with `daedala plugin new`: an op that steps heights into terraces and a page node that draws contour lines, with a preset, check scenes and a unit test.

## Tools and integrations

- [Claude Code](https://github.com/metavert-io/daedala/tree/main/skill/daedala) - Add the server with `claude mcp add daedala -- daedala mcp` and install the Daedala skill (`daedala skill` says where it is), which teaches agents to find and read ops, keep checks in the scene and look at renders.
- [Other MCP clients](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#9-agents-mcp-and-the-skill) - Any client that reads an `mcpServers` file runs `daedala mcp` the same way; each run is logged with the client's name, so the console shows which agent did what.
- [Vite plugin](https://github.com/metavert-io/daedala/blob/main/src/plugins/vite.js) - `daedala/vite` resolves a page's `daedala:<plugin>/solvers` and `daedala:<plugin>/nodes` imports, lets the dev server read plugin folders and keeps one copy of three.js.
- [Console](https://github.com/metavert-io/daedala#the-console) - A local web app (`daedala console`) for your projects: graphs with every node's state, live activity by agent, checks, params, cache, profiling, plugins and each project's page.

## Learning

- [The first project](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#3-the-first-project) - Make a project with `daedala init`: a first scene with two checks, how to run them and how to give the project a thumbnail.
- [Scenes and graphs](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#4-scenes-and-graphs) - How a graph is written, and how to find an op and read its settings before using it.
- [Cook, render, inspect, test](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#5-cook-render-inspect-test) - Look at any node's result as numbers and as a picture, and run a scene's checks, from the command line.
- [Projects, bakes and params](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#6-projects) - The `daedala.json` manifest, bakes, the run log, history and params people can turn without editing a scene.
- [Writing a plugin](https://github.com/metavert-io/daedala/blob/main/docs/reference.md#writing-a-plugin) - `daedala plugin new <name>` scaffolds an op, a page node, a check scene, a unit test and a README; names, presets, commands and caching explained.
- [Writing an op](https://github.com/metavert-io/daedala/blob/main/examples/plugins/contours/ops/terrace.js) - A small op to copy: name, version, category, summary, inputs, typed settings, an example, pitfalls and `cook`, the same shape as the ops in `src/ops`.
- [Tested physics](https://github.com/metavert-io/daedala/blob/main/docs/reference.md#tested-physics) - What each solver is checked against, from Ritter's dam break and the catenary to flame heights and fire spread rates.
- [Troubleshooting](https://github.com/metavert-io/daedala/blob/main/docs/guide.md#10-troubleshooting) - What common errors mean and what to run next; every error carries a code, a message and usually a hint.

## Contributing

Contributions welcome. Read the [contribution guidelines](contributing.md) first.
