---
status: draft
---

# Navigation

How creatures and NPCs find their way through a world players dig up and build over: walking, stepping, jumping, falling, climbing, swimming, flying, and special moves such as a long jump or a teleport, for bodies from a rat to something four blocks across. It is a near-optimal hierarchical pathfinder in the HPA* family, shaped around what Lotomation already has: 1 m blocks and fixed cubic 16^3 chunks. Research is in [Pathfinding](../Prior%20Art/Pathfinding.md). Companion to [Command Frames](Command%20Frames.md), which runs the movement, and [Settlements](../People/Settlements.md#navigation), which decides where people want to go.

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

**In a block file**, `collision` is `"full"` (the default), `"none"`, or boxes in 1/16 m steps within the block's cell, written as the block faces north. A slab is `collision:[N;{from:[I;0,0,0], to:[I;16,8,16]}]`. A block whose state has a `facing` of `east`, `south` or `west` has its boxes turned clockwise (seen from above) to match. `medium` is `"air"` (the default), `"fluid"` or `"thick"`. Movement steps against the same boxes, and walks up anything half a block high or less without a jump.

Next to the kind, tags (shared names, like every tag):

- **Climbable** (`climbable`) for ladders, vines and the like, and may say which faces.
- **Unclimbable** (`unclimbable`) for slick or very smooth blocks (polished stone, ice, glass) that not even `any` climbers can hold.
- **Doors and gates** (`door`, a kind of `openable`). Creatures that open doors pass through at a cost; for the rest a closed door is a wall.
- **Avoid** costs from tags such as `harmful` (fire, lava, cactus): extra cost, or no entry for creatures that care.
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
  - step height (no jump needed);
  - jump height and the longest gap it jumps;
  - how much fall damage it accepts: a drop that hurts costs extra time per point of damage, so a creature takes it only when the way round is much longer. A drop that would kill it is never a move.
- **Climbing:** `none`, `climbable` (tagged blocks only) or `any` (every solid face, ceilings included), and a climb speed.
- **Swimming:** swim speed, or none. Whether it can leave the fluid at all (a fish can't).
- **Doors:** whether it opens doors and gates (people do; animals and zombies don't).
- **Flying:** fly speed, or none.
- **Special moves** split by cooldown ([Abilities](../Gameplay/Abilities.md)):
  - **Without a cooldown** (a frog's long jump, a creature that blinks every step): planned with, as moves of the profile with their reach.
  - **With a cooldown** (a teleport spell): never planned with. The path follower uses one on the spot when it is ready and saves time, such as teleporting across a chasm the path goes around.

  **Why:** a cooldown makes a move's cost depend on when the creature gets there, and costs precomputed per chunk can't know that.
- **Costs:** extra cost per avoid tag and per medium, like Minecraft's path-type penalties, and a discount for roads. The search's estimate uses the cheapest cost per meter the profile can get, discount included, so it never overestimates.

**Costs are time,** in whole milliseconds, which is 1/16 of a command frame (a frame is exactly 16 ms): one block walked at 4.3 m/s costs 233. That lets a swim, a climb and a walk compare fairly, the way Baritone counts game ticks.

- **Moves that follow physics** (falls, jumps) get their cost by stepping the movement code frame by frame, so they come out as whole frames, 16 ms each.
- **Moves at a steady speed** (walking, swimming, climbing) cost distance over speed, with speed-ups and slowdowns from blocks and media applied before rounding.

**Why not whole frames:** a walked block is 14.5 frames. Rounding every move to a frame would add up to half a frame of error per move, a few percent over a long path, enough to tip choices between routes. Milliseconds keep that error under 1% and are still frames, just in sixteenths.

**Profiles are few:** a world has a handful (a person, a critter, a spider, a fish, a bird, a big beast), and many creature kinds share one. Graph data per profile is built only for profiles that something nearby uses.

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

- **Tiny** gets through half-block gaps that shaped blocks leave, such as under a slab or between fence posts.
- **Footprints** are anchored by one rule for every class: odd widths centered on the cell, even widths with the cell at the low corner.
- **Clearance:** each place stores the largest class that fits there, as in HAA*. The classes nest (a place a large fits, a medium fits too), so one small number per place covers all six.
- **Big bodies on rough ground** rest on the highest floor under their footprint, as the movement code's box does, and need at least one support under it.

# The Graph

## Places

The nodes. Each place is a cell plus how the body is held there:

- **Standing:** on a floor, with the floor height in 1/16 m and the largest class that fits. A creature may stand in fluid shallower than its class box is tall: a medium creature wades through water one block deep, while a small one, one block tall, has to swim it.
- **Clinging:** on a climbable face, or for `any` climbers on any solid face (walls and ceilings), with the face.
- **Volume:** in a fluid or in the air, for swimmers and fliers.

Most cells are none of these (solid rock, open sky), so places are stored sparsely per chunk.

## Moves

The edges. One generator makes them from a place and a profile:

| Move | Rule |
| --- | --- |
| Walk | To one of 8 horizontal neighbors. Rise and drop within step height, using the nav shape's rise for the side entered. A diagonal needs both side cells clear for the body, so it never cuts a corner. Wading is walking, slower |
| Jump up | Rise up to the jump height, with headroom above the start |
| Jump gap | Across 2 up to the profile's gap length in 8 directions, the arc checked against the cells it passes |
| Drop | Off an edge to the first floor below. Free within the safe height, then costlier with the damage it does; one that would kill the creature at full health is never made. Landing in a fluid does less damage |
| Climb | Along climbable faces; for `any` climbers, onto any solid face that isn't unclimbable, walls and ceilings included, and over edges between them. A climber that stops holds on |
| Swim | 26 directions within fluid; out onto a floor at the surface |
| Fly | Through air volume; take off from and land on standing places |
| Special | A move from an ability without a cooldown, such as a long jump within its reach |

Jumps, drops and special moves make the graph far more connected than a grid, and they make it **directed**: a creature can drop down a ledge it can't jump back up. Both matter below.

# Hierarchy

The levels follow the chunks: an octree over chunks.

- **Level 0** is the places and moves above. They are built inside one chunk when a search needs them and thrown away after.
- **Level 1** is one chunk.
  - **Transitions:** where moves cross the chunk's faces.
    - Walkers and climbers cross a face along a strip. HPA*'s rule fits a strip: one transition in the middle of a run under 6 cells, one at each end of a longer run.
    - Swimmers and fliers cross whole patches. Each connected patch gets one transition, and a big patch is split into 8 x 8 tiles.
  - **Long moves:** jumps and drops that leave the chunk, perhaps several chunks down, are transitions too.
  - **Costs:** inside the chunk, the cost between every pair of its transitions comes from a search confined to the chunk. Costs are kept one way per direction, since the graph is directed.
- **Level 2 and up** group 2 x 2 x 2 of the level below, keeping only transitions on the group's outer faces, with costs from searches over the level below. About five levels (16, 32, 64, 128 and 256 m) cover the simulated area.
- **Swimmers and fliers** search an octree of free space per chunk at level 0, the way Warframe's flight does, so open sky and deep water are a few big leaves, not thousands of cells. Each octree node keeps the smallest clearance in it.

**Shared and per profile:**
- **Shared by every profile:** the nav chunk, meaning the summary of a chunk's blocks (each cell's kind, medium and nav shape, the places, and their clearance). It is built once per chunk.
- **Per profile:** transitions and costs, because moves differ per profile. A profile's levels are built when a creature using it needs them, and dropped when no creature nearby uses it.

**Why per profile and not HAA*'s one annotated graph:** HAA* annotates edges with a capability set and a clearance. Lotomation's profiles also differ in numbers (jump height, gap length, safe drop), and every new number multiplies the annotations. A few profiles built on demand stay small and exact.

**Reachability:** each level keeps component ids, so "can't possibly get there" is answered without searching (RimWorld, Dwarf Fortress, Factorio). Because moves are one-way, matching ids only say a path might exist; different ids say it can't. The search settles the rest.

# Queries

- **Short trips:** start and goal in the same or neighboring chunks, or under about 24 blocks apart, use plain A* at level 0 (HPA* loses there).
- **Longer trips:**
  1. Check reachability.
  2. Connect the start and the goal to their chunk's transitions, with one confined search each.
  3. Search from the top level down.
  4. Refine only the next piece or two into level 0 moves (PRA*). The rest is refined as the creature walks.
- **Shared goals:** goals are shared and cached. People head for the same anchors (a bed, the market, the tavern door), so a goal's connection to its chunk is kept until that chunk changes.
- **Smoothing:**
  - Walkers pull the path straight wherever the straight line keeps a walkable floor and room for the body.
  - Swimmers and fliers use Lazy Theta* through the volume octree.
- **Hurting drops at current health:** precomputed costs assume full health. When a path is refined, a drop that would kill the creature at its current health is refused and that piece is searched again without it.
- **Failure:** when the goal can't be reached, the result says so and gives the closest reachable place. [Settlements](../People/Settlements.md#navigation) turns that into a story, not a stuck NPC.
- **Unloaded chunks** count as solid, as they do for movement. A path never leaves the loaded area.

# Edits and Streaming

- **A block change dirties every chunk whose moves could pass through it,** not only its own:
  - neighbors within the largest body width (clearance);
  - neighbors within the longest jump gap;
  - chunks above within the longest safe drop (drops landing on it).

  The margins come from the profiles in use.
- **A dirty chunk** gets a new nav chunk, then its level 1 data for each live profile, then its parents up the levels. The parents are rebuilt once per batch, not once per change.
- **Loading** a chunk builds its nav chunk. **Unloading** drops it and dirties its neighbors' transitions.
- **Every nav chunk has a version.** A path remembers the versions it crossed, so a follower knows its path is stale before walking into the change.
- **Hooks this needs in `ServerWorld`:** chunk loaded, chunk unloaded, and the block changes of each frame as a batch.

# Threads

- **The tick thread owns the blocks.** The nav system gets immutable chunk copies (`ServerWorld` already copies a chunk on its first edit) and builds on its own worker threads (`PluginThreads`).
- **Nav data is immutable once built.** A rebuild makes a new version and swaps it in, so searches read without locks, as DHPA* recommends.
- **Requests are asynchronous.** A creature's AI asks for a path and gets the answer back on the tick thread a frame or more later, through `post`. Until then it keeps following its old path, or waits.
- **Budgets:** worker threads have a fixed share of the cores. Requests are served nearest-to-a-player first. A search that runs past its node limit returns its best partial path, as Baritone's does.

# Following a Path

- **Paths become inputs.** The follower turns the path into the same kind of input a player gives (walk direction, jump, sprint), the way `BotBehavior` already does for bots. Movement stays one system for everyone ([Abilities](../Gameplay/Abilities.md)).
- **The follower lives in Factory-Server, outside `sim`,** so it needn't follow the determinism rules. What it produces is an input, and inputs are where the simulation starts.
- **Every frame** it checks the next few moves against the real blocks.
- **It asks for a new path** when the next move fails, when a crossed chunk's version changed, or when it makes no progress for a second.
- **Its own path:** a creature pushed off its path walks back to the nearest point with a short search, not a new long one.

# Many Agents

- **Shared work:** creatures heading for one goal share its connection to the chunk and the upper-level search. A search run backward from the goal can answer many starts (Factorio's reverse resumable A*).
- **Flow fields** for hordes with one goal (a raid on a village) are a later option over the same levels, not part of the first version.

# Where the Code Lives

- **Factory-Server,** package `com.ikalagaming.factory.server.nav`: nav chunks, profiles, the hierarchy, searches and the follower.
- **Factory-Core:** block nav shapes and collision kinds, since movement uses the same boxes, and the profile definitions' loader beside the other definitions.
- **Lotomation content:** profiles in `plugins/Lotomation/data/movement/`, and the `climbable`, `unclimbable`, `door`, `road` and `harmful` tags on blocks (tags are shared names, not namespaced).

# Testing

- **Fixture worlds:**
  - Small worlds drawn as text, one layer per block of height, in Factory-Server's test resources. The characters stand for full, air, water, ladder, slab, stair and cobweb.
  - A test block registry, not Lotomation's content.
- **Moves:** one test per move kind and size, such as:
  - a gap one longer than a profile can jump;
  - a ceiling 1/16 too low for a medium body;
  - stairs climbed from the front but not the back;
  - a diagonal past a corner.
- **Oracles:**
  - The hierarchical path is never cheaper than plain A*'s, and it finds a path whenever A* does.
  - The number of levels never changes whether a path is found.
  - After a seeded random run of edits, the changed nav data equals a fresh build of the same world.
- **Every move works in the movement code:** each kind of move the generator makes is replayed through the real movement step from its start place, and must land at its end place within a tolerance. This keeps navigation and movement from drifting apart.
- **Scenarios:**
  - Start and goal pairs on seeded generated terrain (fixture worldgen data, not Lotomation's), with each pair's optimal cost stored, like the Moving AI benchmark files.
  - The scenarios report the cost ratio to optimal, nodes expanded, p50 and p99 query time, rebuild time per edit, and memory per chunk.
  - They are `@Tag("slow")`; timing runs are a separate measure task.
- **In game:** a check script like `bots.iks`:
  1. A bot walks to a goal around a wall.
  2. A `/setblock` wall blocks its route mid-walk.
  3. It must find the way around, or report no path when there is none.
- **Debug view:** `/nav` commands for operators that draw places, transitions and a creature's path as lines in the asking player's game.

# Performance Targets

Starting targets, to revise after the scenario runs:

- **A nav chunk** builds in under 1 ms on a worker. It averages under 8 KB, and uniform chunks (all air, all stone) share one constant.
- **Level 1 for one profile** builds in under 2 ms per chunk.
- **A query** across the simulated area takes under 2 ms at p99, including refining its first piece.
- **An edit** reaches the nav data within 100 ms.
- **Paths** cost no more than 10% over optimal before smoothing and 3% after.

# Changes This Needs

- **Block changes carry state:** `BlockChanges` sends only block names, so a turned stair placed during play reaches clients facing north.
- **The `harmful` tag** for fire, lava and the like.
- **Doors and gates** as blocks that open and close (not in the game yet).
- **Fall damage** with a rule the costs can use (health comes with survival).
- **Movement:** swimming, climbing (ladders, and surfaces for `any` climbers), and flight for creatures. Also bodies sized per entity, and movement numbers per creature kind, which answers the [Command Frames](Command%20Frames.md#open-questions) question about where movement numbers live.
- **World frames** with creature entities ([Command Frames](Command%20Frames.md#steps), step 2).
- **`ServerWorld` hooks** for loaded, unloaded and changed chunks.

# Steps

1. **Nav chunks:** places and clearance for the six sizes, built from chunk copies on workers, with the `ServerWorld` hooks, and the rebuild-equals-fresh-build test.
2. **Walking at level 0:**
   - profiles, and plain A* with walk, jump, gap and drop moves;
   - the move-replay test and the fixture tests;
   - a bot behavior that walks to a goal, the first user;
   - the `/nav` debug lines.
3. **The hierarchy:** level 1 transitions and costs, the levels above, refinement, reachability ids, shared goals, the scenario runs and the A* oracle.
4. **Edits in the running game:** dirty margins, versions, repathing and budgets, and the in-game check script.
5. **Climbing:** climbable blocks, then any-surface climbers.
6. **Swimming and flying:** volume octrees per chunk, take-off and landing, Lazy Theta*.
7. **Special moves:** cooldown-free abilities as profile moves, and the follower using cooldown abilities on the spot.

