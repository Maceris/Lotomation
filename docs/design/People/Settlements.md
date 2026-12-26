---
status: idea
---

# Settlements

Where people live: cities, towns, villages, hamlets, and the lone places between them. Part of [People](People.md). Built on [Features and Structures](../World%20Generation/Features%20and%20Structures.md), which already plans settlement sites, roads and cities that expand in levels; this note adds what the people need from them.

**Core rule: a settlement is a structure that also knows who lives in it.** Its plan says where the dwellings, workplaces and public places are, and [Population](Population.md) fills them. The blocks are stamped by chunks exactly as any structure; nothing about people changes how worldgen works.

# Kinds

| Kind | People | Across, with fields and outskirts | Placed by | Has |
| --- | --- | --- | --- | --- |
| **City** | 10,000 to 30,000 | 3 to 6 km, a dense core of 1 to 2 km | Networks site, its own tier | Districts, walls and gates, markets, guilds, a newspaper, a post, a garrison, temples |
| **Town** | 1,000 to 3,000 | 1 to 2 km, a dense part of about 1 km | Structure set, joined to its neighbors by roads ([Roads](../World%20Generation/Roads.md)) | A main street, a market, an inn, a smithy, a notice board, a post, maybe a printer |
| **Village** | 100 to 500 | 0.5 to 1 km, at most 1.5 km | Structure set, joined to its neighbors by roads ([Roads](../World%20Generation/Roads.md)) | Farms, a well, a shrine, a tavern or a headman's house |
| **Hamlet** | 10 to 60 | About 100 m | Structure set | A few houses, one trade |
| **Road stop** | 5 to 100 | Up to a few hundred meters | Along major roads | Inns, waystations, forts, toll bridges |
| **Lone place** | 1 to 6 | One building and its yard | Structure set, away from roads | Hunting cabins, hermitages, mills, lighthouses, shrines, mines |
| **Camp** | 10 to 60 | A clearing or a cave | Structure set, hidden | Bandit camps, smugglers' caves, a hunting party's camp |

