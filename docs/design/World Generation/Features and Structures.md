---
status: decided
---

# Features and Structures

Everything world generation places on top of the shaped terrain: single plants, trees, villages, cities and the roads between them, and the final pass that adds snow. Companion to [Cubic Chunk Generation](Cubic%20Chunk%20Generation.md), whose principles still hold: every chunk generates on its own, in any order and on any thread, and never reads blocks another chunk generated. Data formats are in [Generation Data Format](Generation%20Data%20Format.md).

# Goals

- **Any size.** A grass tuft, a 40 m tree, a 2 km city and a highway between cities 10 km apart all work, and any of them can cut across chunk borders wherever they happen to fall.
- **Natural-looking.** Forests are spaced like real forests, not on a grid; structures fit the ground they stand on.
- **Pure.** What generates at a position depends only on the seed, the data and the position. Chunks never wait for each other, and a chunk nobody changed can always be generated again.

# Instances Over Cells

One mechanism places everything bigger than a block.

1. **Candidates come from cells.** Each placement layer divides space into cells of its own size: a few meters for bushes, tens of meters for trees, kilometers for city sites. A cell's candidates come from `hash(seed, layer, cell)`, so any thread can work them out for any cell without generating anything.
2. **A candidate becomes an instance** once it finds an anchor (floor, ceiling, wall, inside solid, open air) by evaluating the terrain functions at a few points, and passes its conditions. An instance is an id, an origin, a seed and a bounding box.
3. **The layout is computed lazily and cached.** An instance's layout is what it builds: its blocks, sorted by chunk, and its terrain edits (see [Terrain Edits](#terrain-edits)). It is computed the first time a chunk needs it and kept in a cache shared by the generator's threads, so every later chunk it touches costs only a lookup.
4. **A chunk stamps its own part.** It finds every instance whose bounding box reaches it and writes only its own share of each layout.

Each layer declares a maximum extent, which decides how many neighboring cells a chunk checks. Candidates are cheap, so large extents are fine; layouts are the expensive part, and each is made once.

**Big layouts expand in levels.** A layout can be a tree of parts, each with its own bounding box: a city's plan holds districts, a district holds blocks and plots, a plot holds a building. A part is expanded only when a chunk it reaches is generated, so a 2 km city costs little until someone is inside it.

