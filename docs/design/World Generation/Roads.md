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

**Roads keep out of structures,** not the other way round. Every structure's pieces, its own two settlements' houses among them, stand where they would without roads, and a road goes around them. A structure that gave way to roads would hang on routing: a chunk sent before its roads would show a cabin that vanishes once they arrive. So placements never depend on roads, and sets can come in any order.
- **The search** keeps each move's straight line out of every piece widened by 3 blocks and half the road's width, except within 32 blocks of its ends, where it leaves its settlement between the houses. Pieces are found a 64-block tile at a time as the search reaches them, so only the cells near where it looks are fitted.
- **Switchbacks' turns** swing out less where their leg would run into a piece.
- **The bed** can still drift into a piece where the corners are smoothed. Each piece it runs into is kept 8 blocks further off and the road routed again, up to 4 times. Wherever it still meets one, the road isn't laid inside the piece.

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

1. **Switchbacks:** where a stretch of the smoothed route is steeper than the grade allows, it is replaced by legs back and forth across the slope, joined by turns wide enough for a cart.
   - The legs together are a tenth longer than the climb needs at the greatest grade, so the bed can follow the ground and still meet the streets at each end.
   - Each leg climbs an equal share of the stretch's height, so legs crowd together where the mountainside is steepest rather than being spread evenly along it. Spread evenly, a road down a slope that steepens toward the top couldn't keep up with the ground and stood on a bridge for kilometers.
   - Each turn swings out from the route along the slope, level with where it leaves the route, so legs run along the mountainside rather than down it. Where the slope's level way is more than 60° from straight across the route, the route already runs along the slope there, and the turn swings straight across instead of folding the road back on itself.
2. **A smooth line.** A spline through the points, sampled every block along the curve itself, which bulges past the straight line at tight turns.
3. **The ground under it,** from the same probe. Over water the ground is taken as a few blocks above the surface, so a bridge deck clears it.
4. **The bed's height:** the ground, smoothed along the road and blended into the streets' heights at each end, then held to the greatest grade by a pass forward and a pass back, averaged so cuts and fills balance. Where the ground falls away the bed rides above it, and where it rises the bed cuts in.

The bed's blocks are worked out per stretch of 64 blocks when a chunk first reaches it, and cached.

## Earthworks

The bed is level across. Under and beside it:

