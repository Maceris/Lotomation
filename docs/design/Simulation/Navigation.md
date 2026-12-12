---
status: draft
---

# Navigation

How creatures and NPCs find their way through a world players dig up and build over: walking, stepping, jumping, falling, climbing, swimming, flying, and special moves such as a long jump or a teleport, for bodies from a rat to something four blocks across. It is a near-optimal hierarchical pathfinder: connected groups of places nested in boxes, as in Castle Story, shaped around what Lotomation already has: 1 m blocks and fixed cubic 16^3 chunks. Research is in [Pathfinding](../Prior%20Art/Pathfinding.md). Companion to [Command Frames](Command%20Frames.md), which runs the movement, and [Settlements](../People/Settlements.md#navigation), which decides where people want to go.

**Core rule: navigation advises, movement decides.** A path is a plan made from a summary of the world. The creature's movement runs in world frames against the real blocks, the path follower checks the next few steps every frame, and a step that no longer works asks for a new path. A wrong or stale path costs a repath, never a creature inside a wall.

# Requirements

- **Moves:** walking with steps, jumps and falls; climbing; swimming; flying; and moves that come from abilities.
  - **Climbing:** most creatures climb only climbable blocks such as ladders and vines. Some, like spiders, climb any solid face, ceilings included.
  - **Swimming** is in fluids and goes in any direction.
- **Six body sizes** (see [Sizes](#sizes)): tiny, small, medium, large, huge and gargantuan.
- **Range:** the simulated area, meaning the chunks loaded around players (8 chunks out and 4 up and down per player, so about 272 x 144 x 272 m for one player). A villager travelling to a distant city is moved by the settlement simulation ([Daily Life](../People/Daily%20Life.md)), not walked block by block, unless a player is near where the schedule says they are.
- **Edits:** any block can change on any frame. Navigation catches up locally, within a frame or a few.
- **Server only:** the server decides what creatures do and clients draw them interpolated ([Abilities](../Gameplay/Abilities.md)), so navigation lives in Factory-Server. It moves to Factory-Core only if clients turn out to need to predict creatures.
- **Many at once:** 64 to 128 active people ([Daily Life](../People/Daily%20Life.md#simulation-levels)) plus creatures, each repathing now and then, without hurting the 16 ms frame.

# Blocks for Navigation

Navigation sorts every block state into one of three kinds:

| Kind | Examples | For navigation |
| --- | --- | --- |
| **Full** | Dirt, stone, glass | Solid. Can be stood on, climbed by surface climbers, and blocks everything else |
| **Shaped** | Slabs, stairs, fences, posts | Collision boxes on the 1/16 m grid. Traversable where the boxes leave room for the body |
| **Open** | Air, water, cobwebs, grass tufts | No collision. Each has a **medium**: air, fluid (swimmable), or thick (passable but slow, like a cobweb) |

**In a block file**, `collision` is `"full"` (the default), `"none"`, or boxes in 1/16 m steps within the block's cell, written as the block faces north. A slab is `collision:[N;{from:[I;0,0,0], to:[I;16,8,16]}]`. A block whose state has a `facing` of `east`, `south` or `west` has its boxes turned clockwise (seen from above) to match. `medium` is `"air"` (the default), `"fluid"` or `"thick"`. Movement steps against the same boxes, and walks up anything half a block high or less without a jump. `outline` gives other boxes to aim at, for blocks without collision ([Block States: Placing and Breaking](Block%20States.md#placing-and-breaking)); navigation ignores it.

**Climbable faces:** a block file's `climb` names the face a body inside the cell climbs by, such as a ladder's board ([Block States: Ladders](Block%20States.md#ladders)), turned with the state like its boxes. Navigation reads the same faces movement climbs by (`StateTable.climbFaces`), kept per state in its cells, so the two can't disagree.

**Boards:** a box against a climbable face and no more than 3/16 m deep is a board, and navigation leaves it out of the cell's boxes. A climber has to be inside the cell, and the class boxes are as wide as the cell, so a ladder's board would otherwise make its cell a wall and its top a floor. Bodies are narrower than their class's box by more than a board on each side (a person is 0.6 m wide), and the face's neighbor holds the board up, so nothing comes through from that side. Other boxes in a climbable cell stay.

Next to the kind, tags (shared names, like every tag):

- **Climbable** (`climbable`) marks ladders, vines and the like for content; navigation goes by their climbable faces.
- **Unclimbable** (`unclimbable`) for slick or very smooth blocks (polished stone, ice, glass) that not even `any` climbers can hold.
- **Doors and gates** (`door`, a kind of `openable`). Creatures that open doors pass through at a cost; for the rest a closed door is a wall. A door's state key `open` is `true` or `false`; a door without one is closed. Its collision is panels no deeper than 3/16 m against a side of each half's cell, in every state, and navigation leaves them out the way it leaves out boards, so it sees a doorway whether the door is open or not and decides from the state who goes through ([Doors and Harm](#doors-and-harm)).
- **Harmful** (`harmful`): fire, lava, cactus and the like. Creatures that avoid harm pay extra to go in, and some never do.
- **Roads** (`road`). Profiles that like roads (people) get a discount on them, so they keep to streets when it's not much longer. Roads are blocks like any other: a player can dig one up or lay a new one, and navigation follows.

Each block state's boxes are summarized once, when the registry loads, into a **nav shape**:
- the top and bottom of its collision in 1/16 m;
- for each of the four horizontal sides, the **rise** a walker needs to get onto its top from that side: the biggest single climb as it crosses the cell from that side, taking the highest box across the cell's width, which errs on the safe side.

A stair has a rise of 8/16 from its front and 16/16 from its back, so a creature that steps half a block walks up stairs but has to jump onto them from behind. A slab rises 8/16 from every side.

**Why a summary and not the boxes:** searches look at millions of cells. A few bytes per block state, computed once, keep the inner loop to array reads. A move that the summary allows but the real boxes don't is caught by the path follower ([core rule](#navigation)).

# Movement Profiles

A creature kind names a **movement profile**: data, like everything else a creature is, in `movement/<name>.kvt`.

- **Size:** one of the six [size](#sizes) classes.
- **Walking:**
  - walk and sprint speeds;
  - jump height and the longest gap it jumps;
  - how much fall damage it accepts: a drop that hurts costs extra time per point of damage, so a creature takes it only when the way round is much longer. A drop that would kill it is never a move.
- **Climbing:** `climbing` is `none` (the default), `climbable` (blocks with climbable faces only) or `any` (every solid face that isn't `unclimbable`, ceilings included), and `climb_speed` in m/s (2.35 by default). A player climbs ladders at the speed movement climbs them.
- **Swimming:** `swim_speed` in m/s, 0 (the default) for one that sinks and walks the bottom at half its walk speed. `leaves_fluid`, true by default, is false for a fish, which never leaves the water and must have a swim speed. Movement swims a body once the fluid reaches two thirds of its height ([Command Frames](Command%20Frames.md#movement)); players swim at 2 m/s.
- **Doors:** `doors`, whether it opens doors and gates (people and players do; animals and zombies don't). False by default.
- **Harm:** `harmful` is `ignore`, `avoid` (the default) or `refuse`, and `harmful_cost` is what going into harm costs one that avoids it, in ms (5,000 by default, about 20 blocks' walk).
- **Flying:** `fly_speed` in m/s, 0 (the default) for one that doesn't fly. Movement flies a creature the way creative flight hovers a player, at its own fly speed.
- **Special moves** split by cooldown ([Abilities](../Gameplay/Abilities.md)):
  - **Without a cooldown** (a frog's leap, a squirrel's glide, a creature that blinks every step): planned with, as moves of the profile with their reach.
  - **With a cooldown** (a teleport spell): never planned with. The path follower uses one on the spot when it is ready and saves time, such as teleporting across a chasm the path goes around.

  **Why:** a cooldown makes a move's cost depend on when the creature gets there, and costs precomputed per chunk can't know that.

  The special moves so far:
  - **Leap:** `leap`, how many blocks out a leap lands at most (up to 16), and `leap_height` in meters, how high it rises. Movement leaps a creature that holds the ability button on the ground, at a speed that carries it its leap on level ground, and it steers in the air.
  - **Glide:** `glide_speed` and `glide_sink` in m/s. Holding the ability button in the air, movement carries a glider across at its glide speed and lets it sink no faster than its glide sink.
  - **Teleport:** `teleport`, in blocks (up to 16), `teleport_time` in seconds, and `teleport_cooldown` in seconds, 0 (the default) for one that blinks. Movement doesn't teleport: the server moves the creature when its behavior asks and its body fits where it lands ([Teleports](Creatures.md#special-moves)).
- **Costs:** the harmful cost, extra cost per medium, like Minecraft's path-type penalties, and a discount for roads. The search's estimate uses the cheapest cost per meter the profile can get, discount included, so it never overestimates.

**Costs are time,** in whole milliseconds, which is 1/16 of a command frame (a frame is exactly 16 ms): one block walked at 4.3 m/s costs 233. That lets a swim, a climb and a walk compare fairly, the way Baritone counts game ticks.

- **Moves that follow physics** (falls, jumps) get their cost by stepping the movement code frame by frame, so they come out as whole frames, 16 ms each.
- **Moves at a steady speed** (walking, swimming, climbing) cost distance over speed, with speed-ups and slowdowns from blocks and media applied before rounding.

**Why not whole frames:** a walked block is 14.5 frames. Rounding every move to a frame would add up to half a frame of error per move, a few percent over a long path, enough to tip choices between routes. Milliseconds keep that error under 1% and are still frames, just in sixteenths.

**The keys** are `size`, `walk_speed`, `sprint_speed`, `jump_height`, `gap` (in blocks), `safe_drop`, `max_drop` and `hurt_cost` (ms per meter past the safe drop, until there is fall damage), with `climbing`, `climb_speed`, `doors`, `harmful`, `harmful_cost`, `swim_speed`, `leaves_fluid`, `fly_speed` and the special moves' keys above. Bots have player bodies, so they use the player's profile, built into the code from the player's movement numbers rather than read from content.

**Profiles are few:** a world has a handful (a person, a critter, a spider, a fish, a bird, a big beast), and many creature kinds share one. Profiles store no graph data of their own: they read the graph of their size class ([Hierarchy](#hierarchy)).

# Sizes

Each class is a box the creature must fit in. Navigation checks the class box, not the creature's own box, so one check serves every creature of a class. It errs a little on the safe side: a 1.8 m person plans for 2 m of headroom.

| Class | Box (blocks, w x h x w) | Examples |
| --- | --- | --- |
| Tiny | 0.5 x 0.5 x 0.5 | Rat, frog, beetle |
| Small | 1 x 1 x 1 | Dog, fox, child |
| Medium | 1 x 2 x 1 | Person, player-sized creature |
| Large | 2 x 2 x 2 | Bear, horse |
| Huge | 3 x 3 x 3 | Troll, giant spider |
| Gargantuan | 4 x 4 x 4 | Dragon, colossus |

- **Tiny** gets through half-block gaps that shaped blocks leave, such as under a slab. Its box is centered on the cell, so it doesn't fit between fence posts that stand in the middle of their cells.
- **Footprints:** a box is centered on the middle of the place's cell for odd widths (and tiny), and on the cell's corner toward +x and +z for even widths. So a large body covers its cell and the next one up along x and z, and a gargantuan one reaches a cell down and two up.
- **Clearance:** each place stores the largest class that fits there, as in HAA*. A class fits when its box, standing on the place's floor, overlaps no block's boxes; touching them is fine. Each class's box holds the box of every smaller class, so the classes nest (a place a large fits, a medium fits too), and one small number per place covers all six.
- **Step height** belongs to the size class, not the profile: half a block for all six for now, as the movement code steps. So walking depends on size alone, which lets every profile of a class share its groups.
- **Big bodies on rough ground** stand on the floor of the place's own cell, which is their one support. A higher floor elsewhere under the footprint is in the box's way, so the body fits at the place of that higher cell instead. This errs on the safe side next to the movement code, whose box rests on the highest floor under it.

# The Graph

## Places

The nodes. Each place is a cell plus how the body is held there:

- **Standing:** on a floor, with the floor height in 1/16 m and the largest class that fits. A creature may stand in fluid shallower than its class box is tall: a medium creature wades through water one block deep, while a small one, one block tall, has to swim it.
- **Clinging:** on a climbable face, with the face. An `any` climber on a plain wall has no places of its own: a climb up or down a wall is one move between standing places (below).
- **Air and water:** a leaf of open air for fliers, or of open water for swimmers (below).

**Standing places** come from the cell and the one under it:
- on top of the cell below, when that cell's boxes reach the top of their cell (a full block, or the top of a stair), and this cell is open or its boxes start above its bottom (an upper slab);
- on the cell's own boxes, when they start at its bottom and stop short of its top (a slab, floor 8/16).

A cell whose boxes fill it from bottom to top, like a stair, is stood on from the cell above, never in.

**Clinging places** are cells with a climbable face and no floor where the class fits with its feet at the cell's bottom: up a ladder, every cell but the one at its foot, which is a standing place. Only climbers are held there; for everything else they are open air.

**Air leaves** are open air a class fits in with its feet at the cell's bottom: cells that aren't solid, a fluid, a climbable face, a door or harmful, nor a standing or clinging place. Each cell keeps its clearance, the largest class that fits there, and the cells of each level 1 box (4 x 4 x 4) are split into aligned cubes of side 4, 2 or 1 whose cells all have the same clearance: one cube where the box is all open sky, down to single cells next to blocks. A leaf is a place for the classes its clearance holds, named by its lowest corner.

**Water leaves** are the same in fluids, for swimmers: cells of fluid that aren't a climbable face or a standing place, where the class fits with its feet at the cell's bottom and the fluid reaches two thirds of its height, so movement swims it there. Their clearance is the largest class that fits and is that deep, and a leaf is water or air, never both. The water's bottom stays standing places, so a body that doesn't swim walks it.

**Why leaves:** a place in every open cell would make a chunk of sky 4,096 places and many thousand moves, each one a link wherever it leaves a group. In leaves, open sky is 64 places a chunk, and only cells near blocks are fine. **Why the leaves stay inside boxes:** a leaf larger than a box would belong to several boxes, and a group is a set of places inside one box.

Most cells are neither standing nor clinging places (solid rock, open sky), so most chunks have few places.

**The nav chunk** holds each cell's summary (collision boxes, nav shape, medium and climbable faces) and each place's floor and clearance, with a bit for a clinging place: one byte for the cell, as an index into the chunk's few distinct cells, and one byte for the place. A third byte per cell holds its air or water clearance, the size of its leaf, and whether it is water. A chunk of one block, a chunk without places, and a chunk whose air is all one kind (open sky) keep none of these arrays. A chunk has a nav chunk only while it and its 26 neighbors are loaded, since its places look up to four cells into them; so chunks at the edge of the loaded area have none, and a path never reaches into unloaded chunks.

## Moves

The edges. One generator makes them from a place and a profile:

| Move | Rule |
| --- | --- |
| Walk | To one of 8 horizontal neighbors. Rise and drop within step height, using the nav shape's rise for the side entered. A diagonal needs both side cells clear for the body, so it never cuts a corner. Wading is walking, slower |
| Jump up | Straight, not diagonal: rise more than a step and up to the jump height, with headroom above the start |
| Jump gap | Straight, where walking that way finds no floor: across a pit up to the profile's gap length, landing no higher than the start and at most the safe drop lower, with room for the arc above the pit |
| Drop | In 8 directions, off an edge to the first floor below, down to the profile's longest drop. Free within the safe height, then costlier per meter (later, with the damage it does); one that would kill the creature at full health is never made. Landing in a fluid does less damage |
| Climb up | From a cell with a climbable face to the clinging place above; from the top one, out onto a floor beside it in the 4 straight directions, at most a step above the ladder's top, with room to rise out. Costs the height at the climb speed, plus a block's walk over the top |
| Climb down | From a clinging place to the one below, or off the bottom onto the floor under it, at the climb speed |
| Climb on | Straight, from a place beside a ladder onto the highest clinging place in the next column within a block and a step below the feet: over the top or in from the side. From a clinging place, across to one beside it at the same height |
| Wall up | `any` climbers only. Straight, from a standing place against a wall higher than a jump, up the wall to the first floor on top, at most 16 blocks up. Every block of the wall from the feet to the top must be solid and not `unclimbable`, and the climber's column open the whole way. Costs the height at the climb speed, plus a block's walk over the top |
| Wall down | `any` climbers only. Straight, off the edge of a standing place and down the face under it to the first floor, at most 16 blocks down, where that floor is further than a safe drop. The face must be solid and not `unclimbable` the whole way. Costs a block's walk and the height at the climb speed |
| Swim in | Swimmers only. From a standing place up into the water leaf there, or off a bank straight out to a side and down to the first water leaf below: the water under a bank, or a pool's surface below a drop. Costs the straight line at the swim speed |
| Swim | Swimmers only. From a water leaf to each water leaf touching one of its six faces. Costs the straight line between the leaves' middles at the swim speed |
| Swim out | Swimmers that leave the water. From a water leaf to a standing place touching one of its faces, or onto a bank beside the water's surface no higher than a jump above it, as movement climbs out. Costs the straight line at the swim speed |
| Take off | Fliers only. From a standing place up, or straight out to a side, into the air leaf there, with room for the body on the way. Costs the straight line from the feet to the leaf's middle at the fly speed |
| Fly | Fliers only. From an air leaf to each leaf touching one of its six faces. Costs the straight line between the leaves' middles at the fly speed |
| Land | Fliers only. From an air leaf to a standing place touching one of its faces. Costs the straight line from the leaf's middle to the feet at the fly speed |
| Leap | Leapers only. Straight, up to the profile's leap out, landing on a floor from its leap height above the start down to the safe drop below it. The arc is stepped frame by frame as movement steps it, and every column it passes must be clear for the body. A leap one block out is made only where it rises more than a jump. Costs its time in the air |
| Glide | Gliders only. Straight, off an edge: the glide's line, stepped frame by frame, lands on each floor within a block below it from two blocks out, until a column isn't clear, it meets a fluid, or it is 16 blocks out or down. Costs half a block's walk, the time across, and the time sinking to the floor |
| Blink | Creatures that teleport without a cooldown. From a standing place to every standing place within the teleport's reach, through walls: straight up and down, and out in the 8 directions. Costs the teleport's time |

From a clinging place a climber also walks off onto a floor beside it and drops off sideways, but doesn't jump. Nothing jumps from a standing place where the water is two thirds of its height deep: movement swims it up instead. Walking there costs a swimmer half again its swim time, so it keeps off the bottom where it can swim, and anything else twice its walk time, as wading does.

A fish never leaves the water: the generator keeps only moves that end in a water leaf or with the whole body in water, and its searches skip the groups, which assume every profile of the class walks on land.

**Why walls are single moves:** an `any` climber's reason to climb a wall is to get over it, and a move from the foot to the top says that without a place for every block of wall. The nav chunk's place byte has no room left for a wall's face, and the groups stay the same as for walkers of the class. Wall climbs are links between groups, like jumps, so classes whose profiles don't climb walls never see them. A shorter drop is still a drop, even when it hurts, if that costs less than climbing down. Movement holds an `any` climber on ceilings too ([Clinging](Creatures.md#clinging)), but paths don't cross ceilings.

**Why jumps and gaps are straight:** the movement code jumps along the way the body faces, and a diagonal jump off a cell's corner misses ledges a straight one makes. Diagonal walks and drops follow the body's path closely enough to replay.

**Why leaps and glides are straight:** for the reason jumps are. A glide ends where its floor rises to meet the line, so one glide off a ledge has a move for each floor it can land on, and a search picks the one it needs.

**Why a blink has no line of its own:** a blink goes through walls, so where it lands is all that matters. A cooldown teleport is never a move; the follower uses it ([Following a Path](#following-a-path)).

Jumps, drops and special moves make the graph far more connected than a grid, and they make it **directed**: a creature can drop down a ledge it can't jump back up. Both matter below.

# Hierarchy

Each level cuts the world into boxes, and a node at a level is a **group**: a connected set of nodes from the level below that stays inside one box. This follows Castle Story's hierarchy ([Pathfinding](../Prior%20Art/Pathfinding.md#castle-story)) rather than HPA*'s transitions on cluster faces.

- **Level 0** is the places and moves above.
- **Level 1** groups places inside 4 x 4 x 4 boxes.
- **Level 2** groups level 1 groups inside one chunk, 16 x 16 x 16.
- **Level 3 and up** group 2 x 2 x 2 boxes of the level below: an octree over chunks. Four more levels (32, 64, 128 and 256 m) cover the simulated area.

**Forming groups:**
- Groups are formed by a flood fill over **common moves** only: moves every profile of the size class that has asked can make, in both directions. These are walking and wading between standing places, the jumps up and drops down within the class's common reach (below), and moving through one fluid or one stretch of air for swimmers and fliers.

  **Why jumps and drops join groups:** generated terrain is full of one-block rises, which a walker climbs with a jump and comes down with a drop. Joined by walks alone, every terrace edge split a group: on the fixture terrain a query took 10 ms at the median and reachability 16 ms, against 0.6 ms and under 0.001 ms with them joined, and the groups took half the memory.
- Climbs join groups only when every profile of the class that asked climbs: then a ladder is part of the group around it. Otherwise clinging places are left out of groups for a class nobody climbs in, and a ladder column with someone climbing forms groups of its own, reached by climbing links that only climbers take.
- Flights join air leaves into groups, for any class: only fliers are ever in air places. Taking off and landing join air groups to standing ones only when every profile of the class that asked flies; otherwise they are links that only fliers take.
- Swims join water leaves the same way, and swimming in and out join them to standing groups only when every profile of the class that asked swims.
- Everything else is a **link** between groups: jumps and drops beyond the common reach, gaps, climbs, special moves, getting out of a fluid, taking off and landing. Most of these go one way.
- So a group is strongly connected inside its box: from any place in it, every other place in it can be reached without leaving the box. The graph's one-way moves only show up between groups.
- When in doubt, don't merge. A group may be split where it needn't be, never merged where it shouldn't be.

**Links** go one way and carry:
- **A requirement:** the least a profile needs to use it, such as a jump height, a gap length, a drop height, a climb kind, swimming, flying, or opening doors. A search compares the profile's numbers against it, the way Castle Story filters links with a permission mask.
- **A cost:** meters per way of moving (walked, climbed, swum, flown) plus the fixed time of physics moves (jumps, falls) in ms. A profile turns it into ms with its own speeds.
- **Parent links** are the children's links that leave their group, with each end replaced by its parent. Links with different requirements stay apart.
- **Merging:** a chunk's level 2 links are merged the first time a search uses them, when the groups they land in can be looked up: of the links from one level 1 group to one level 2 group with one requirement, only the cheapest is kept. That cuts a coarse group's links about threefold. Merging by the box landed in instead would be wrong: a wall can split a box into groups that don't reach each other. Keeping one link per level 1 group keeps crossings spread along a group's edge, so paths don't all funnel through one.

**Building:** a chunk's level 1 and 2 groups and their links are built together, for one size class, from the chunk's nav chunk and its 26 neighbors' (moves reach into them). They are built the first time a search needs them; about 0.6 ms for a chunk of rough ground. Links that leave the chunk end at a place, which the neighbor's groups turn into a group when a search gets there.

**Upper levels** are built the same way, a box at a time when a search first resolves a place to a group there, from the eight boxes below. Navigation counts its nav chunks per box, so boxes with none are skipped rather than built empty. When a nav chunk is replaced or dropped, navigation tells each class's hierarchy, which drops the groups of that chunk and its neighbors and every upper box above them. A build that overlaps such a change isn't kept, since it may be built on what changed.

**The class's reaches:** a class's hierarchy has two.
- **Links** are made with the moves of a reach covering every profile that has asked: the highest jump, longest gap and deepest drops among them. A link keeps the least reach its move needs, so a weaker profile filters it out.
- **Groups** are joined with the **common reach**, the least of each number among those profiles, so every group is strongly connected for each of them and reachability stays exact.
- A profile that reaches further than the links, or less far than the common reach, replaces the class's hierarchy with one serving every profile so far. Profiles are few and known at start-up, so this is rare. A creature that can't jump at all splits its class's groups at every rise; that is the price of one graph per class.

Special moves are links unless every profile of the class makes them. Gaps, leaps and glides are where this isn't exact: the generator takes the first landing within the safe drop, with the arc of the widest jump, so a profile with a lower jump or safe drop than the class's reach could have a gap the links don't. A leap or glide made with the class's reach is the arc or line of its strongest profile, which a weaker one may not follow. Blinks are exact: a link keeps the distance the blink goes. Profiles of one class that differ there are rare, and the level 0 search that refines a path finds such a gap anyway.

**Representatives:** each group picks a representative child, the one nearest the middle of the group. Following representatives down ends at a **representative place**.
- Costs above level 0 are estimates: crossing a group is costed as walking straight from where the chain enters it to where it leaves. The exact moves come from refining.
- **Why not better costs inside groups:** exact costs, a level 0 search for every crossing, brought paths on the fixture terrain less than a point nearer optimal for ten times the query time, so costs between representatives, their cheap version, would gain less still. The gap was in refining instead ([Queries](#queries)).

**Shared and per size class:**
- **Shared by every class:** the nav chunk, meaning the summary of a chunk's blocks (each cell's kind, medium and nav shape, the places, and their clearance). It is built once per chunk.
- **Per size class:** groups and links, because the places a body fits depend on its size. A class's levels are built when a creature of that class needs them, and dropped when none is nearby.
- **Per profile:** nothing is stored. Jump height, gap, safe drop, climb kind, doors, harm and speeds are read off the links' requirements and costs at search time. Road discounts apply in level 0 searches.

**Why groups and not HPA*'s transitions:**
- HPA* needs a search between every pair of transitions in a cluster after every edit. A 16^3 chunk has six faces plus jumps and drops that leave it, so that is many searches, and per profile. Grouping is a flood fill and a union of links.
- One structure answers both questions: whether a goal can be reached, and the coarse path to it.
- The price is accuracy: costs between representatives are estimates. The last search runs at level 0 inside the chain of groups, where it is exact, and the search uses finer levels near the goal, so paths stay near-optimal.

**Why one graph per size class and not one per profile:** HAA* annotates edges with capability sets and clearances, and numeric abilities (jump height, gap length, safe drop) would multiply those. Here grouping uses only moves every profile of the class makes, so each link, at every level, carries the one requirement of the move it came from, and a comparison filters it.

**Fliers:** their places in the air are the leaves above, like a small octree in each box, the way Warframe's flight does it. The leaves are grouped like any other places. Search estimates use the faster of a profile's walking and flying, so that they never overestimate. The levels above use the player's walking speed for flights, as they do for walks, so an estimate over groups doesn't depend on the profile.

**Reachability:** two places in the same group, at any level, reach each other. Otherwise a search over the top level, a few hundred groups for the whole simulated area, decides it, with links filtered by the profile's requirements and the doors as they are now. The answer is exact.

## Doors and Harm

**Marks:** a place is in a door when its body's box overlaps a door's cell, and harmful when the box overlaps a harmful block's cell or its feet rest on one. Navigation also marks whether that door is closed now.

**Kinds of place:** plain, door and harmful places are kept in separate groups, but for the one exception below. A move needs something only when it goes **into** a door or harmful place from outside one: opening doors, or going into harm. So a creature can always walk out, and a stretch of harmful ground or a double door is one group. The move's link carries what it needs, like any other requirement:
- **Doors:** a profile that opens doors makes the link; one that doesn't makes it only while the door is open, which the search reads from the nav chunk as it is now.
- **Harm:** a profile that refuses harm never makes the link; one that avoids it pays its harmful cost on top.
- Doors join the groups around them when every profile of the class opens doors. Harmful places never do, even when every profile goes in, so a search over groups always sees what going in costs.

Level 0 searches use the same rules on every move, and a closed door costs a creature that opens it half a second. Smoothing never pulls a path straight across a door or harmful place.

**Why groups of their own and not counts:** a group that counted the doors and harmful places inside it would have to be searched through its children whenever its count mattered, down to level 0, and reachability would stop being exact. With their own groups, the existing link requirements answer it exactly, and the groups don't depend on whether a door is open: opening one changes a mark in the nav chunk, and the groups built again come out the same.

# Queries

- **Short trips:** start and goal under about 24 blocks apart use plain A* at level 0 (hierarchies lose there), once reachability says the goal can be reached: a plain search to a goal that can't be reached floods everything reachable first.
- **Longer trips** run one A* over the levels at once, with three rules from Castle Story:
  - **Finer near the ends:** a place reached is searched as its group at the coarsest level whose box holds neither the goal nor the start and is at least two box widths from both. Nearer, a finer level is used, down to level 2. Fine near the start keeps the groups the first piece refines small: coarse there, a piece could refine boxes 128 blocks wide, and p99 was 4 to 5.5 ms instead of 1.2 to 1.6.
  - **Doors as they are:** a link into a door is taken by a creature that doesn't open doors only while the door is open, so a coarse path never assumes a closed door is open. Links into harm add the creature's harmful cost.
  - **Converge quickly:** a node whose parent was already expanded isn't expanded again.

  A group's cost to cross is estimated as walking straight from where the chain enters it to where its exit link starts. The result is a chain of groups, coarse far ahead and fine near the goal.
- **Unrolling:** only the first three groups of the chain are refined into level 0 moves, by one search kept inside their boxes grown by six blocks on every side. It doesn't aim for the chain's chosen exit: it ends wherever it first enters the fourth group, taking the end with the least cost so far plus the estimate onward to where the chain leaves that group (or to the goal). With an estimate that never drops faster than moves cost, the first such end the search takes from its open list is that one. Each group is strongly connected inside its box, so the search always finds a way, and it never floods far past the boxes. The piece says it is on the way, and the creature asks for the next one from where it ends (PRA*), which spreads the cost over the walk.

  **Why it picks its own crossings:** the chain's exits come from estimates, and a search that must leave through them follows those guesses exactly. Free to cross anywhere into the next group, paths on pillared ground went from 4.5% over optimal after smoothing to under 2%, at the same p99. Refining a group at a time aimed at its exit kept searches small but cost 7%; one search through three groups aimed at the far group's entry heads straight for it and floods walls the groups already route around.

  **Why the grown boxes:** a chain of boxes is a staircase, and the best path often cuts its corners. Kept to the boxes, paths on the fixture terrain came out 5% over optimal; searching without any bound, 1.3%, but p99 went from 1.5 to 5 ms. Grown by 4 blocks they came out 2.5%, by 6 blocks 2.6 to 3.2% with three groups a piece, at a p99 of about 2 ms. With the margin, three groups a piece cost as little as four without it.
- **Several goals:** a query can take a set of goals ("the nearest of these beds"). Goals that can't be reached are left out first; the estimate is the distance to the nearest goal left, the chain ends at any goal's group, and the last piece at any goal. Each goal adds to the cost of every estimate, so this is for a handful: "any water" is a flood.
- **Reachability only:** questions like "is there water I can reach within 32 blocks" don't need a path. They flood breadth-first with a plain queue instead of a priority queue, keep no path, stay inside a fixed box, and stop at the first place wanted (fewest moves away) or after a set number of places. A path to the place found is a separate query.
- **Per-query costs:** a creature can add costs of its own, such as fear of a place where it saw a wolf. Like avoid tags and roads, they apply only in level 0 searches (short trips, refining, mending), since links are shared by the whole size class.
- **Smoothing:**
  - Walkers pull the path straight wherever the straight line keeps a walkable floor and room for the body: a run of walks becomes one walk while, at every 1/8 block along the line, the places at the grid positions around the body all fit it, on one flat floor. For a body at least a block wide, the boxes at those (up to) four positions touch or overlap, so together they hold the box at any point between them, and the check answers for the whole body. Tiny bodies, half a block wide, leave gaps between them, so they aren't smoothed. Jumps, gaps and drops stay as they are. On rough seeded ground this saves about 2%; on open floors it turns a staircase of eighths into one line.
  - Fliers pull runs of flights straight the same way: a run becomes one flight while the line between the leaves' middles, checked every 1/8 block, stays in air leaves the class fits, at the grid positions around the body. Taking off and landing stay as they are.

    **Why not Lazy Theta*:** the leaves already make a flight across open sky a few moves, and pulling the path straight after the search gets most of what any-angle search would, with one search for walkers and fliers alike. A flight pulled straight past leaves still counts as valid when the follower checks its path against an edit, as long as its line is still open.
- **Hurting drops at current health:** link costs assume full health. When a path is refined, a drop that would kill the creature at its current health is refused, and that piece is searched again without it.
- **Failure:** when the goal can't be reached, the result says so and gives the closest reachable place. The chain search finds that cheaply: it ends at the group it reached nearest the goal, and the last piece's search inside that group's box ends at the place nearest the goal. A plain search would flood everything reachable first. [Settlements](../People/Settlements.md#navigation) turns that into a story, not a stuck NPC. A search that runs out of budget keeps a path to the best place it reached, so the creature can start toward it.
- **Unloaded chunks** count as solid, as they do for movement. A path never leaves the loaded area.

# Edits and Streaming

- **A block change dirties every place whose moves could pass through it,** not only its own. For each size class the margins come from its reach and its body:
  - along x and z, a gap's length and one more block, plus the body's reach past its cell on both ends;
  - below the block, a jump's height and the body's height, for jumps and their arcs;
  - above it, the safe drop, for gaps landing lower;
  - above it in the columns next to it, the longest drop, but only up to the first block over the changed one in any of those columns: a drop falls through open cells only, so nothing above that block drops past it;
  - for classes with `any` climbers, the highest wall climb, 16 blocks, below the block for climbs up past it and above it for climbs down;
  - for classes with special moves, along x and z the longest leap, glide (16 blocks) or blink; below the block, a leap's height or a blink; above it, a glide's 16 blocks down or a blink. A test sets a block at every distance from each face of a chunk where each kind of move crosses it, and each fails with its own margin left out;
  - for classes with fliers, on every side, two boxes plus the largest class's height and reach past its cell. A block changes the clearance of the cells whose box for any class reaches it, since the leaves are cut by every class's clearance; that changes the leaves in those cells' boxes, which the leaves and standing places around them fly to. Random edits alone didn't catch a missing margin here; a test sets a block in open sky at every distance from each face of a chunk.

    Water leaves need no margin of their own: every move into, through and out of them reaches only the next cell or leaf, where a take-off or landing can reach from far below. A test sets a block in deep water at every distance from each face, and random edits run around lakes; neither fails with the air margin given to swimmers left out.

  Each margin has one block of slack. The edit test checks that a margin one block smaller makes the update differ from a fresh build, so the margins are as tight as they can be and the slack is a real buffer.
- **The update works bottom up, and only where the change reached:**
  1. Navigation rebuilds the nav chunks whose places look at a changed block, whole (about 0.1 ms each).
  2. When one lands, each class's hierarchy marks the level 1 boxes the margins reach, a bit per box in a 64-bit mask per chunk.
  3. The next time a search needs a marked chunk, it is grouped again: moves are made only in the marked boxes, and the other boxes keep their groups and links from the old build. The result equals a fresh build.
  4. A chunk whose groups came out different drops its merged links and the upper boxes over it, which are built again when next used. Its neighbors keep theirs unless its level 2 groups were numbered anew, since their merged links name those groups by number; that was 1 edit in 40 on the fixture terrain.

  Before any merged links or upper box near a marked chunk is handed out, the marked chunk is grouped again, so a search never mixes old and new numbering.
- **Edits that change nothing for a class** (in the sky, or deep in rock) cost only the check that the rebuilt groups are the same.
- **Opening and closing a door** is a block change like any other: the nav chunk is built again with the door's new state, and the groups come out the same, since whether a door is open isn't part of them. Paths through it are stamped stale, so a creature that can't open doors finds out a door closed on its way and mends its path.
- **Loading** a chunk builds the nav chunks (and groups) of it and of each neighbor whose 26 neighbors are now all loaded. **Unloading** drops them for it and its neighbors, and the links into them.
- **Every level 1 box an edit marks gets a version:** the count of edits and loads when it changed, kept by navigation across all classes. A load or unload stamps its chunk and the chunks around it. A creature reads the count when it asks for a path; each frame it asks whether any place its moves still start from, any cell a long straight walk crosses, or where it ends, was stamped later. So it knows its path is stale before walking into the change. After 65,536 stamps they are all forgotten, and every older path counts as stale once.
- **`ServerWorld` tells navigation** when a chunk has loaded, when one is unloaded, and the block changes of each frame as one batch, with copies of the chunks that changed. A nav chunk is rebuilt whole when any cell its places look at changed: about 0.1 ms.

# Threads

- **The tick thread owns the blocks.** The nav system gets chunks the world never changes afterward: a generated chunk as it is (`ServerWorld` copies a chunk on its first edit), and a copy after each frame's edits. It builds on two low-priority worker threads of its own.
- **A build finishes on the tick thread,** and is kept only if no newer build of the chunk started since and the chunk can still have one.
- **Nav data is immutable once built.** An update makes new groups and links for the boxes it touched and swaps them in, so searches read without locks, as DHPA* recommends.
- **Requests are asynchronous.** A creature's AI asks for a path on a worker and checks each frame on the tick thread whether the answer has come. Until then it keeps following its old path, or waits. A search reads only finished nav chunks, so it needs no lock.
- **Budgets:** worker threads have a fixed share of the cores. They take nav chunk builds first, then searches lowest priority first, where the caller gives the priority (the squared distance to the nearest player, once creatures exist; bots, which are players, use 0). A search that runs past its node limit returns its best partial path, as Baritone's does.

# Following a Path

- **Paths become inputs.** The follower turns the path into the same kind of input a player gives (walk direction, jump, sprint), the way `BotBehavior` already does for bots. Movement stays one system for everyone ([Abilities](../Gameplay/Abilities.md)).
- **The follower lives in Factory-Server, outside `sim`,** so it needn't follow the determinism rules. What it produces is an input, and inputs are where the simulation starts.
- **How it moves:** it heads for the middle of each move's end place in turn. Before a ledge it jumps onto, or an edge it drops off, it slows to a careful walk, so the jump clears the ledge and the fall doesn't carry it past the floor below. It jumps up when its middle is about half a block from the ledge, and jumps a gap from just past the edge, at the speed that carries it across in the jump's air time.
- **Every frame** it asks whether anything ahead on its path was stamped since it asked for the path. If so, it checks the moves ahead against the nav data as it is now: the generator must still make each one from where it starts, and a long straight walk must still be walkable. Moves that still work are kept, so an edit beside the path costs nothing more.
- **Mending:** when a move ahead fails (a new wall, a door that closed), it first searches for a patch from where it stands to a later point on its own path, within 16 blocks and 4,000 places. Only when that fails does it ask for a new path.
- **It asks for a new path** when mending fails, or when it makes no progress for a second and a mend from where it stands didn't help.
- **Walls:** climbing a wall up, it walks into the wall, which climbs it, until it steps over the top. Climbing down, it walks off the edge carefully, backs toward the wall until it touches, then lets go of the keys: touching, it is held and slides down at the climb slide speed, while pressing into the wall would climb it back up.
- **Ladders:** climbing up, it holds jump until its feet reach the place climbed to, steering for it all the while; at the top that pushes it against the wall until it clears the top and steps over. Getting on and going down, it lets go to slide and sneaks to hold on once its feet are at the place, and stops steering once over the ladder, since moving toward its face would climb it. Walking off a ladder, it climbs or holds on to keep its feet level with the floor beside. A climb that ends a path ends hanging anywhere in the ladder's cell.
- **Flying:** it holds the flight button and steers for the middle of each leaf along x and z, rising or sinking toward the leaf's bottom middle cell. A take-off is a flight from the floor. Landing, it flies level until it is within 0.2 m of the place's middle, then sinks until movement lands it. A move into a leaf is reached anywhere in the leaf. When a path ends in a leaf larger than a block, the last flight is aimed at the goal's cell instead, so a creature sent to a point in the air stops there and not anywhere in the leaf. A flier that has stopped in the air, arrived or waiting for a path, keeps holding the flight button and hovers.
- **Swimming:** it steers for the middle of each water leaf along x and z, holding jump to rise and sneak to sink toward the leaf's bottom middle cell, and lets go to sink slowly when level. Swimming out, it swims level to the bank, then holds jump into it, which climbs it out. Walking in water it paces itself at the speed movement gives it there: its swim speed along the bottom, half its walk speed wading.
- **Doors:** a creature that opens doors stops short of a closed door in its next two moves, within 1.6 m of the door's cell, looks at the door and presses the place button, as a player opens one. It waits half a second for the door to open before pressing again, and after four presses leaves it to the follower, which gets stuck and mends. It doesn't close doors behind it.
- **Leaping:** it walks to a quarter block short of its cell's middle, then holds the ability button facing the landing, and in the air steers at the speed that brings it over the landing's middle as its feet come down to the floor.
- **Gliding:** it walks carefully off the edge, then holds the ability button and glides for the landing, letting go of forward once it is over the landing so it sinks onto it.
- **Blinking:** it stops and asks for a teleport to the move's end, then goes on with its path from there.
- **Cooldown teleports:** on the ground, when its teleport is ready, it looks ahead along its path for the move ending within reach of a teleport that saves the most time, at least a second, against walking the path there. It asks for a teleport there and goes on from that move. It counts its own cooldown, and the server checks it too.
- **Its own path:** a creature pushed off its path gets stuck, and the mend it tries then walks it back to its path with a short search, not a new long one.

# Many Agents

- **Shared work:** creatures heading for one goal could share the upper-level search. People head for the same anchors (a bed, the market, the tavern door), so a search run backward from such a goal answers many starts (Factorio's reverse resumable A*), and is kept until a group it crossed changes. It needs each group's incoming links, which aren't kept. The search over groups is under a tenth of a query's time in the scenario runs; the rest is the level 0 refining, which can't be shared. So this waits until many creatures share goals and measurements show it matters.
- **Other creatures are moving obstacles,** not part of the nav data. Each follower claims the places it will enter in the next second (the `Crowd`), and claims again as it starts each move or half a second on. A place goes to the first to claim it, and a claim runs out after a second, so a creature that stops or is gone stops counting. Level 0 searches and mending add half a second to entering a place someone else claimed, so two creatures don't walk into each other or squeeze through one door together.
- **Flow fields** for hordes with one goal (a raid on a village) are a later option over the same levels, not part of the first version.

# Where the Code Lives

- **Factory-Server,** package `com.ikalagaming.factory.server.nav`: nav chunks, profiles, groups and links, searches and the follower.
- **Factory-Core:** block nav shapes and collision kinds, since movement uses the same boxes, and the profile definitions' loader beside the other definitions.
- **Lotomation content:** profiles in `plugins/Lotomation/data/movement/`, and the `climbable`, `unclimbable`, `door`, `road` and `harmful` tags on blocks (tags are shared names, not namespaced).

# Testing

- **Fixture worlds:**
  - Small worlds drawn as text, one layer per block of height, in Factory-Server's test resources. The characters stand for full, air, water, slab, stair, ladder, cobweb, door (open or closed), fire, magma and glass (`unclimbable`).
  - A test block registry, not Lotomation's content.
- **Moves:** one test per move kind and size, such as:
  - a gap one longer than a profile can jump;
  - a ceiling 1/16 too low for a medium body;
  - stairs climbed from the front but not the back;
  - a diagonal past a corner.
- **Oracles:**
  - The hierarchical path is never cheaper than plain A*'s, and it finds a path whenever A* does.
  - The number of levels never changes whether a path is found.
  - Two places in one group are joined by a plain A* path that stays inside the group's box.
  - The reachability answer always matches plain A*'s.
  - After every frame of a seeded random run of edits (one to three blocks a frame, among pillars, pits and floating ledges for long drops), each class's groups and the upper boxes over them equal a fresh build of the same world: `TestEdits`, for medium, large and gargantuan bodies.
  - A bot whose way is walled off mid-walk mends its path and arrives; one walled off from side to side gives up short of the wall (`TestRepair`).
  - Climbing (`TestClimbing`): on a tower only a ladder reaches, only climbers find a way up, and one that won't drop that far climbs down; a bot climbs up and back down; and on generated terrain with ladders up pillars and the wall, search over the levels agrees with plain A*. The random edit runs scatter ladders too.
  - Doors and harm (`TestDoorsAndHarm`): a closed door stops only profiles that don't open doors, and opening it changes no groups; a bot that opens doors presses the place button at a closed door once and walks through, while one that doesn't never arrives; profiles that ignore, barely avoid, strongly avoid or refuse harm cross a magma band or go around it as their costs say; and on generated terrain with magma in the floor and a closed door in the wall's gap, search over the levels agrees with plain A* for each kind of profile, within 2.5% of its cost on average. The random edit runs scatter doors, fire and magma too.
  - Flying (`TestFlying`, `aviary.txt`, a wall and a pillar eight blocks high): air over the floor is in leaves up to a box; a bird takes off, flies and lands where something that doesn't fly has no moves; it flies over the wall and lands on the pillar, where a walker finds no way; sent to a cell in the air, it stops in that cell and hovers; on generated terrain, search over the levels agrees with plain A* for trips to standing places and into the air; and a block set in open sky at every distance from each face of a chunk updates the hierarchy as a fresh build. The random edit runs also run a small class that flies.
  - Wall climbs (`TestWallClimbs`): an `any` climber gets a climb up a stone cliff and none up a glass one, and something that only climbs ladders gets neither; it follows paths up the cliff and down one too high to drop, while one that only climbs ladders finds no way down; and glazing a block high up a tall wall, far above the foot it is climbed from, takes the climb away in the hierarchy as in a fresh build. The random edit runs also run a small class that climbs walls.
  - Special moves (`TestSpecialMoves`, worlds built in the test): a frog leaps a pit three wide and onto a ledge higher than its jump, not five blocks out, and not under a ceiling in the way; a glider glides off a tower to ground further than it drops and finds no way back, and a wall takes the glides beyond it; a blinker blinks into a sealed room and onto its roof, where a walker can't go; a creature with a cooldown teleport plans its path round a chasm by a bridge and teleports across, in under half the walker's time; every leap and glide is replayed through movement; on generated terrain, search over the levels agrees with plain A* for a leaper, a glider and a blinker; and a block set at every distance from each face of a chunk where each kind of move crosses it updates the hierarchy as a fresh build.
  - Swimming (`TestSwimmers`, `pond.txt`, a pond four blocks deep with an island a block above the water): water is in water leaves and its bottom in standing places; a swimmer swims in off the bank, across, and out onto the island, where a walker finds no way; sent to a cell in the water, it swims there; a fish swims across but never onto the bank, and along the bottom at its swim speed; on generated terrain with lakes, search over the levels agrees with plain A* for trips to standing places and into the water; and a block set in deep water at every distance from each face of a chunk updates the hierarchy as a fresh build. The random edit runs also run a small class that swims, among lakes.
- **Every move works in the movement code:** each kind of move the generator makes is replayed through the real movement step from its start place, and must land at its end place within a tolerance. This keeps navigation and movement from drifting apart.
- **Scenarios:**
  - Start and goal pairs on seeded generated terrain, with each pair's optimal cost stored, like the Moving AI benchmark files: Factory-Server's `TestScenarios`, with `nav/scenarios.txt` and a copy of Factory-Core's fixture worldgen data (not Lotomation's) in its test resources. Two worlds 192 blocks across, 60 pairs each.
  - The scenarios report the cost ratio to optimal before and after smoothing, places expanded against plain A*, cold and warm p50 and p99 query time, the search over groups' share of it, reachability time, rebuild time per edit, and memory per chunk.
  - They are `@Tag("slow")`, run by `slowTest`. When moves or costs change, the stored costs go stale and the run fails; it writes fresh pairs when given `-Dnav.scenarios.write=<file>`.
- **In game:** `plugins/Factory-Client/scripts/checks/nav.iks`, run headless (`-Dikala.headless=true`) so nothing moves the player:
  1. It builds a walled concrete arena around the player with `/setblock ~`, and adds a bot in it.
  2. The bot is sent across; a wall with gaps at both ends goes up across its way mid-walk, and it must go around to the goal.
  3. It comes back, the gaps are closed, and it is sent across again: it must stay on its own side.
  4. A ladder goes up the closed wall's near side, and it is sent across once more: it must climb onto the wall and drop down the far side to the goal.
  5. A closed door goes into the wall, and it is sent back: with no ladder on the far side, it must open the door and walk through.
- **Debug view:** `/nav` commands for operators draw lines in the asking player's game, on channels a new set replaces:
  - `/nav path <x> <y> <z>` draws the path from the player, colored by move (walk green, jump yellow, gap magenta, drop blue, climb orange, flight light blue, swimming deep blue, leap lime, glide white, blink purple), with a red line on to a goal it can't reach;
  - `/nav places [radius]` draws a cross at each standing place nearby, cyan where a player fits and grey where not, with a tick as tall as the classes that fit;
  - `/nav clear` removes them.

  Groups, links and creatures' paths join them with the hierarchy. `/bot do <name> goto <x> <y> <z>` sends a bot along a path.

# Performance Targets

Starting targets, to revise after the scenario runs:

- **A nav chunk** builds in under 1 ms on a worker (about 0.1 ms in the first tests). It averages under 8 KB, and uniform chunks (all air, all stone) keep no arrays.
- **Groups and links for one size class** build in under 2 ms per chunk, and an edit's update in under 0.5 ms.
- **A query** across the simulated area takes under 2 ms at p99, including refining its first piece.
- **An edit** reaches the nav data within 100 ms.
- **Paths** cost no more than 10% over optimal before smoothing and 3% after.

Measured by the scenario runs on generated fixture terrain 192 blocks across, warm:
- A query (one piece) takes about 0.75 ms at the median and 2 ms at p99, against 3 to 4 and 19 to 34 ms for plain A* to the goal. Cold, building groups as it goes, p99 is about 5 ms.
- Paths cost 2.6 to 3.2% over optimal on average before smoothing, 11% at worst, and 1.9 to 2.5% after.
- Reachability takes under 0.001 ms at the median.
- An edit's nav chunks and the class's groups and boxes over them rebuild in 0.7 to 1.9 ms at the median, 2 to 5.5 ms at p99, all on one thread. Rebuilding a whole neighborhood of chunks instead took 5.5 to 8.5 ms. An edit regroups about 3.4 chunks in part, 11 of their 64 boxes each; most of what is left is each chunk's fixed cost of regrouping and the upper boxes over it.
- A nav chunk takes 4.3 KB, and one class's groups about 35 KB a chunk, most of it links.
- Air leaves double the time to build nav chunks of generated terrain: 108 chunks in 9.6 ms against 4.8 ms without, about 0.05 ms more a chunk. Every chunk pays it, whether or not anything flies; open sky takes a shortcut and costs nothing more.

# Changes This Needs

- **Harm in movement:** fire is tagged `harmful`, so navigation keeps creatures out of it, but fire does no damage yet, so walking through it costs nothing real. Lava and cactus come later, tagged the same way.
- **Fall damage** with a rule the costs can use (health comes with survival).
- **Creature entities** with bodies and gaits per kind, stepped in world frames ([Creatures](Creatures.md#steps)).

# Steps

None left here.

