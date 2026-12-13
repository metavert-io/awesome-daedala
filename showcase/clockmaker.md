# The Clockmaker's Workshop

![A lamplit workbench by a window at dusk, a half-built clock movement on it, and a longcase clock standing beside it](../media/clockmaker/workshop.jpg)

A clockmaker's bench at evening, made with [Daedala](https://github.com/metavert-io/daedala) and shown live in three.js WebGPU: a longcase clock, and on the bench a movement half-assembled in its cradle, loose wheels, files, screwdrivers, an eyeglass, tweezers, a bench vice holding a turns lathe, a leather mat, drawings with the gear calculations and an oil lamp, with the dusk through the window. Every model, texture and sound is made by Daedala. It is the demonstration of Daedala's hard-surface ops: `boolean`, `bevel`, `uv` and `remesh`.

The pendulum, the anchor escapement and the gear train run live: the clock beats seconds, its hands show the real time and keep it, and it strikes the hour. You can open an exploded view (the hood slides off, then every part moves out along its arbor), lift a part out to read its card (teeth, module, pinion, turns an hour), wind the clock, run a time-lapse, walk round the room, or take the tour.

## What is simulated, and what is made

Made in the bake:

| What | How |
|---|---|
| Wheels and pinions: blanks cut by cycloidal cutters, crossed out to four or six spokes; each arbor one solid of its turned arbor, pinion and wheel; every convex edge rounded | `clockwork:shapes` cutters with `boolean`, `bevel` (0.08 to 0.25 mm), `uv` for the lapping and turning marks, `occlusion` |
| Plates, pillars, cocks and the cradle, drilled for every pivot and pillar, oil sinks countersunk; blued screws with their slots cut | `boolean`; an isotropic `remesh` before the `bevel` |
| The recoil escapement of 30 teeth, the anchor and crutch; the pendulum's bob a cast lens with a beaded rim | Turned solids joined by a voxel `remesh`, evened by an isotropic `remesh`, a casting's grain along the normals |
| The going train's numbers: every arbor's turns an hour, the beats an hour, the hour hand's ratio, how long a fall of the weight lasts | `clockwork:train`, from the teeth |
| The strike: a great wheel of 78, a pin wheel of eight pins, the fly, the hammer, a hemispherical bell | The same cutters (`clockwork:shapes`) and hard-surface ops |
| The dial: a break-arch brass plate, an enamel chapter ring with its numerals and the maker's name, four cast spandrels, pierced blued hands | `boolean`, `remesh`; the lettering drawn through the unwrap by `clockwork:paint` |
| The case: figured mahogany boards and mitred mouldings, stringing and crossbanding, a pierced fret, carved rosettes, gilded finials, the lenticle and a glazed hood door | The case builder's ops, wood grain through `uv` (`clockwork:grainframe`), `boolean`, `remesh` |
| The bench and tools: a cast-iron vice, the turns lathe, files with their teeth, screwdrivers, an eyeglass, tweezers | The tools builder's ops, `remesh` fillets machined by `boolean` |
| The room, the mat, the papers and the lamp; the drawings in a stroke font of the project's own | The room builder, `clockwork:paint` |

Live in the page:

| What | How |
|---|---|
| A physical pendulum on the full nonlinear equation, driven by a recoil anchor: the wheel pushed back as the pendulum swings out, the impulse as it swings back, the drop to the next tooth | The project's escapement solver (`daedala:clockwork/solvers/escapement`), the same code the checks run |
| The train and the hands, every wheel turning at its tooth ratio from the escape wheel | The page, from the escapement's angle |
| The tick of each tooth locking on a pallet; the bell's partials | `daedala/sound` (`clockTick`, `bellStrike`), heard from where you stand |
| Loose parts settling on the mat; a part lifted out and dropped, or knocked | `daedala/solvers/rigid` |
| The tour; walking round the room | `daedala/solvers/path`, `daedala/walk` |
| Wood grain board by board | `daedala/nodes/wood` |

The checks (`npm test`) swing the pendulum free at 20 and 45 degrees against the large-amplitude series, hold the running clock to it within 0.5 %, and check beating seconds, the drop and recoil, the train's ratios and an eight-day run, along with closed castings, clean unwraps and the paint covering the enamel.

## Daedala ops and solvers

- **Core ops in its scenes:** `boolean`, `bevel`, `remesh`, `uv`, `occlusion`, `export`, `generate`, `box`, `heightfield`, `fieldwrangle`, `transform`, `blast`, `merge`, `normal`, `wrangle`, `assert`.
- **Its own plugin, `clockwork`** (in the project's `plugins/` folder): `clockwork:shapes`, `clockwork:train`, `clockwork:escapement`, `clockwork:grainframe`, `clockwork:paint`, the case builder's `case_extrude`, `case_lathe`, `case_moulding`, `case_seams`, `case_inherit`, `case_name` and `case_vn`, and the tools builder's `toolframe`, `toolstamp`, `toolwear` and `toolpack`; and the escapement solver.
- **Live in the page:** `daedala:clockwork/solvers/escapement`, `daedala/solvers/rigid`, `daedala/solvers/path`, `daedala/walk`, `daedala/sound`.
- **Page nodes:** `daedala/nodes/wood`.

## Pictures

![The break-arch dial of the longcase clock: Roman numerals on an enamel chapter ring, a seconds ring, blued hands and cast spandrels in the corners](../media/clockmaker/dial.jpg)

The dial, its numerals painted through the unwrap.

![A cast-iron bench vice holding a turns lathe, with screwdrivers, screws and loose wheels on the bench behind](../media/clockmaker/vice.jpg)

The vice and the turns lathe.

![Drawings of the gear train on the bench, with dividers and a page of handwritten calculations](../media/clockmaker/calculations.jpg)

The drawings and the gear calculations.

---

Made with Daedala by its authors. [Back to Awesome Daedala](../readme.md)