- **Fill** under the bed down to the ground, with the kind's fill block, and the sides sloping down one block out for every block down, topped like the ground around them.
- **Cuttings** above the bed are cleared to air for the road's headroom, with the sides sloping back the same way.
- **Past a fill of 12 blocks,** the road becomes a bridge, if its kind has one. **Cuts** go as deep as 24 blocks; past that the road goes through a [tunnel](#tunnels).
- **Structure pieces win:** a column inside any piece's bounds is left to the piece, and roads are laid before structures.

The road's footprint is its bed, split into boxes along it. Trees and tufts keep off the bed but grow on the slopes, since the slopes are ground like any other.

## Crossing water

- **A ford** where the water is at most a block deep and the road is at most 3 blocks wide: the bed runs through the water on the surface block.
- **A bridge** otherwise: a deck at the bed's height, at least 3 blocks above the water so a boat passes, on piers every 10 blocks down to the ground, with railings along both edges and ramps at each end held to the grade. A bridge's look is data: deck, pier and railing blocks per kind. A kind without a bridge goes around water.
- **The sea** is never crossed, since the search only bridges water with dry ground in reach on both sides. Ferries and causeways belong to later work.

## Tunnels

Where the bed runs more than 24 blocks under the ground, deeper than a cutting goes, the road passes through a tunnel instead.

- **Where:** points whose bed is more than 24 blocks below the probe's ground, not on a bridge. Runs of tunnel points with fewer than 16 other points between them join into one tunnel, so a dip in a ridge doesn't open a skylight; a run of fewer than 8 points stays a cutting.
- **The bore:** the bed's width, with 4 blocks of air over the bed, like the headroom anywhere on the road. The floor is the road's surface.
- **The lining,** if the kind names one: walls one block thick beside the bore from the block under the bed to the ceiling, and a ceiling over it. Through a cave the lining stands in the open, a built gallery. With no lining the bore is cut in the rock as it is.
- **Lights,** if the kind names one: hung on alternate walls every 16 blocks along the road, 2 blocks above the bed, turned to face the wall they hang on. Without a lining a light goes only where the rock beside it is solid.
- **Portals:** where the tunnel ends, the road goes on in a cutting about 24 blocks deep, which ends at the rock face the bore opens in.
- **Everything else** keeps out of a tunnel as it does out of any bed: its footprint is the bore. Trees grow on the ground above.

Every road tunnels where it must; the kind's `tunnel` only says what lines it and lights it. In Lotomation roads are lined with stone bricks and lit by lanterns, tracks are lined with planks and lit by torches, and paths are bare rock lit by torches.

**The search** tries a tunnel wherever the way ahead climbs faster than the road may. It goes straight on to the first point past the ridge that the road reaches within its grade, at most 512 blocks away, and only if the ground somewhere between stands more than 24 blocks over the way. A tunnel costs 4 times its length, against 1 for flat ground, up to 2.5 for climbing at the grade, and more again for switchbacks and earthworks. So a road climbs over a low ridge, goes around one with a pass in its corridor, and tunnels through a steep one. In seed 1, 1 of the 96 roads within 6 km of the origin tunnels.

**Switchbacks under the ground** are left out: where a folded climb's legs or turns would run in a tunnel, the bed is laid again with that climb straight, so a tunnel never doubles back on itself.

## Stops

A kind's `stops` stand beside its roads along the way: in Lotomation, inns, toll houses, forts and waystations on the roads between towns.

- **How many:** as few as keep every gap along the road, the settlements at its ends counting as stops, within the most spacing, so long as the gaps stay at least the least. In Lotomation, 2.5 to 5 km: a road between towns, 6 to 9 km long, gets one, about halfway.
- **Where:** evenly along the road, each moved up to half the slack between the gap and the least spacing either way, from the road's own hash. Which side it tries first comes from the same hash. So every chunk along the road agrees, whichever asks first.
- **What, from where it falls:** each of the kind's stop structures stands `at` a kind of place, `anywhere` if not given. A stop first looks either way from where it falls, as far as the slack or 512 blocks, whichever is more, for the nearest place of each kind the road has a stop for, and stands there if one fits within 64 blocks of it:
  - **`crossing`:** where another road, of any kind, comes within 8 blocks.
  - **`bridge`:** a little way off the end of a bridge, the end nearer where the stop falls.
  - **`pass`:** the top of a climb: the highest point looked at, well inside the stretch looked at and at least 48 blocks above both its ends.
  - **`end`:** beside each of the road's ends, just outside the settlements it joins. These are apart from the rest: every road gets them, however short, and they don't count in the spacing.
  - Otherwise, or where none fits, it is an `anywhere` stop, fitted where it falls. Among the stops for one kind of place, the hash picks by their weights.

  In Lotomation an inn stands at a crossing, a toll house at a bridge and a fort (a stone watchtower) at a pass; elsewhere an inn or a waystation, inns twice as often. A signpost stands at each end of every road, track and path; it names nothing until settlements have names.
- **Fitting:** it stands just clear of the road, its front facing it, fitted to the ground like any structure, with a 2-block path of the road's surface from its door to the road's edge. Where it doesn't fit, it tries the other side, then spots 32 blocks further along and back in turn, up to 512 blocks each way, passing over spots the probe finds more than 12 blocks above or below the road or under water. It never stands within 8 blocks of a bridge or tunnel, on any road's bed, or on any structure's pieces. One that fits nowhere is left out.
- **Laid with the road:** a stop's blocks go into a chunk with its road's, so a chunk sent before its roads gets its stops when they come. Its path goes in first, then the road over the path's end, then the stop's building. Its footprint joins the road's, so later layers keep out of it.
- **Other roads don't go around a stop,** since a stop hangs on its own road's route; instead a stop keeps off every other road's bed.
- **Worked out only where needed:** the stretch each stop can stand beside, from where it looks for a place to as far as it shifts from there, gives an area it can't leave. A chunk outside every such area of a road doesn't work out the road's stops, and a stop looks for crossings only among the roads of the squares along its own stretch.

**Still to come:** forts near borders and bandit country, once factions say where those are, and the people who keep the stops ([People](../People/People.md)).

# Mountains, Canyons and the Sea

The [Landforms and Biomes](Landforms%20and%20Biomes.md#roads-and-settlements) plan adds terrain that roads must respect:

- **Great ranges:** the search crosses at a pass, by switchbacks up to the saddle or a tunnel under it. A range with no pass inside the corridor leaves the two sides unjoined. The corridor never widens past its limit, so a range costs a road, not a search across the continent.
- **Canyons and rivers:** a bridge where the gap fits the kind's longest bridge, otherwise the route goes around within its corridor or isn't built.
- **Calderas and mesa cliffs:** their faces are too steep for switchbacks to cost less than going around, so roads skirt them.
- **Floating islands:** the probe looks down from the top of the structure sets' height range, so it never stands a road on one.

# Cost

- **Sites:** the placements of the site cells in a road's corridor, cached like any placement.
- **Coarse routes:** one A* inside the corridor, each point probed once. Cached per road. In the seed 1 world an 8 to 10 km track down a mountain takes 2 to 3 s and most roads under 1 s, counting the settlements fitted at their ends; a 6 km town road about 3 s. Most of the time is the probe, and most of that the terrain's noise: references to functions that don't change with height give their value as their bounds over a column, worked out once per column, so the probe's many questions down one column don't evaluate the same noise again. The probe also looks first just above the ground found beside a column, if the terrain's bounds show everything higher is open; the answer is the same as looking from the top.
- **Roads no way joins:** alongside the search, the points the goal can be reached from are found by looking backward from it over the same steps, one for every two points the search looks at. Once all are found without the start, and no tunnel the search could dig comes into them, the goal is cut off and the search stops. So a failing road costs about three times the smaller side, not the whole corridor the start can reach: a 12 km town road whose ends no way joins takes about 2.5 s.
- **Which roads reach a square:** pairs of cells whose roads could reach it are found from the cells' bounds first, so settlements far from the square are only fitted when a road from them might pass it.
- **Beds and earthworks:** worked out per stretch of a few chunks when a chunk reaches it, as village lanes are.
- **Measure** with `worldgen roads` from the command line: every road in an area, its kind, length, steepest grade over 64 blocks, bridges and tunnels, or why it wasn't built; with `--every N`, every Nth point with its bed, the ground under it and whether it is on a bridge.

# Chunks Before Their Roads

Generating a chunk with its roads waits for every road that could reach it, and for trees, every road near enough that a tree growing into the chunk keeps out of its footprint. So the server never makes a chunk wait:

- **Roads ready:** if the roads that can reach the chunk are routed already, it is generated with them, as always.
- **Roads not ready:** the chunk is generated without its roads, and without their footprints, so trees may stand where a road will go, and sent at once. Its roads are routed in the background on low-priority threads, each road square once however many chunks ask. The squares it waits for reach as far as any tree whose standing hangs on the roads could be, counting the rivals a tree is thinned against, so generating it with its roads later never routes on a generation thread.
- **Working out a square:** spread over the routing threads, in stages: the sites its roads could join, each settlement fitted on its own; then every road that could reach it, each routed on its own; then the stops that could stand in it, once the roads in their squares are routed. Work for a square asked for earlier goes first, so the squares by a player aren't held up behind those asked for since.
- **Laying them:** once routed, the chunk is generated again with its roads, and every block that differs is changed, where the loaded chunk still holds what it had without them. What a player built or broke first stays. A chunk nobody changed then matches the seed exactly, so it still isn't saved. A few chunks are laid at a time, four each time the server runs its posted work, so a square's roads arriving at once don't reach players in one burst.
- **How long:** in the seed 1 world, arriving at a town first, the ground shows in about 8 s and the road in about 40 s: the town's long roads are routed while generation and level of detail threads load everything else. Travelling on along the road, the road mostly comes with the ground.
- **Saved before its roads:** a changed chunk saved while waiting is listed in the world's file (`roadsPending`, see [Save File Format](../User%20Data/Save%20File%20Format.md#worldkvt)), and gets its roads the same way when it is next loaded.
- **Tools and tests** generate chunks with their roads, waiting as long as routing takes.

# Checking

- **Tests** with fixture data (`TestRoads`): neighbors are joined and only they; paths go to the nearest site; beds keep their grade; the road's blocks are laid under the bed; the same seed gives the same roads in any chunk order and on any threads; a chunk generated without its roads routes nothing, and once they are prepared comes out the same; a goal walled in close is given up quickly; tunnels are found and laid through a ridge; roads go around huts standing every 48 blocks; stops stand beside the road, off its bed, in the world, and come out the same in any order; toll houses stand by bridges; stops at the ends stand by them; and, each on terrain made for it, a lake is bridged, a puddle forded, a slope too steep climbed by switchbacks, and sites with the sea between them left unjoined.
- **The search** over made terrain (`TestRoadRouter`): a goal on an island too big for the first look backward is given up once the island is looked at, long before the plain around it. Work for squares runs best first (`TestOrderedExecutor`).
- **The probe** (`TestStructureHeights`) finds the same ground as looking at every lattice position, also when it starts just above the ground beside a column, and bounds over a column hold every value down it (`TestDensity`).
- **The server** (`TestServerWorld`, `TestWorldSaving`): a chunk comes without its roads and gets them, keeping a block changed first; a chunk saved before its roads gets them when loaded again.
- **`worldgen roads`** in the seed 1 world for lengths, grades and failures.
- **The check script** `checks/roads.iks` with pictures: a road leaving a town, a bridge, a track, a cutting, a tunnel and a waystation. Embankments and switchbacks still want pictures.

# Order of Work

Steps 1 to 8 are built.

1. **The network:** road kind data, sites from placements, the links, and `worldgen roads`.
2. **Coarse routes:** the height probe and the A* with length, climbing and water costs.
3. **The bed on the ground:** the spline, a smoothed bed with small cuts and fills, the road's blocks and its footprint. Roads join settlements' streets. The first check script.
4. **Grades and earthworks:** the bed held to the grade, switchbacks, cuttings and embankments with sloped sides.
5. **Water:** fords and bridges.
6. **Tunnels,** for the cuttings deeper than 24 blocks that roads through hills still make.
7. **Roads keep out of other structures.**
8. **Road stops:** inns, toll houses, forts and waystations along roads, each from where it falls ([Spacing](../People/Settlements.md#spacing)).

# Open Questions

- **Highways between cities** come with cities: wider, paved, gentler grades and longer bridges.
- **Ferries and causeways** across sea gaps, once islands exist.
- **Signposts that name places:** once settlements have names, each could say where its road goes, and one could stand at junctions too.
