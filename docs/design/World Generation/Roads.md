---
status: in progress
---

# Roads

Roads between settlements: where they run, how they meet the ground, and how they get past hills, valleys, water and mountains. This is the road half of [Networks](Features%20and%20Structures.md#networks), built on the structures layer that already places towns, villages and hamlets ([Settlements](../People/Settlements.md)). The data format is in [Generation Data Format](Generation%20Data%20Format.md#roads).

# Goals

- **Every settlement is reachable.** Towns join their neighboring towns; villages join the nearest towns and villages; hamlets join the nearest village or town. A settlement is cut off only where the terrain leaves no way: across the sea, or a range with no pass.
- **Usable by carts.** A road never climbs faster than its kind's greatest grade. Steep ground is crossed by switchbacks, cuttings or tunnels, valleys by embankments or bridges, and rivers by bridges or fords.
- **It looks built.** The bed is level across and smooth along. Cuttings and embankments slope like earth does, bridges stand on piers, and trees and grass grow on the new slopes.
- **Pure and lazy.** Which roads exist, where they run and what they build depend only on the seed and the data. Each road is worked out the first time a chunk near it needs it, and kept.
- **No chunk waits for a road.** Routing a long road takes seconds to a minute, so the server sends a chunk without its roads and lays them once they are routed ([Chunks Before Their Roads](#chunks-before-their-roads)).
- **Data driven.** The kinds of road, what they join, their blocks, widths and grades, and their bridges are data. Code only knows how to route and lay a road.

# What Joins What

A world type names a **road network**. Its kinds of road are listed in order, and each names:

- **The sites it joins:** structure sets, such as `lotomation:towns`.
- **How it links them:**
  - `neighbors` joins every pair of sites that no third site lies between (a relative neighborhood graph), up to `max_length`.
  - `nearest` joins each site of the first sets to the nearest site of `to`.
- **What it is:** width, surface block and edge block, greatest grade, and its bridge and ford rules.

| Kind | Joins | Link | Width | Surface | Greatest grade | Longest |
|---|---|---|---|---|---|---|
| Road | towns to towns | neighbors | 5 | `gravel`, `cobblestone` edges | 1 in 12 | 12 km |
| Track | villages to villages and towns | neighbors | 3 | `dirt_path` | 1 in 8 | 5 km |
| Path | hamlets to the nearest village or town | nearest | 2 | `dirt_path` | 1 in 6 | 2.5 km |

A pair already joined by an earlier kind isn't joined again: a track never doubles a road.

**A site is a settlement's placement.** Whether a cell holds a town depends on fitting it to the ground, so the network asks the structures layer for each site's placement and uses only the ones that fit.
- Placements are cached, and the cells near a road's ends are laid out anyway once anyone goes there.
- The first chunk near a road pays to fit both ends and the sites that could lie between them: a few towns' worth, once per world session.

**Where a road ends at a settlement:** the end of its lanes nearest the other site. Inside a settlement, its lanes and streets are the way through. A road that passes through a settlement on the way follows its lanes where they go the same way.

**Settlement sets come first.** Roads read settlement placements, so a set that is a network's site can't keep out of anything placed later, and every set that isn't a site keeps out of roads, the way later sets keep out of earlier ones today. The compiler refuses a world type whose site sets don't all come before the rest.

# Routes

## The coarse route

Each road is found once, by an A* search over a grid of 16 m steps, or 32 m for roads longer than 3 km. The search is limited to a corridor around the box of its ends, widened by a quarter of the road's length and at least 384 m. The search leans toward the goal (a weighted A*), which finds the same routes in this terrain while looking at far fewer points.

**Heights come from the terrain functions, not chunks.** For each grid point, a probe finds the top of the ground by evaluating the terrain density down the column. It asks the density's bounds whether a stretch of the column is certainly air, starting with 1024 blocks and halving down to 32, so the open sky over a 3000 m ceiling costs a handful of questions. Noise that varies only across x and z has one value down a column, and a warp moves a column by its push rather than widening it, so bounds over a column are tight. The probe steps down what is left 8 blocks at a time, the terrain lattice's own spacing, then bisects to the block, and asks the fluids whether the top is under water. Its answer is what looking at every lattice position from the top would give: the bounds only skip work. This is the coarse answer: close to the generated ground, at a tiny fraction of the cost of generating chunks.

**Settlements are fitted per column.** Fitting a settlement at a road's end looks at the ground under each house, which the structures layer works out a block at a time from the terrain lattice, the overlays and the fluids, bit for bit what a chunk there would hold, instead of generating whole chunks.

**The cost of each step:**
- **Length:** the step's length.
- **Climbing:** past the kind's greatest grade, the length switchbacks need to climb it (the rise divided by the grade), plus a turning cost per leg.
- **Earthworks:** how far the ground at the step's middle stands above or below its ends, so the route skirts a hump or hollow where going around is cheaper.
- **Water:** a ford costs a few times the step; a bridge costs more, and only where dry ground lies on both sides within the kind's longest bridge. Other water is impassable, so the open sea is.
- **Settlements:** steps on the houses of the road's two settlements are impassable, except near the road's ends. A road crossing another settlement on the way isn't laid inside its pieces.

A road ends at the end of its settlement's widest street nearest the other end, or at the settlement's middle if it has no streets.

A road whose ends the search can't join within its corridor isn't built. The network records why, for the command line tools.

**A goal cut off nearby is found first.** Before the search, the router looks backward from the goal over the same steps the search takes forward, for up to 512 points. If every way to the goal runs out within them, as for a goal on a small island or in a pit, the road isn't built, without the search running out of corridor first, which can take a minute. A barrier farther from both ends, such as a long ridge with no pass, is still only found by the search.

## The bed

Once per road, the coarse route is refined into the bed:

1. **Switchbacks:** where a stretch of the smoothed route is steeper than the grade allows, it is replaced by legs across the slope at the greatest grade, joined by turns wide enough for a cart.
2. **A smooth line.** A spline through the points, sampled every block.
3. **The ground under it,** from the same probe. Over water the ground is taken as a few blocks above the surface, so a bridge deck clears it.
4. **The bed's height:** the ground, smoothed along the road and blended into the streets' heights at each end, then held to the greatest grade by a pass forward and a pass back, averaged so cuts and fills balance. Where the ground falls away the bed rides above it, and where it rises the bed cuts in.

The bed's blocks are worked out per stretch of 64 blocks when a chunk first reaches it, and cached.

## Earthworks

The bed is level across. Under and beside it:

- **Fill** under the bed down to the ground, with the kind's fill block, and the sides sloping down one block out for every block down, topped like the ground around them.
- **Cuttings** above the bed are cleared to air for the road's headroom, with the sides sloping back the same way.
- **Past a fill of 12 blocks,** the road becomes a bridge, if its kind has one. **Cuts** go as deep as 24 blocks; past that the planned tunnels take over.
- **Structure pieces win:** a column inside any piece's bounds is left to the piece, and roads are laid before structures.

The road's footprint is its bed, split into boxes along it. Trees and tufts keep off the bed but grow on the slopes, since the slopes are ground like any other.

## Crossing water

- **A ford** where the water is at most a block deep and the road is at most 3 blocks wide: the bed runs through the water on the surface block.
- **A bridge** otherwise: a deck at the bed's height, at least 3 blocks above the water so a boat passes, on piers every 10 blocks down to the ground, with railings along both edges and ramps at each end held to the grade. A bridge's look is data: deck, pier and railing blocks per kind. A kind without a bridge goes around water.
- **The sea** is never crossed, since the search only bridges water with dry ground in reach on both sides. Ferries and causeways belong to later work.

## Tunnels

Planned. A lined passage through a ridge, cut by the search where climbing over costs more than going through: the bed's width, 4 blocks high, with stone walls and lanterns every 16 blocks. Its portals are cuttings.

# Mountains, Canyons and the Sea

The [Landforms and Biomes](Landforms%20and%20Biomes.md#roads-and-settlements) plan adds terrain that roads must respect:

- **Great ranges:** the search crosses at a pass, by switchbacks up to the saddle or a tunnel under it. A range with no pass inside the corridor leaves the two sides unjoined. The corridor never widens past its limit, so a range costs a road, not a search across the continent.
- **Canyons and rivers:** a bridge where the gap fits the kind's longest bridge, otherwise the route goes around within its corridor or isn't built.
- **Calderas and mesa cliffs:** their faces are too steep for switchbacks to cost less than going around, so roads skirt them.
- **Floating islands:** the probe looks down from the top of the structure sets' height range, so it never stands a road on one.

# Cost

- **Sites:** the placements of the site cells in a road's corridor, cached like any placement.
- **Coarse routes:** one A* inside the corridor, each point probed once. Cached per road. With the current terrain an 8 km road takes 20 to 30 s, a 3 km track 5 to 10 s and most paths under 5 s, counting the settlements fitted at its ends. A road over 10 km whose ends no way joins takes about a minute, since the search looks at the whole corridor it can reach.
- **Which roads reach a square:** pairs of cells whose roads could reach it are found from the cells' bounds first, so settlements far from the square are only fitted when a road from them might pass it.
- **Beds and earthworks:** worked out per stretch of a few chunks when a chunk reaches it, as village lanes are.
- **Measure** with `worldgen roads` from the command line: every road in an area, its kind, length, steepest grade, bridges and tunnels, or why it wasn't built.

# Chunks Before Their Roads

Generating a chunk with its roads waits for every road that could reach it, and for trees, every road near enough that a tree growing into the chunk keeps out of its footprint. So the server never makes a chunk wait:

- **Roads ready:** if the roads that can reach the chunk are routed already, it is generated with them, as always.
- **Roads not ready:** the chunk is generated without its roads, and without their footprints, so trees may stand where a road will go, and sent at once. Its roads are routed in the background on low-priority threads, each road square once however many chunks ask.
- **Laying them:** once routed, the chunk is generated again with its roads, and every block that differs is changed, where the loaded chunk still holds what it had without them. What a player built or broke first stays. A chunk nobody changed then matches the seed exactly, so it still isn't saved.
- **Saved before its roads:** a changed chunk saved while waiting is listed in the world's file (`roadsPending`, see [Save File Format](../User%20Data/Save%20File%20Format.md#worldkvt)), and gets its roads the same way when it is next loaded.
- **Tools and tests** generate chunks with their roads, waiting as long as routing takes.

# Checking

- **Tests** with fixture data (`TestRoads`): neighbors are joined and only they; paths go to the nearest site; beds keep their grade; the road's blocks are laid under the bed; the same seed gives the same roads in any chunk order and on any threads; a chunk generated without its roads routes nothing, and once they are prepared comes out the same; a goal walled in close is given up quickly.
- **The probe** (`TestStructureHeights`) finds the same ground as looking at every lattice position, and bounds over a column hold every value down it (`TestDensity`).
- **The server** (`TestServerWorld`, `TestWorldSaving`): a chunk comes without its roads and gets them, keeping a block changed first; a chunk saved before its roads gets them when loaded again.
- **Still to test:** a lake bridged and a puddle forded, a too-steep ridge getting switchbacks, and the sea leaving two sites unjoined, each with a fixture terrain built for it.
- **`worldgen roads`** in the seed 1 world for lengths, grades and failures.
- **The check script** `checks/roads.iks` with pictures: a road leaving a town, a bridge, a track and a cutting. Embankments and switchbacks still want pictures.

# Order of Work

Steps 1 to 5 are built.

1. **The network:** road kind data, sites from placements, the links, and `worldgen roads`.
2. **Coarse routes:** the height probe and the A* with length, climbing and water costs.
3. **The bed on the ground:** the spline, a smoothed bed with small cuts and fills, the road's blocks and its footprint. Roads join settlements' streets. The first check script.
4. **Grades and earthworks:** the bed held to the grade, switchbacks, cuttings and embankments with sloped sides.
5. **Water:** fords and bridges.
6. **Tunnels,** for the cuttings deeper than 24 blocks that roads through hills still make.
7. **Other structures keep out of roads,** and the order rule for site sets.
8. **Road stops:** inns and waystations along roads ([Spacing](../People/Settlements.md#spacing)). The towns' back lanes, which join the roads, are planned with the towns.

# Open Questions

- **Highways between cities** come with cities: wider, paved, gentler grades and longer bridges.
- **Ferries and causeways** across sea gaps, once islands exist.
- **Signposts at junctions,** naming where each road goes, would help players and are cheap once the network knows its ends.