**Single blocks** are the smallest case: the cell is one block and the layout is the block itself, so nothing is cached. See [Small Features](#small-features).

# Layers

Layers run in a fixed order. Each one sees the terrain as edited by the layers above it, and avoids their footprints.

1. **Networks:** settlement sites, cities, and the roads and highways between them.
2. **Structures:** villages, ruins, towers.
3. **Large features:** trees, boulders, spikes.
4. **Small features:** plants and other single blocks.
5. **Final pass:** snow and ice, on the chunk's finished blocks.

## Footprints

A layer never reads another layer's blocks, but it can ask about the instances of the layers above it, since those are pure too. Each instance has a **footprint**: a coarse mask of where it stands, much cheaper than its blocks.

- **A structure's footprint is a box:** every block it changes, foundation and carving included, widened by its `clearance` across and above, and one block below.
- **Trees keep out:** a tree candidate whose crown could reach a footprint is dropped, so no oak grows through a house, and no tree block is written inside one.
- **Small features skip footprints,** so no tuft grows on a cabin's floor or on the foundation it added.
- **A village's footprint is its parts:** each piece's box and each stretch of lane, so trees grow between its houses. Later, a part can say it keeps the ground clear (roads, floors, the ground under a trunk).

## Terrain Edits

Structures and roads change the ground: foundations, carving, flattening, paving, road cuttings and embankments.

- **A structure's edits are blocks in its own layout,** inside its footprint: a foundation filled down to the ground and the ground cleared above it ([Structures](#structures)). Since the layers after it keep out of its footprint, none of them needs to know the ground changed, and every chunk stays pure.
- **Roads need edit volumes** (terraces, prisms along a route) that later layers read: a road's cuttings and embankments run for kilometers, and trees and tufts should grow on their new slopes rather than keep away from them. Each layer then sees the base terrain plus every edit from the layers above it that covers the point, which is still a pure function.

# Small Features

Single blocks, such as grass tufts and flowers, use the `each_floor` placement: every air cell with solid ground under it (as the edited terrain and block rules say) rolls once against a chance, by `hash(seed, feature, x, y, z)`. That gives the same density on every surface, including cave floors, cliff ledges and floating islands, at any height and whatever the chunk borders. A noise condition makes patches and meadows.

The chunk already knows which cells are solid, one block past its own edges included, so this costs no extra terrain work. It only fits features that stay inside their own cell; anything taller or wider is an instance.

# Forests

- **Spacing without a grid.** Each cell holds a few candidates, each standing on the first floor below it in its cell, and they are thinned so none is within the spacing of a stronger one (by hash). One pass that drops every candidate with any stronger one near also drops those whose only rival was dropped itself, which leaves forests about three times too sparse, so thinning takes three passes: drop any with a stronger candidate near; bring back those with no stronger first-pass survivor near; drop any with a stronger second-pass survivor near, which keeps the spacing. Each pass reads only neighboring cells' previous pass, so every chunk agrees. This gives the even-but-random spacing of a real forest.
- **The ground they stand on** is the terrain as block rules leave it, read from chunks generated to that stage and cached, so a tree's anchor and soil are exactly what its chunk generates.
- **Density varies** with noise or parameters: dense groves, glades, scattered trees at a forest's edge.
- **Species are data.** A species names a shape type from code (for example `broadleaf`, grown by space colonization, `conifer` or `palm`) and ranges for its parameters: height, trunk taper, branch angles, crown shape, leaf density, roots. Each tree draws its values from those ranges, seeded by its id and location, so no two oaks match.
- **Spacing comes from the species**, such as trunk distance and crown radius. Trunks keep apart; crowns may overlap, as they do in real forests. Trees have no size limit beyond their layer's extent.
- **Composite layouts:** a tree's own layout can hold what grows on or under it, such as vines, roots and undergrowth, since nothing can react to another feature's blocks.

# Structures

A **structure set** places structures over a grid of cells, at most one in each; a **structure** says what it builds and the ground it needs. Data formats are in [Generation Data Format](Generation%20Data%20Format.md#structures).

1. **Each cell rolls** whether it tries (`chance`), which structure (by weight), a random quarter turn, and where it starts, all from `hash(seed, set, cell)`. It starts at least `separation` in from the cell's east and south edges, so structures in neighboring cells never touch.
2. **Its anchor** is the top of the ground in its middle column: looking down from the top of the set's `y_range`, the first open position with solid ground under it. The anchor must be in one of the set's biomes, with `min_air` open blocks above it, and not under water.
3. **Every column of its footprint finds its own ground** within `max_step` of the anchor's height. Water, or ground outside that range, rejects it.
4. **Adaptation within a budget:** where a column's ground is below the template's bottom, the foundation fills down to it, at most `max_depth`; where it is higher, the ground is cleared above the template, at most `max_height`. Over its `cut` or `fill` budget, the candidate is rejected, which is still deterministic.
5. **Its layout** is the foundation, the template and the cleared ground, sorted by chunk and cached. It is stamped over whatever the terrain and block rules put there: a template cell of air clears the ground, and a space keeps it.

- **Blocks turn with the template:** a quarter turn turns `facing`, the sides a fence joins and a horizontal `axis`, so stairs, beds, doors and logs face the right way.
- **Buildings are put together, not drawn:** a structure of type `building` rolls its size, splits its storeys into rooms with `BoxSubdivision`, joins them with doorways and a ladder, and furnishes them from small templates, all from its own seed. Its size is rolled when the cell is placed, which is cheap; the blocks are put together only when a chunk it reaches is stamped. The furniture's anchors, such as where people sleep, become the building's ([Buildings](Generation%20Data%20Format.md#buildings)).
- **Groups place several structures together:** a middle piece, and others in a ring around it, each turned to face the middle and fitted to its own ground within a step of the middle's height, with paths laid from their doors to it. A hamlet is a group ([Groups](Generation%20Data%20Format.md#groups)).
- **Villages are laid out along lanes:** a middle piece on a green with public places around it, lanes walked out over the ground from it with side lanes off them, going around water, steep rises and each other, and houses lining both sides of every lane facing it, each fitted to its own ground, with fields and barns at the lanes' far ends. A village tries a few sites in its cell and keeps the first that fits ([Villages](Generation%20Data%20Format.md#villages)).
- **Towns are villages with a square, streets and a core:** the green is paved flat, with steps up or down to the ground around it; main streets are wider and of another block than side lanes; and houses near the middle are other houses, such as stone ones in rows wall to wall ([Towns](Generation%20Data%20Format.md#towns)). Buildings say how many households live in them, as a whole and per storey.
- **Earlier sets keep their places:** sets are placed by `priority`, low first, then by ID, and a structure that would overlap one an earlier set placed gives way. Its cell reads the earlier set's cells, which never read a later set's, so the order of chunks still doesn't matter.
- **Each rejected cell says why** (no roll, biome, ground too steep, under water, over budget, too near an earlier set's structure, too few pieces of a group fit, too few houses or no lane in a village), which the [command line tools](Generation%20Debug%20Tooling.md#2-cli-tools) print.
- **Still to come:**
  - Terrain requirements that pick ground: a slope range or height span, so a mountainside village requires steep ground and a farmstead flat ground.
  - Paths that follow the ground's steps with stairs or slabs, and bend around what is in their way instead of stopping at it.
- Placement over cells, loot and templates stay as in [Generation Data Format](Generation%20Data%20Format.md#structures).

# Networks

For huge cities and long roads or highways between them. Everything is coarse first and refined only near the chunks that need it. The roads between settlements are planned in detail in [Roads](Roads.md).

- **Sites:** settlement candidates on very coarse grids, one per kind (city, town, village), each with cells about its spacing ([Spacing](../People/Settlements.md#spacing)), scored from coarse samples of the terrain and parameters and thinned by spacing like forests, larger kinds first. A site's score decides whether it is used.
- **The road graph** follows a local rule, such as a relative neighborhood graph limited to a maximum road length: whether two sites connect depends only on the sites near them. A chunk finds every road that might cross it by listing the sites within that length.
- **Routes:** each road gets a coarse path search along a corridor (about 32 m steps), costed by slope, water, and how much it must cut and fill. Routes are cached per road. Near a chunk, a route is refined into a spline with a smoothed gradient and its earthworks. Past a cut or fill threshold, it becomes a bridge or a tunnel.
- **Roads must be usable on foot, by cart and by vehicle,** so a route never climbs or falls faster than its kind's greatest grade (a highway's gentler than a lane's), whatever the ground does:
  - **Up and over:** on a slope steeper than that, the route zigzags in switchbacks across the face, each leg at the greatest grade, with turns wide enough for a cart.
  - **Through:** a ridge that would take too many switchbacks is cut through, a cutting while the cut is shallow and a tunnel past that, lined and lit.
  - **Around:** a hill or lake that costs less to skirt than to cross is skirted, the search weighing the extra length against climbing and earthworks.
  - **Across:** a valley is crossed on an embankment where the fill is shallow and on a bridge past that; a river or lake on a bridge high enough to pass under, or at a ford where the water is shallow and the road minor.
  - **Its earthworks are edits** ([Terrain Edits](#terrain-edits)): the road's bed is level across, cuttings slope back and embankments slope down at the ground's angle of repose, and later layers grow on those new slopes.
  - **Village lanes** today stop or turn aside at water and steep ground; once roads have earthworks, lanes use the same steps, slabs and bridges at a lane's scale.
- **Cities expand in levels:** the city plan (outline, main roads, districts, the gates highways arrive at) is cached, and districts, plots and buildings expand only when a chunk reaches them.
- **Blocks, plots and rooms share one splitter.** `BoxSubdivision` splits a box recursively from a seed, deciding each split from a hash of the box's own corners, so any part can be found from its root without expanding its neighbors. The `subdivision` noise (endless halls, libraries, building interiors) is built on it. Its doorways and corridors connect every room, which also suits streets between city blocks. City districts can split into blocks and blocks into plots the same way, with their own sizes and axis weights.
- **Lower tiers** use the same machinery: village lanes join the nearest road, and paths run between villages.

# Final Pass: Snow and Ice

Runs after every layer has stamped the chunk, so it knows the chunk's finished blocks, leaves and roofs included.

- **Where snow lies:** on the top of a solid block or leaves where it is cold enough and open to the sky. It goes in the cell above as a snow fill (see [Snow](../Simulation/Snow.md)), up to the natural depth.
- **Cold enough** is a climate condition, mostly the `temperature` parameter. Snowlines on mountains come from data, by folding height into temperature with a `y_gradient`.
- **Open to the sky** (`sky_open`) is the bounded, deterministic check from [Sky Light](Cubic%20Chunk%20Generation.md#sky-light), scanning straight up: the chunk's own blocks, then the edited terrain through the generator's interval bounds, plus the cached layouts covering that column, so a canopy 20 blocks up shelters the ground. Combined with `enclosure`, so a huge cave doesn't count as sky. Block rules can use the same condition.
- **Water** open to the sky in the cold freezes to ice. Grass under snow can become a snowy variant through block rules.
- The rules are cover rules in data, in the style of block rules, per biome or world type.

# Order of Work

1. **The final pass:** snow and ice with `sky_open`, once the fill channel exists.
2. **Networks:** sites, roads and cities that expand in levels.
3. **Worldgen Lab:** show instances, footprints and edits, with a switch for each layer and placed feature, as each step lands.

# Open Questions

- **The layout cache:** its size and what it evicts, since cities are big even when they expand lazily.
- **Saving layouts:** should costly results, such as road routes, be saved with the world instead of computed again?
- **Chunks players changed:** a road planned through chunks a player already built in still generates in the chunks around them, so it may end at the player's chunks.
- **Stages within a layer:** whether features need named stages (such as `ground`, `vegetation`, `decoration`) besides priority.
- **Taller single plants:** two-block grass needs `each_floor` to see the top of the chunk below, a thin slab of extra terrain work.
- **Branches thinner than a block** may want their own models; logs need an axis block state.
- **More tree shapes:** `conifer` and `palm`, and trunk taper, branch angles and roots for `broadleaf`.
