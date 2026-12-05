---
status: reference
---

# Pathfinding

How games and papers find paths for creatures and people in big, editable 3D worlds, and what that means for Lotomation. Research for NPC and creature navigation ([Settlements](../People/Settlements.md#navigation), [Daily Life](../People/Daily%20Life.md)). Mechanisms are worth borrowing; nobody's code is.

Points from closed games come from talks, blogs and modding docs; where nothing is public it says so. The GDC Vault talks needed a login, so only their abstracts were read.

# The Papers

## HPA* (Botea, Müller, Schaeffer 2004)

- **Idea:** cut the grid into square clusters. Each maximal free stretch of a shared cluster border is an *entrance* with one or two *transition* points (one under width 6, else one at each end). Each transition is a node on both sides, joined by an inter-edge. Inside a cluster, every pair of border nodes that can reach each other gets an intra-edge whose cost is the best path confined to the cluster. Higher levels group 2x2 clusters and keep only the nodes on the bigger borders.
- **Query:** insert start and goal as temporary nodes (search to every border node of their cluster), A* on the top level, then refine one cluster at a time and smooth.
- **Numbers:** about 10x fewer nodes than A* on 120 Baldur's Gate maps, paths 5-6% too long before smoothing and under 1% after. Cluster size 10 was best; at 30, inserting start and goal cost more than the search. A* still wins on short paths.
- **Edits:** rebuild only the changed cluster's edges and those of the clusters around it, then the enclosing higher levels. Refine lazily and replan when the next piece fails.
- **Memory:** level 1 added under 9% to the base graph. The worst case is about n^2 intra-edges per n x n cluster.
- **Limits:** 2D, one agent size, no move types. Inserting start and goal grows with each level.

The reference C++ code (University of Alberta library) is a useful test oracle ("HPA* must never beat A*"), but don't copy its details: diagonal moves may cut a blocked corner, "no path" is a cost of 10000, the reachability DFS gives up past depth 10000, arrays are fixed at 1M cells, and smoothing only casts 8 compass rays.

Source: [HPA* paper](https://webdocs.cs.ualberta.ca/~mmueller/ps/hpastar.pdf).

## Successors

| Method | What it adds | Edits at runtime? |
| --- | --- | --- |
| **HAA*** (Harabor, Botea 2008) | Abstract edges annotated with (capability set, clearance), so one graph serves many agent sizes and terrain abilities | Yes, per cluster |
| **PRA*** (Sturtevant, Buro 2005) | Abstract path first, refine only the next piece; planning and moving interleave | Yes |
| **DHPA*/SHPA*** (Kring et al. 2010) | Stores next-hop tables; up to 10x faster than HPA* for more memory. DHPA* handles edits, SHPA* doesn't. Terrain read-only during search, which helps threads | DHPA* yes |
| **HPA* enhancements** (Jansen, Buro 2007) | Edits stay local to the changed sectors | Yes |
| **Hierarchical Theta*** (van Elswijk 2013) | Theta* in all three steps of HPA*; 4% over Theta* paths for half of HPA*'s node visits | Not studied |
| **JPS / JPS+ / JPS-3D** | Skips symmetric paths on uniform-cost grids; JPS-3D (2022) is optimal on 26-connected voxels without corner cutting | JPS yes, JPS+ no (precomputed) |
| **Contraction hierarchies, subgoal graphs** | The fastest queries on static maps | No: heavy preprocessing |

JPS needs uniform cost, so it suits open flight better than walking with per-block costs and move types. Contraction hierarchies and subgoal graphs assume a map that doesn't change, which rules them out.

Sources: [HAA*](https://users.cecs.anu.edu.au/~dharabor/pathfinding.html), [true clearance](https://harablog.wordpress.com/2009/01/29/clearance-based-pathfinding/), [PRA*](https://mlanthology.org/aaai/2005/sturtevant2005aaai-partial), [DHPA*](https://ojs.aaai.org/index.php/AIIDE/article/view/12397), [HPA* enhancements](https://cdn.aaai.org/ojs/18791/18791-52-22495-1-10-20210929.pdf), [JPS-3D](https://ojs.aaai.org/index.php/SOCS/article/view/21762), [subgoal graphs and CH](https://www.ijcai.org/proceedings/2018/209).

## 3D and Octrees

- **3D flight with an octree** (He, Hung 2016): an octree split down wherever it touches geometry, with A*, Theta* or Lazy Theta* over the leaves or their corners. A* paths were 21-27% too long; Theta* and Lazy Theta* within 5%, Lazy Theta* about 2x faster. Neighboring leaves at most one level apart keeps paths short in open space. Precomputed connected components reject unreachable goals. Clearance came from inflating geometry per radius, so one octree per size.
- **Warframe's flight** (Brewer, Game AI Pro 3 ch. 21): a sparse voxel octree stored per layer in Morton order, leaves as 64-bit masks of 4x4x4 voxels, 32-bit links (layer, node, subnode). A weighted heuristic with node-size compensation is at least 10x faster than plain A* but not optimal; a plain 3D JPS was 10x slower. Hierarchical search over the octree was left for later, because it needs face-to-face traversal data per node.
- **Walkers and fliers use different structures** almost everywhere: a surface graph or navmesh for walkers, a volume for fliers (Havok sells them as two products).

Sources: [Warframe flight](https://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter21_3D_Flight_Navigation_Using_Sparse_Voxel_Octrees.pdf), [GDC 2015 talk](https://gdcvault.com/play/1022017/Getting-off-the-NavMesh-Navigating), [Havok Navigation](https://www.havok.com/havok-navigation/).

# Games

## Minecraft

- Plain A* per block, bounded to a short range; no hierarchy.
- **Node evaluators per movement kind:** walk, amphibious, fly, swim, and special ones for goats and ravagers. Each carries the mob's width, height and depth plus flags (open doors, pass doors, float, walk over fences).
- **Costs:** each path type (water, fire, danger, door, fence) has a malus, -1 meaning impassable; mobs override them (water is 8 by default; the turtle and frog change it).

Sources: [NodeEvaluator](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.21.x-neoforge/net/minecraft/world/level/pathfinder/NodeEvaluator.html), [Mob AI](https://minecraft.wiki/w/Mob_AI).

## Baritone (Minecraft bot)

The best public model of moving like a player through blocks.

- **Cost unit is game ticks:** a walked block costs 20/4.317 ticks, a sprinted one 20/5.612. Falls come from a table built by simulating gravity tick by tick; a jump costs fall(1.25) - fall(0.25). Impassable is 1,000,000.
- **Moves as classes:** traverse, ascend, descend, diagonal, fall, parkour (1-3 block gaps), pillar, ladder and vine.
- **Segments:** the next segment is planned while walking the current one. A search ends on a time limit, or once its best node has sat on the edge of loaded chunks 50 times. With no full path it goes to the best partial goal at least 5 blocks away, trying several cost weightings.
- Pathing on its own thread; chunks cached at 2 bits per block (air, solid, water, avoid).

Sources: [ActionCosts](https://github.com/cabaletta/baritone/blob/master/src/api/java/baritone/api/pathing/movement/ActionCosts.java), [features](https://github.com/cabaletta/baritone/blob/master/FEATURES.md).

## Factorio

- Each 32x32 chunk is split into connected components, and each component is one abstract node. Component ids are stored only on the chunk's edge tiles.
- Only tiles (land, water) count; buildings don't, so placing buildings never touches the abstraction and the low level walks around them.
- The abstract search runs backward from the goal (Reverse Resumable A*) and becomes the low-level search's heuristic, reused across requests.
- A node budget per tick.

Sources: [FFF #317](https://direct.factorio.com/blog/post/fff-317), [FFF #117](https://direct.factorio.com/blog/post/fff-117).

## RimWorld and Dwarf Fortress

- **RimWorld:** a flood-filled area index rejects unreachable targets without running A*; a full rebuild took about 5.5 ms on 200x200 in 2013, so it went local. Later versions have 12x12 regions grouped into rooms *(community docs)*, and 1.6 multithreads and batches path requests.
- **Dwarf Fortress:** A* with traffic costs, plus a 16-bit connectivity group per walkable tile. Floods force a full recompute and lag, which shows why the update has to be local.

Sources: [RimWorld reachability](https://ludeon.com/blog/2013/07/reachability-at-last), [RimWorld regions (community)](https://devizomb.github.io/Rimworld-Internals/themen-en/ri-11-region-system.html), [DF path](https://dwarffortresswiki.org/index.php/Path), [DF flood bug](https://dwarffortressbugtracker.com/view.php?id=12894).

## Castle Story

From the GDC 2018 talk "Hierarchical Dynamic Pathfinding for Large Voxel Worlds" ([abstract](https://gdcvault.com/play/1025151/contactUs), behind the Vault login): hierarchical pathfinding on deformable voxel islands of up to about 1M walkable voxels. The closest shipped match to Lotomation.

- **Voxels:** walkable voxels have an exposed top face; the rest (inside a wall) aren't nodes. Neighbor links between walkable voxels include climbing and hopping down, and needn't be symmetric.
- **Building the hierarchy:**
  1. Cut the world into a coarser grid.
  2. In each grid cell, flood-fill the nodes into groups of connected nodes, each group becoming a parent node. A group never leaves its cell and never mixes link permissions; when in doubt it stays split.
  3. Parent links are the children's links that leave the group.
  4. Repeat for L levels.
- **Updating:** recreate the nodes of changed voxels (pooled), rebuild links to and from them, regroup in their cells, rebuild parent links (a table from grid position to parent nodes finds the neighbors), and carry the change up the levels. Nodes carry a birth timestamp and paths a timestamp, so stale ones are detected.
- **Representative child:** each parent picks one child; following them down gives a representative voxel. A parent link's cost is the sum of the costs between representative children, and the estimate to the goal is measured from the representative voxel.
- **Search rules:**
  - stop early: nodes get finer near the goal, staying smaller than the distance to it; with several goals, the nearest counts;
  - be pessimistic: no false positives; look inside nodes that hold dynamic obstacles (doors), using an obstacle count per node to skip the rest;
  - converge quickly: don't expand children of a node already expanded.
- **Permissions** (workers climb some blocks, nobody climbs what's too high) are a bit mask on links, filtered during A*.
- **Path unrolling:** characters walk while the next two or three nodes are refined, which spreads the cost over the walk.
- **Path mending:** a short search patches a broken path back onto itself within a distance limit. Cells other agents are about to enter get a penalty; agents are dynamic obstacles to each other.
- **Cheap cases:** reachability only (no path kept), a plain queue instead of a priority queue, no dynamic obstacle tests, an iteration cap, a fixed volume, a limit on path length.
- **Flexibility:** fallback paths to intermediate destinations, finer nodes near the goal and where costs are tuned, and costs that depend on position (diagonals) or gameplay (fear markers).

## Others

- **Vintage Story:** plain A* over blocks, testing the entity's collision box at each node; `stepHeight`, `maxFallHeight`, a 9999-node limit, fluids cost extra, over 10000 is impassable. [AStar.cs](https://github.com/anegostudios/vsessentialsmod/blob/master/Entity/Pathfinding/Astar/AStar.cs).
- **7 Days to Die:** destructible terrain makes zombies recompute constantly ([dev diary](https://devtrackers.gg/7-days-to-die/p/cf003831-alpha-21-dev-diary)); a shared pathing map is claimed only by modders.
- **Not public:** Hytale, Teardown, Valheim, Satisfactory, Space Engineers (only that NPCs will path on moving grids), Colony Survival, Terraria, Starbound.

# Navmeshes

- **Recast/Detour** bakes the agent into the mesh: floor-to-ceiling height, step height and radius. The tile cache rebuilds changed tiles, up to 64 per update. Unreal and Unity keep one navmesh per agent type.
- **Links for special moves:** Unity's NavMeshLink has an agent type, an area (auto links get "Jump"), a cost and a direction. Unreal 5.5 can generate jump-down links along navmesh borders, which costs CPU per edge.
- **On voxel terrain** the Godot voxel tools say there is no general solution yet for dynamic voxel navigation. On a 1 m grid the block cells already are the walkable surface; Recast would voxelize geometry that is already voxels, and keep its rebuild cost and one mesh per size.

Sources: [rcConfig](https://recastnav.com/structrcConfig.html), [NavMeshLink](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshLink.html), [Unreal auto links](https://dev.epicgames.com/documentation/unreal-engine/automatic-navigation-link-generation), [voxel tools](https://voxel-tools.readthedocs.io/en/latest/navigation/).

# Agent Sizes

- **Clearance:** "true clearance" grows a square from each cell until it hits something; it is complete for every size, unlike distance-to-nearest-obstacle (brushfire), which wrongly fails some bottlenecks. Clearance is per capability set, which multiplies storage.
- **One graph or many:** HAA* annotates one graph with (capability, clearance); navmesh engines build one per size. Annotation is cheaper when sizes are few.

# Many Agents

- **Flow field tiles** (Supreme Commander 2, Planetary Annihilation): sectors and portals for the high-level path, a flow field per sector for hundreds of units sharing a goal. Big units force the field to be redone. [Game AI Pro ch. 23](https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter23_Crowd_Pathfinding_and_Steering_Using_Flow_Field_Tiles.pdf).
- **Budgets and threads:** Baritone uses a thread and a time limit, Factorio a node budget per tick, RimWorld batches. Searches must read terrain that doesn't change under them.

# Testing

- **Benchmarks:** the [Moving AI](https://movingai.com/benchmarks/) grid sets and the [Warframe voxel set](https://www.movingai.com/benchmarks/voxels.html), whose scenarios store the optimal length. The [2023 voxel sets](https://thomasnobes.github.io/files/voxel_benchmarks_for_3d_pathfinding_sandstone_descent_and_industrial_plants.pdf) add Sandstone, Descent (corridors and mine shafts, closest to caves) and Industrial Plants; most Warframe maps are too easy to tell methods apart (median heuristic error 1.007).
- **What to measure:** path cost against A* (the suboptimality ratio), nodes expanded, latency percentiles, and rebuild time per edit.
- **Oracle:** a hierarchical path never beats A*'s, and gets the same answer for any number of levels (up to ties).

# What This Means for Lotomation

- **Boxes can follow chunks.** Cubic 16^3 chunks are fixed and aligned, so the levels can be boxes inside a chunk, then the chunk, then 2x2x2 of the one below: an octree over chunks, with box lookup by shifting coordinates.
- **Groups, not transitions.** HPA*'s rule of one or two transitions per border stretch doesn't carry over to a 16 x 16 chunk face, which can hold many separate free patches, and its pairwise searches inside a cluster are costly to redo on every edit. Connected groups per box as nodes (Factorio, Castle Story) keep the node count bounded and the update a flood fill.
- **Nodes are standing places, not air.** Walkers need floor, headroom and width; only fliers and swimmers use the volume.
- **Moves are edges.** Walk, step, jump, fall, climb, swim, and abilities such as long jump or teleport are edge kinds made by one generator from a movement profile, as Baritone and Minecraft do. Jumps and falls make the graph more connected than a grid, and an edge can cross a chunk border, so it can be an entrance too. A block edit then dirties every chunk within the longest move's reach, not just its own.
- **Costs in time** (Baritone's ticks), so walking, swimming and climbing compare fairly, with a heuristic based on the fastest move per meter.
- **Few size classes, requirements on links:** clearance per place (HAA*), a graph per size class in use, and abilities as one requirement per link filtered at search time (Castle Story's permissions), so profiles share a class's graph.
- **Reachability first:** groups formed only from two-way moves are strongly connected, so the same group means reachable, and a small top-level search answers the rest before any full search (RimWorld, Dwarf Fortress, Factorio, Castle Story).
- **Refine as you go** (PRA*, Baritone segments): the world streams, so a long path is an abstract route plus the next refined piece, replanned when a piece fails.
- **Fliers later and separately:** a sparse voxel octree in Warframe's layout fits cubic chunks.
- **Plain A* stays:** for short trips and as the correctness oracle.