The extents follow common tabletop sizes (a hamlet about 100 m, a village up to 1.5 km, a town about 2 km, a city about 6 km), counting the fields, outskirts and estates around the built-up part. The populations are what fits the built-up part at 1 m blocks and what the spacing below can hold without filling the countryside ([Checking the Numbers](#checking-the-numbers)).

- **Most people are never more than a count.** A city of 30,000 is about a hundred districts, and a district's households are only made when someone looks there ([Levels of Detail](Population.md#levels-of-detail)). A player walking one street makes a few hundred people at most.
- **Few are somebody.** Shadows of Doubt's cities hold a few hundred citizens and feel full because everyone in them is somebody. Here, most of a city's people are sketches and schedules, and the people who matter (notables, the ones with ties and quests) are a small share in any district.

# Spacing

The world option `settlements` ([World Options](People.md#world-options)) has four values. The distances are set by travel on foot, since players walk the land a tabletop game skips over: in `normal`, a player can run to the next town in about 20 minutes and to the next city in about an hour, and vehicles make it much quicker.

| Kind | `sparse`: apart | `normal`: apart | `dense`: apart |
| --- | --- | --- | --- |
| Village | 4 to 8 km | 2 to 4 km | 1.5 to 3 km |
| Town | 15 to 30 km | 5 to 10 km | 2.5 to 5 km |
| City | None | 15 to 30 km | 10 to 20 km |
| Road stop (inn, waystation, fort) | Every 8 to 15 km along a major road | Every 4 to 8 km between towns and cities | Every 3 to 5 km between cities |
| Hamlets, lone places, camps | Lone places about as often as normal, fewer hamlets | Scattered between, a few per village spacing | Twice as many |

`none` generates no people at all: no settlements, road stops or camps (ruins and abandoned places can stay, as structures).

- **What builds so far follows the option:** each set of places people live gives its spacing for `sparse` and `dense` ([Settlements Option](../World%20Generation/Generation%20Data%20Format.md#settlements-option)), roads change their greatest length with it, and `none` leaves out those sets and every road that joins them. It is picked under New Game and saved with the world; a world type can still place its own.
- **Roads in `sparse` often aren't built:** towns are far enough apart that most pairs have sea or mountains no road finds a way through.

- **Travel times** at mid spacing, sprinting at 5.6 m/s and walking at 4.3 m/s ([Command Frames](../Simulation/Command%20Frames.md)):

  | Trip | `sparse` | `normal` | `dense` |
  | --- | --- | --- | --- |
  | Next village | 6 km: 18 min sprinting, 23 walking | 3 km: 9 min, 12 | 2.25 km: 7 min, 9 |
  | Next town | 22.5 km: 67 min, 87 | 7.5 km: 22 min, 29 | 3.75 km: 11 min, 15 |
  | Next city | None | 22.5 km: 67 min, 87 | 15 km: 45 min, 58 |

  A vehicle at 30 m/s, about the fastest that streaming may allow ([Open Questions](#open-questions)), reaches a `normal` town in 4 minutes and a city in 12.
- **Each kind is its own placement layer** in Networks ([Networks](../World%20Generation/Features%20and%20Structures.md#networks)), with cells about its spacing and thinned by spacing like forests: cities first, then towns kept away from cities, then villages kept away from both. Any chunk can list the sites near it without generating anything, as now.
- **Road stops belong to roads.** A major road places its stops along its route by distance, from `hash(seed, road)`, so both ends and every chunk along it agree. What a stop is comes from where it falls: an inn at a crossing, a toll house by a bridge, a fort at a pass, an inn or waystation elsewhere ([Stops](../World%20Generation/Roads.md#stops)). Forts near borders and bandit country wait for factions.
- **Sparse is a frontier:** no cities, a town over an hour's run away, villages spread out, and major roads only between towns, so road stops are few. Lone places stay about as common as in normal, since they are what make empty land worth exploring. Without cities there are no newspapers beyond a town's printer and no city-only guilds, so news travels slowly.
- **Dense doesn't halve cities.** Villages and towns come about twice as close, but cities only to 10 to 20 km: a 6 km city closer than that would run into the next, and anything under a few kilometers apart is one city. The tie numbers ([How Many Ties](Population.md#how-many-ties)) are scaled per level so a person still has about the same number of ties; denser worlds spread them over more places.
- **Other world types set their own.** A world type can bring its own settlement layers, such as an endless city, the way some world types are only floating islands. That is a world type, not a `settlements` value; normal worlds have distinct cities with country between.

## Checking the Numbers

Rough calculations that the sizes, the spacing and 1 m blocks fit together. The assumptions:

- **Households average about 2.2 adults** ([Adults Only](Population.md#adults-only)), so a settlement has more, smaller households than a real one with children.
- **Buildings are roomier than real ones.** With 1 m blocks, a bed is 1 by 2 blocks, a door 1 by 2, and a room needs 3 blocks of headroom for a 1.8 m person with a jump of 1.3 m, so a story is 4 blocks floor to floor. A cottage for two is about 7 by 9 blocks.
- **Built-up density:** about 30 people per hectare in villages, which have gardens; 60 in towns; 100 in city cores, where a building holds two or three households over several stories. That includes streets, markets, workshops and public places.
- **The day** is the proposed 60-minute cycle with 45 minutes of daylight ([Day Length](#day-length)), and people walk at 4.3 m/s.

### Built-Up Parts

| Settlement | Households | Built-up area | Across | Walk across |
| --- | --- | --- | --- | --- |
| Village of 100 | 45 | 3 ha | 200 m | 1 min |
| Village of 500 | 230 | 17 ha | 450 m | 2 min |
| Town of 1,000 | 450 | 17 ha | 450 m | 2 min |
| Town of 3,000 | 1,400 | 50 ha | 800 m | 3 min |
| City of 10,000 | 4,500 | 100 ha | 1.1 km | 4.5 min |
| City of 30,000 | 13,600 | 300 ha | 2 km | 8 min |

- **They sit inside the extents** in [Kinds](#kinds): fields, pasture and outskirts fill the rest. At about a hectare of farmland per person a village of 500 would need fields out to 1.3 km, more than the extent allows, so worldgen draws a ring of fields a few hundred meters wide and the rest of the village's food is abstract, as is a city's, which its hinterland supplies.
- **Extents fit the spacing:** in `normal`, the nearest village is at least 2 km away and its lands at most 1.5 km across; two 6 km cities 15 km apart leave 9 km of country between them.
- **A city of 30,000 is thousands of buildings,** about 12,000 chunk columns. Its districts (about a hundred, each about 170 m square) expand only as players come near, and it will be seen from afar, so it needs the far-away look structures already get from LOD.

### Crowds and the Active Budget

How many people are near a player decides whether the active budget ([Simulation Levels](Daily%20Life.md#simulation-levels)) of 64 to 128 holds. Most people are indoors at any time, which needs no entities until a player goes in; say a quarter are outside.

| People per hectare | Within 64 m | Outdoors | Within 96 m | Outdoors |
| --- | --- | --- | --- | --- |
| 330 (the most crowded medieval cities) | 425 | 105 | 955 | 240 |
| 190 (packed city) | 245 | 60 | 550 | 135 |
| 100 | 130 | 30 | 290 | 70 |

**So city cores should average about 100 people per hectare,** denser in the old center and looser toward the edges. That keeps a street's crowd within the budget with cheap background walkers for the rest. A packed medieval city would need several times the budget on market day.

### Getting to Work

With a 45-minute day, a working day is about 20 minutes. **People work within about 500 m of home,** a two-minute walk: workplace rosters are filled from the same or neighboring districts ([Households](Population.md#households)), and a city is a set of neighborhoods, each with its own bakers, smiths and taverns, as real ones were. On today's 20-minute cycle the working day would be under 8 minutes and the limit nearer 250 m.

### Across a Region

| | `sparse` | `normal` | `dense` |
| --- | --- | --- | --- |
| Land inside settlement extents | About 2% | About 13% | About 33% |
| People per km² | About 10 | About 125 | About 335 |
| Share in towns and cities | 35% | 70% | 80% |

- **What players see is the land covered,** and in `normal` most of it is wild, with a village every few kilometers. `dense` is settled country, and `sparse` a frontier.
- **The headcount is high** next to medieval England, which had something like 15 people per km² around 1100 and about twice that at its peak, because people are packed into towns and cities with country between. It costs nothing: people exist only where someone looks ([Levels of Detail](Population.md#levels-of-detail)).
- **The spacing itself is close to real medieval geography,** where market towns were roughly 5 to 10 miles apart and villages a mile or two.

### Travel in Game Days

On the proposed 60-minute day, walking to the next `normal` village takes a fifth of a game day, to a town half a day, and to a city about a day and a half. Anything the settlement day moves between places (a caravan, a traveler, someone moving to a tied city) takes that long, and word of mouth at a few kilometers a day ([Spread](Knowledge%20and%20News.md#spread)) matches walking.

## Day Length

A proposal for a world-wide change, made here because people's schedules are what it matters most to: **a 60-minute cycle, 45 minutes of daylight and 15 of night,** instead of today's 20 minutes split evenly ([Time](../Simulation/Starting%20a%20Game.md#time)).

- **The sun moves 4.5 times slower,** 4 degrees a minute instead of 18, which today feels too fast. A 90-minute cycle with 60 minutes of day would be slower still.
- **Schedules get room:** a 20-minute working day, evenings long enough to visit the tavern, and errands that fit in a day.
- **Nights are short,** so dark nights stay a mood rather than a third of play.
- **Anything counted per day changes with it:** newspapers, settlement days, solar panels' daily output, crops. The tick rate need not change; a day would be 72,000 ticks.

## Where Settlements Stand

The world has hills to about 500 m, great ranges to 2000 m with passes at 700 to 1100 m, and floating islands from 600 to 1000 m ([Landforms and Biomes](../World%20Generation/Landforms%20and%20Biomes.md)). Settlements follow the ground, not a fixed height band:

- **Any height up to about 3000 m,** as real towns stand in high valleys and passes. Every kind's structure set has that ceiling. The ground is found from the terrain functions first ([Roads](../World%20Generation/Roads.md#the-coarse-route) use the same probe), and chunks are only looked at near it, so a high ceiling costs no more than a low one.
- **Slope decides where in a cell:** each cell tries its first spot, and if that fails, the flattest of a dozen other spots in the cell, measured from the terrain functions. Settlements end up on valley floors, plateaus, saddles and wide shelves, and a hillside cell still gets its hamlet on the flattest ground it has.
- **Biomes mostly pick the style, not whether to settle:** every land biome is settled except the extreme ones, the sea, deep caverns and sky groves. A village on the plains, a town high in icy mountains and a desert town come from the same plans but look different ([Cultures](#cultures)).
- **Cities,** when they come, take the same ceiling and leave out only biomes too extreme for one, such as snowy peaks and salt flats.

## Settlements Across Height

- **Rare odd places:** now and then an underground city in a huge cavern region, or a wizards' settlement on floating islands: towers, walled gardens and bridges between islands, standing only in sky groves. They are their own rare layers, placed only where the terrain has room (a cavern, an island big enough), with their own cultures.
- **Isolated by where they are:** no roads join them to the surface network. A few people above know of them as rumors or by a tie or two; inside, they have ties mostly to each other. Reaching one is an expedition, or a route the player builds.

## No Growth

Once generated, a settlement stays as it is. People don't build new houses, expand walls or abandon streets on their own: only players change blocks ([When Players Change a Settlement](#when-players-change-a-settlement)). The worldgen never writes into a changed chunk, and nothing here asks it to.

- **People change, buildings don't:** newcomers move into existing homes ([Adults Only](Population.md#adults-only)); a town whose houses were destroyed has fewer beds, and people sleep where they can or move away until a player builds something.
- **Players can build for them:** a rebuilt bridge or a new well is how a settlement changes, and it remembers who did it.

**Lone places matter more than their size.** A hermit in a cabin who knows where the old ruins are is cheap to make and memorable to find, and they fill the long stretches between towns. They are also the cheapest way to try the whole system (see the steps in [People](People.md#steps)).

# Lone Places

The `lotomation:lone_places` structure set ([Structures](../World%20Generation/Features%20and%20Structures.md#structures)) places them in plains and forests: a cell every 640 m, of which 60% try, so about one a square kilometer once rough ground and water turn some down.

- **What it holds:**
  - A woodcutter's cabin: plank walls between log corners, a thatch roof, one room with a bed, a table and chair, a barrel, a crate and a lantern.
  - A well with a tiled roof.
  - A cottage: one storey of plaster between oak posts under thatch, a hall the door opens into and a room or two (bedroom, kitchen or storeroom).
  - A farmhouse: the same on two storeys, joined by a ladder, the kitchen and storeroom mostly below and the bedrooms mostly above.
- **Buildings are put together from parts** ([Buildings](../World%20Generation/Generation%20Data%20Format.md#buildings)): a material set for the culture's look, room kinds with their furniture, and a plan of sizes and storeys. Each building says how many households live in it, as a whole and per storey.
- **Anchors are there; nobody lives there yet.** Beds, chairs and benches mark `sleep`, `eat` and `sit`, and each building marks its `door`. People come with [Population](Population.md); a hermit's cabin is then a cabin with someone in it.
- **The `settlements` option** ([Spacing](#spacing)) places them closer in `dense`, and none in `none`.
- **Checked** in game by `plugins/Factory-Client/scripts/checks/structures.iks`, which visits a cabin, a cottage, a farmhouse and a well in the seed 1 world and pictures them, inside and out, by day and at night.
- **They give way to hamlets:** a lone place that would stand inside a hamlet isn't placed.

# Hamlets

The `lotomation:hamlets` structure set places a hamlet ([Groups](../World%20Generation/Generation%20Data%20Format.md#groups)) in the settled biomes: a cell every 1,000 m, of which 80% try, so about one every 4 to 5 square kilometers once water, mountains, rough ground and too few pieces fitting turn most down. That is a few per village spacing.

- **What one holds:** a well in the middle; a barn, the hamlet's one trade, with hay, stores, lanterns hung high on its walls and a workbench whose anchor is `work`; and three to six more of cottages, farmhouses and fenced wheat fields with a gate, about 15 to 35 m from the well. A hamlet is about 100 m across.
- **Everything faces the well:** each building's door and each field's gate is on the side toward it, and a dirt path two blocks wide runs from each to the well, around what is in its way and up stairs where it climbs.
- **Each piece stands on its own ground,** up to 8 blocks above or below the well, so a hamlet climbs a slope piece by piece.
- **Households and their trade come with Population.** A hamlet has beds for a few households and a barn to work in; who lives there and what the farmer sells come later.
- **Checked** in game by `plugins/Factory-Client/scripts/checks/hamlets.iks`, which visits a hamlet in the seed 1 world and pictures it from above, from beside the well and inside its barn by day and at night.
- **They give way to villages and towns:** no hamlet stands inside a village's or a town's lands.

# Villages

The `lotomation:villages` structure set places a village ([Villages](../World%20Generation/Generation%20Data%20Format.md#villages)) in the settled biomes: a cell every 3,000 m, of which 90% try, each trying a few sites in its cell, the flattest first after its own. In the seed 1 world more than half the cells that try hold one, so villages come about 2 to 4 km apart, as [Spacing](#spacing) asks for `normal`. They are placed after towns, which they keep out of, and before hamlets and lone places, which keep out of them.

- **What one holds:** a well on a green, with a tavern, a shrine and the headman's house facing it; three to five lanes of packed earth wandering out from the green with side lanes off them; 40 to 90 cottages and farmhouses along both sides of the lanes, each facing its lane with a path from its door; and fields and barns at the lanes' far ends. A village is about 200 to 350 m across, the built-up part of a village of 100 to 200 people ([Built-Up Parts](#built-up-parts)).
- **The tavern** is one big taproom below, with a counter whose anchor is `work`, tables, benches and barrels, and a loft above where travelers sleep. **The shrine** is a stone floor under a tiled roof on four posts, with an altar between two lanterns and a `pray` anchor before it. **The headman's house** is the biggest home in the village: a hall to meet in, an office and a kitchen below, and bedrooms above.
- **Village houses stand on deeper foundations** than lone ones, up to 8 blocks, so lanes up hillsides are lined with houses stepping down the slope.
- **Lanes go around** water, steep rises, the public places and each other. Between, they keep an even slope, cutting into the ground and banking it up by up to 3 blocks, with stone stairs where they climb. Where there is no way around water or a gully, a plank footbridge up to 24 blocks long crosses it ([Lane works](../World%20Generation/Generation%20Data%20Format.md#villages)); a lane that can't go on any of these ways ends there.
- **Woods stay between the houses:** trees keep off each house and lane, not the whole village.
- **Not yet:** who lives there, which comes with [Population](Population.md).
- **Checked** in game by `plugins/Factory-Client/scripts/checks/villages.iks`, which visits a village in the seed 1 world and pictures its green, its lanes from above and along one, its taproom, its headman's hall, its fields and barn, and its green at night.

# Towns

The `lotomation:towns` structure set places a town ([Towns](../World%20Generation/Generation%20Data%20Format.md#towns)) in the settled biomes: a cell every 6,000 m, of which 90% try, each trying a few sites in its cell, the flattest first after its own. In the seed 1 world about two thirds of the cells that try hold one, so towns come about 7 to 9 km apart, as [Spacing](#spacing) asks for `normal`. They are placed before every other set, so villages, hamlets and lone places keep out of them.

- **What one holds:** a flat stone-paved square with stone steps up or down to the ground at its edges, a fountain in its middle and around it the inn, the chapel, the smithy, the post, the printer's shop, a notice board and market stalls, each facing the fountain; six to eight cobbled streets out from the square with earthen side lanes off them, and earthen back lanes behind the rows of houses along every street and lane, joined to it at both ends, with a second row of houses along them; rows of two- and three-storey stone houses wall to wall along the streets within about 190 m of the square, timber cottages and farmhouses past them, each with a path from its door; and fields and barns at the streets' ends.
- **Its buildings:** the inn is three storeys of stone, a taproom below and dormitories above; the chapel has pews facing an altar between lanterns, with a `pray` anchor; the smithy is open to the square, with a hearth's fire, an anvil and `work` anchors at both; stalls have a counter with a `work` anchor behind it; the post is a counter and stacks of parcels in one open room, and the printer's shop workbenches and stacks of paper, each with its keeper's home above; the notice board has a `read` anchor in front.
- **How many live there:** a stone house has a household to each storey, a cottage or farmhouse one, the inn the innkeeper's. Towns in the seed 1 world hold about 580 to 900 households, 1,300 to 2,000 adults ([Built-Up Parts](#built-up-parts)), with the smaller ones on rough ground, where fewer back lanes fit.
- **Streets step and bridge** as village lanes do, with stone brick stairs and footbridges up to 32 blocks long.
- **Not yet:** towns near the plan's largest, 1,400 households, which would take denser cores or lanes branching off the back lanes; and highways to cities, which come with cities.
- **Checked** in game by `plugins/Factory-Client/scripts/checks/towns.iks`, which visits a town in the seed 1 world and pictures its square, the town from above, rows of stone houses, the inn's taproom, the chapel, the smithy, the post, the printer's shop and the square at night.

# What a Settlement Plan Adds

A settlement's layout already expands in levels: plan, districts, blocks and plots, buildings. For people, each level gains a little data, all of it pure:

| Level | Adds |
| --- | --- |
| Site | Kind, size, culture, founding, wealth, main trades (from biome and nearby resources), its faction ([Factions and Hostility](Factions%20and%20Hostility.md)) |
| Plan | Population count per district, the public places (market, temple, tavern, gates) |
| District | Plot zoning (dwelling, shop, workshop, farm, public), its census of households ([Households](Population.md#households)) |
| Plot | The household or workplace, the building picked to fit it, **anchor points** inside it |

**Anchor points** are what routines aim at: a bed per resident, a workstation per job slot (the anvil, the counter, the loom, the guard's post), seats at tables, a pew, a stall. They are written into building templates as markers, the way containers name loot tables, so a template author places them with the rest of the building. People never need to understand a building's blocks, only its anchors and doors.

# Blocks

What the base culture builds with ([Cultures](#cultures)). The textures are starting points made by texture graphs, to be painted over.

| Use | Blocks |
| --- | --- |
| Walls | `stone_bricks` and `cobblestone` in cities, `bricks` in towns, `plaster` between `oak_log` timbers in villages, `oak_planks` for shacks and cabins; `window` set into any of them |
| Roofs | `roof_tiles` in towns and cities, `thatch` in villages, each with stairs and slabs for pitches and ridges |
| Streets and roads | `cobblestone` in cities, `gravel` on roads between places, `dirt_path` for lanes; all tagged `road` ([Navigation](#navigation)) |
| Fields | `farmland`, `wheat`, `hay_bale`, `oak_fence`, `oak_fence_gate` |
| Roadsides | `oak_signpost` on a fence post, where a road, track or path leaves a settlement |
| Furniture | `bed` (two cells), `table`, `chair`, `bench`, `barrel`, `crate`, `lantern` |
| Stairs and slabs | of oak, cobblestone, stone bricks, bricks, thatch, roof tiles, sandstone and red sandstone |

- **Beds and work places are anchors:** a resident's bed and the table, bench or counter of their work are what routines aim at ([What a Settlement Plan Adds](#what-a-settlement-plan-adds)).
- **Not yet:** barrels and crates hold nothing until containers exist, wheat doesn't grow, and signposts name nothing, since settlements have no names yet.
- **Checked** in game by `plugins/Factory-Client/scripts/checks/settlement_blocks.iks`, which sets each block in rows, takes a picture of each row by day and of the lanterns at night, and checks that fences join and a bed breaks whole.

# Navigation

People must walk through a world players can dig up and build over.

- **Streets are roads:** worldgen lays streets with road blocks, and people prefer road blocks when it isn't much longer ([Navigation](../Simulation/Navigation.md#blocks-for-navigation)). There is no separate street graph: players dig streets up and lay new ones, and paths follow the blocks.
- **Block-level paths cover the simulated area:** an active person paths over blocks anywhere in the loaded chunks ([Navigation](../Simulation/Navigation.md)). Scheduled and abstract people never path over blocks; the schedule places them.
- **A broken route is a story, not a stuck NPC.** If a player walls off a door or digs out a street, people take another route, and if there isn't one they don't reach their anchor: they complain, sleep somewhere else, or ask the player about it. They never teleport while anyone can see them.
- **Between settlements, people travel along roads.** Travelers between settlements follow the road routes ([Roads](../World%20Generation/Roads.md)): roads between neighboring towns, tracks between villages and towns, and paths from each hamlet to the nearest village or town.

# When Players Change a Settlement

Freedom to build and destroy ([Design Pillars](../Design%20Pillars.md)) meets people's homes here, which [Story](../Story.md#a-native-civilization) already named as a risk.

- **A settlement's blocks are owned.** Its footprint knows which plot each block belongs to, so the game can tell whose wall was broken without storing anything.
- **What happens is a game rule,** `settlement_protection`:
  - `none`: anything can be broken, and people react: the owner is upset, guards may come, word spreads ([Crime](Factions%20and%20Hostility.md#crime)).
  - `reactive` (**default**): as `none`, and machines and harmful abilities follow [Harmful World Edits](../Gameplay/Abilities.md#harmful-world-edits) as if settlement blocks were `#lotomation:protected_from_harm`, so a stray quarry or explosion doesn't level a village nobody chose to harm.
  - `protected`: settlement blocks can't be broken, like a claim.
- **Building near a settlement** is fine; huge works next to one (a quarry pit at the town gate, a smoking refinery) can change how some of its people feel about the player, though not the settlement's standing ([Industry](Factions%20and%20Hostility.md#industry)), which is a greeting test ([Greeting](Conversation.md#the-greeting)).
- **Players can build for a settlement,** a bridge, a pump, street lights. That is how settlements become customers of the factory ([Trade and Quests](Trade%20and%20Quests.md#the-factory-as-a-supplier)).

# Character

Caves of Qud gives every village two history events and derives the rest from them before building anything. Here a settlement's few history events ([History](Population.md#history)) pick:

- **What it reveres and what it despises:** a river spirit, honest trade, the old mine; outsiders who dig, drunkards, the rival town. People's dislikes in greetings ([Reaction](Conversation.md#reaction)) and line tokens (`{settlement.revered}`) come from these, so villagers talk about their own village's values without anyone writing lines for that village.
- **Its specialty:** a dish, a craft or a technique it is known for and sells. Under [Nothing Only From People](Trade%20and%20Quests.md#nothing-only-from-people), a specialty that is a recipe or technique must also be learnable another way; the village is just the nearest teacher.
- **Its government:** a headman, a council, a lord's steward, nobody. This picks which roles exist, who gives the town's errands, and how a leader who dies or falls is replaced ([Death](Factions%20and%20Hostility.md#death)).
- **Whether it survived:** a small chance that history left it **abandoned**: empty houses, a cold forge, and clues to what happened. Abandoned settlements cost almost nothing (no people), make good exploration, and fit the ruins [Story](../Story.md#a-native-civilization) already wants.

# Cultures

A culture is data: name lists, building part pools, clothing for generated designs, line banks for dialog, and a few customs (a market day, a holy day, how they greet strangers). The base game might have one or two cultures; mods add more. Which culture a site has comes from its region, so neighboring settlements usually share one.

- **The base culture is medieval to renaissance fantasy,** in the spirit of Tolkien and the Forgotten Realms. **Cities are stone and masonry:** cut stone, brick, tiled roofs, paved streets and walls. **Smaller places lean on timber:** villages are timber frame and plaster with thatch or shingles, and shacks and lone cabins are bare planks and logs. Towns sit between, a stone center inside timber streets.
- **What a settlement builds with is data per culture and kind,** so the same building plan comes out as a stone townhouse in a city and a timber cottage in a village.
- **The biome picks the style within a culture:** a material set and roof style per group of biomes, chosen where the settlement stands. Plains and forest villages are timber and thatch; desert towns are sandstone with flat roofs and shaded courtyards; mountain and snowy towns are stone with steep roofs and deep eaves; jungle villages are raised on posts. The plans, roles and people stay the same.
- **Styles in the base content** ([Settlement Styles](../World%20Generation/Generation%20Data%20Format.md#settlement-styles)); a place in any other biome keeps the plaster, timber and thatch its plan names:

  | Style | Biomes | Look |
  | --- | --- | --- |
  | `desert` | Desert, salt flat, scrubland | Sandstone, flat roofs, some rooms open as courtyards |
  | `canyon` | Mesa | The same in red sandstone |
  | `savanna` | Savanna | Mudstone and acacia under thatch |
  | `jungle` | Jungle, bamboo, mahogany and teak forests | Teak and mahogany, raised two blocks on posts |
  | `mountain` | Mountains, alpine meadow, snowy peaks, caldera, tundra | Stone and brick under steep tiled roofs |
  | `northern` | Taiga | Pine logs under steep thatch, stone in towns |

- **Checked** in game by `plugins/Factory-Client/scripts/checks/settlement_styles.iks`, which pictures villages in four of the styles and a jungle town.

# Costs

- **Code:** medium on top of the Networks and city work, which has to be built anyway. The new parts are anchors in templates and the census per district; walking is [Navigation](../Simulation/Navigation.md).
- **Content:** large. Settlements are mostly buildings, and each building template for a dwelling, shop or workplace needs anchors. Cities need many templates to avoid looking repeated: a city of 30,000 is thousands of buildings, so templates should be built from parts (walls, roofs, fronts) that combine, not written whole. Villages and lone places need few. This is the second-largest content cost after dialog.
- **Runtime:** the same as structures. The census is a few kilobytes cached with the plan.

# Open Questions

- **Top speed:** the fastest a player or vehicle can go, and terminal velocity, should come from how fast chunks can be generated and meshed. With today's load box (8 chunks sideways, 4 up and down), sprinting needs about 54 new chunks a second, 30 m/s about 290, and falling at today's 60 m/s about 1,080, because the box is shorter than it is wide. A streaming run at rising speeds, through a town, would find the limit; until then 30 m/s is a guess for the fastest vehicle.
- **Day length:** the proposal in [Day Length](#day-length) needs a decision for the whole game, not only for people.
