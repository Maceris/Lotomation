---
status: implemented
---

# Landforms and Biomes

How the overworld stays earthlike while varied: continents and deep oceans, tall mountain ranges, islands, calderas, sandstone mesas and the odd floating island, with a dozen kinds of forest and other biomes to go with them. Companion to [Cubic Chunk Generation](Cubic%20Chunk%20Generation.md), [Generation Data Format](Generation%20Data%20Format.md) and [Features and Structures](Features%20and%20Structures.md).

# Goals

- **Earthlike first.** Every landform and biome has a real counterpart. The rare ones (floating islands) are rare.
- **Large-scale structure.** A traveler should cross a continent, meet a mountain range that runs out of sight, and reach a coast, instead of seeing the same mix of hills every kilometer.
- **Each forest is recognizable at a glance,** by its wood, its leaves and the shape of its trees.
- **All of it is data,** except a few new node types and tree shapes in code.
- **Settlements and roads still work:** structure placement and the ground search keep their rules, and the places new terrain blocks a road are named below ([Roads and Settlements](#roads-and-settlements)).

# Scales

One block is one meter.

| Landform | Size across | Height or depth |
| --- | --- | --- |
| Continents | 20 to 80 km | |
| Coastal shelf | 1 to 5 km out from the coast | 0 to -60 m |
| Deep ocean | the rest of the sea | floor at -600 to -1200 m, with abyssal hills |
| Ordinary hills and mountains | 1 to 10 km | up to about 500 m |
| Great ranges | belts 60 to 200 km long, 8 to 20 km wide | peaks up to about 2000 m, passes at 700 to 1100 m |
| Islands | 200 m to 3 km, alone | up to about 230 m |
| Calderas | rims 1.5 to 4 km across | rims 200 to 600 m above the land around, a lake in the crater |
| Mesas and sandstone cliffs | tables 100 m to 2 km | cliffs 30 to 40 m a step, up to 136 m, in bands 5 m thick |
| Floating islands | 50 to 400 m | between y = 600 and 1000, one region in many |

Climate zones grow to match: temperature changes over about 20 km and precipitation over about 14 km, with finer octaves down to about 1 km so a forest's edge wanders, so one forest covers several kilometers and its edges blend into the next.

# Terrain

## One density tree

The overworld keeps one density tree (`lotomation:overworld/terrain`) rather than moving to [terrain styles](Cubic%20Chunk%20Generation.md#terrain-styles). Each landform is its own density file, and the tree combines them with `max`, `lerp` and `range_mask`. That keeps the `enclosure` parameter exact (it blurs the real land, which styles can't offer), and the structure ground search, the spawn search and `/locate` see exactly the terrain that generates.

Each landform also has a **mask**: a density from 0 to 1 saying how strongly it applies, built only from noise and climate. One parameter, `lotomation:landform`, names the landform a place is part of: 0 for ordinary ground, 1 for mesas, 2 for a caldera and 3 for floating islands. Biomes ask for it in their climate ranges, so the mesa, caldera and sky grove biomes always sit on the terrain they were written for. A second parameter, `lotomation:elevation`, is the ground's height in kilometers before overhangs and caves, so biomes can tell sea floor, shore, lowland and mountain apart.

```
terrain = min(land, caves)
land    = max(surface - y + overhangs, floating_islands)
surface = continents + hills + mountains + great_ranges + calderas + islands, with mesas replacing the hills where their mask is high
```

## Continents and deep oceans

- **Made from:** `continentalness` has a wavelength of about 24 km, warped by a second noise so coasts bend, with fine octaves for bays and headlands. Its spline gives the shelf, the continental slope and the deep ocean floor (above).
- **Abyssal hills:** a gentle ridged noise on the ocean floor, so the deep sea isn't a flat plane.
- **Biomes:** deep ocean, ocean, beach, stony shore.
- **Blocks:** clay and gravel on the deep floor, sand on the shelf.

## Ordinary hills and mountains

- **Made from:** the existing `mountains` ridged noise and `erosion` spline, scaled up so mountains reach about 500 m, with erosion's wavelength stretched to about 4 km so ranges of hills are wider than a valley.
- **Biomes:** mountains (bare rock and scree), alpine meadow, snowy peaks, and the forests that fit their climate on the lower slopes.

## Great ranges

Tall mountains in long belts, as long as the Himalayas or the Andes are wide, with peaks up to about 2000 m, but occasional: most continents have none, a few have one.

- **Made from:** a belt is where a low-frequency noise (wavelength about 60 km, warped) is near zero. The zero line of such a noise is long and winding, which gives the belt its length. A second noise gates which belts exist, so they are occasional, and continentalness keeps them on land. Inside the belt, a ridged noise times a profile across the belt makes the peaks, highest along its middle, falling to foothills at its edges.
- **Passes:** a third noise along the belt lowers it every 10 to 30 km to a pass, so the range can be crossed.
- **Biomes:** the same mountain biomes, banded by height through the [altitude lapse](#altitude): forest, then alpine meadow, then rock, then snow.
- **Granite:** big bodies of granite, from a 3D noise (`lotomation:granite`, about 220 m across and 140 m tall), make up much of the rock in mountain biomes and come out on their cliffs and bare slopes. Deep under any ground above about 300 m, the cavern rules carry the same bodies on down, so they have no floor where the biome changes.

## Altitude

Temperature falls with height above sea level: `temperature = base - max(0, y) / 2000`. Snow lies where temperature is below -0.55, the edge of the frozen band, so the snowline sits near 1200 m over a temperate lowland, lower over a cold one, and above the highest peaks in the tropics. Below sea level nothing changes, so caves keep the climate of the land above them. Biomes are picked per 4 x 4 x 4 cell, so the bands follow the slope.

## Islands

- **Made from:** `cellular` noise (cells about 3.5 km apart) in the open sea. A share of cells, by the `cell` channel, hold an island: the distance from the cell's point (`f1`), warped so coasts wander and scaled by the cell's value, goes through a spline that raises a cone from the sea floor, up to about 230 m. Island chains along a warped noise's zero line, like the great ranges, are not built yet.
- **Atolls:** in other cells, where the sea is warm, the spline makes a low ring of reef around a shallow lagoon.
- **Biomes:** beach and stony shore at the edge; inland, whatever the climate gives (jungle on warm wet islands, pine on cold ones).

## Calderas

The collapsed tops of old volcanoes, such as Crater Lake: a wide cone with a broad, flat-floored crater and a lake in it.

- **Made from:** `cellular` noise with a wavelength of about 12 km. A rare share of cells (by the `cell` channel, and only on land) hold a caldera. A spline of `f1` makes the cone rising to the rim, then dropping steeply into the crater with a flat floor.
- **The crater lake:** the world's fluid stops being a constant 0. Its level is `max(0, lake)`, where `lake` is the crater's water level inside a disc smaller than the rim, and far below the ground elsewhere. Open space below the level fills, so the crater fills up to its lake level and nothing outside changes.
- **Biome:** caldera, on the rim and in the crater; the outer slopes take the forests of their climate.
- **Blocks:** ash soil, with patches of grass, over tuff on the cone, on basalt; basalt on steep faces and at the lake's edge, with patches of obsidian there.

## Mesas and sandstone cliffs

Layered sandstone country, like the Colorado Plateau: flat tables with sheer cliffs, buttes, and canyons between them.

- **Where:** hot, dry land in regions of their own, away from great ranges and calderas; the mask feeds the `landform` parameter, so the mesa biome only appears on mesa terrain.
- **Made from:** a staircase `spline` of a noise (wavelength about 1.4 km) gives flat tables at 30, 62, 98 and 136 m with near-vertical risers between them, and a ridged noise cuts canyons up to 80 m deep into the tables.
- **The layers:** block rules pick the rock by height. A `white` noise with cells 5 blocks tall and a whole region wide gives each band its value, so the same band has the same rock across a canyon, and a gentle low-frequency warp tilts the bands up and down by up to 14 m (`lotomation:overworld/strata`).
- **Biomes:** mesa (bare rock and red sand), and its edges blend into desert or savanna.
- **Blocks:** sandstone, red sandstone, pale sandstone, mudstone, red sand.

## Floating islands

Now and then, a cluster of islands floats high above the land: the one deliberately unearthly landform, so it stays rare.

- **Where:** a rare region noise (wavelength about 9 km) above a high threshold, about 1 region in 50, away from great ranges and calderas so peaks never pierce them.
- **Made from:** a 3D noise inside a height band from y = 600 to 1000, shaped so each island has a flat top and a tapering, rocky underside. Its mask times `range_mask` on y keeps it out of every other chunk's bounds, so it costs nothing elsewhere.
- **Biome:** sky grove: grass, flowers, cherry and birch trees.
- **No settlements:** the sky grove biome is left out of `#lotomation:settled_biomes`, so no village stands on a floating island.

# Biomes

Biomes choose blocks and features only; terrain comes from the landforms. Biomes are picked by temperature (with the altitude lapse), precipitation, elevation, erosion, weirdness (which picks between variants in the same climate), enclosure and landform. Every surface biome gives a range for each of them it cares about, and the ranges tile the climate with few overlaps, so the biome whose ranges hold a place is nearly always the only one.

| Band | Temperature |
| --- | --- |
| Frozen | below -0.55 |
| Cold | -0.55 to -0.3 |
| Cool | -0.3 to -0.08 |
| Temperate | -0.08 to 0.15 |
| Warm | 0.15 to 0.28 |
| Hot | above 0.28 |

Below a precipitation of -0.2, land is dry: its biomes stay below 350 m, and dry ground higher up is bare mountains. Wetter biomes reach any height, and the lapse turns them into alpine meadow and snowy peaks as they climb.

## Forests

| Biome | Climate | Trees | Ground |
| --- | --- | --- | --- |
| Pine forest (`taiga`) | cold or frozen, not dry, lowland | pine | needle litter, moss, grass, ferns; snow where frozen |
| Birch forest | cool, not dry, low weirdness | birch | grass, leaf litter, flowers |
| Maple forest | cool, not dry, high weirdness | maple, a few birch | grass, leaf litter, ferns |
| Oak forest (`forest`) | temperate, wet | oak | grass, leaf litter, ferns |
| Walnut woods | temperate, mid wet, high weirdness | walnut | grass, leaf litter, ferns |
| Cherry grove | temperate, wet, high weirdness | cherry | grass, flowers |
| Cedar woods | warm, mid wet | cedar | needle litter, grass |
| Savanna | hot, semi-dry, lowland | scattered acacia | dry grass, tufts, dry shrubs |
| Teak forest (monsoon) | hot, mid wet | teak | grass, leaf litter, ferns |
| Bamboo forest | warm, wet | bamboo groves | grass, leaf litter, ferns |
| Jungle | hot, wet, high weirdness | kapok emergents over mahogany, bamboo in the gaps, vines | grass, leaf litter, ferns |
| Mahogany forest | hot, wet, low weirdness | mahogany, some kapok | grass, leaf litter, ferns |
| Sky grove | on floating islands | oak, birch | grass, flowers |
| Alpine meadow and caldera | see below | a few pines | |

## Other biomes

| Biome | Where | Ground and plants |
| --- | --- | --- |
| Deep ocean | sea floor below -250 m | clay, gravel |
| Ocean | sea floor above -250 m, and lakes | sand |
| Beach | the shore, gentle (high erosion) | sand over sandstone |
| Stony shore | the shore, rough (low erosion) | gravel over stone |
| Plains | temperate, mid wet, low weirdness | grass, tufts, flowers, lone oaks |
| Steppe | cool to temperate, dry, lowland | dry grass, tufts, dry shrubs |
| Scrubland | warm, semi-dry, lowland | dry grass, dry shrubs, a lone cedar |
| Tundra | cold or frozen, dry, lowland | moss, gravel; snow where frozen |
| Desert | warm or hot, very dry, lowland | sand over sandstone, dry shrubs |
| Salt flat | hot, very dry, high erosion, lowland | salt crust over sand |
| Mesa | on mesa terrain | red sand on the tops, bands of sandstone and mudstone in the cliffs, dry shrubs |
| Mountains | above 350 m, dry, not cold | bare rock and granite, gravel scree |
| Alpine meadow | above 350 m, cold | grass, flowers, a few pines; rock or granite on cliffs; snow where frozen |
| Snowy peaks | above 350 m, frozen | snow over stone and granite, rock on the steepest faces |
| Caldera | on caldera terrain | ash soil and grass over tuff on basalt; basalt and obsidian at the lake |
| Deep cavern | deep in rock | stone; granite under high ground |

Every land rule set but the desert's puts stone on ground steeper than a slope of 1.2 (the `lotomation:overworld/slope` density, rise over run), so cliffs show rock.

## Settlements

Structure sets ask for the tag `#lotomation:settled_biomes`, which every land biome carries except the sky grove, and their `y_range` reaches 3000, above the highest peaks. The slope of the ground decides where a settlement can stand; the biome mostly picks its style, so a plains village, a town high in icy mountains and a desert town look different. Only the sea, deep caverns and floating islands hold none.

# Trees

## Species

| Species | Shape | Height (m) | Trunk | Crown | Leaves |
| --- | --- | --- | --- | --- | --- |
| Oak | broadleaf, round | 7 to 16 | 1 | wide, rounded | dark green |
| Birch | broadleaf, round | 10 to 18 | 1, white bark | narrow and high | light green |
| Maple | broadleaf, round | 10 to 18 | 1 | dense, rounded | bright green |
| Walnut | broadleaf, round, forked | 12 to 20 | 1, forking into 2 or 3 stems | broad, open | mid green |
| Cherry | broadleaf, vase, forked | 6 to 10 | 1, dark red-brown bark | wide, spreading, low | pink blossom |
| Mahogany | broadleaf, round | 22 to 34 | 2, buttress roots | broad, high | deep green |
| Teak | broadleaf, round | 16 to 26 | 1 | open, high | dull green |
| Kapok | broadleaf, flat | 30 to 44 | 2, pale bark, buttress roots | flat umbrella above the canopy, vines | deep green |
| Acacia | broadleaf, flat, forked | 6 to 10 | 1, forking into 2 to 4 stems | flat-topped umbrella | olive green |
| Pine | conifer | 16 to 28 | 1 | a cone of whorls above a bare trunk | blue-green needles |
| Cedar | conifer, flat tiers | 14 to 22 | 1 | wide, flat tiers | dark blue-green needles |
| Bamboo | stalks | 8 to 16 | 6 to 14 thin stalks in a clump | tufts along the top | yellow-green |

## Shapes in code

`broadleaf` stays as it is for any species that leaves out the new fields, so oaks don't change. New fields and shapes:

- **`crown`** (broadleaf): the envelope its crown points fill. `round` (the default: a ball, or an upright oval when the crown is narrower than it is tall, as a birch's is), `flat` (a wide, thin disc at the top: acacia, kapok) or `vase` (wider at the top than the bottom: cherry).
- **`trunk_width`**: 1 or 2 blocks; a 2 x 2 trunk for big trees.
- **`forks`**: the trunk splits into this many leaning stems partway up to the crown (acacia, walnut, cherry).
- **`roots`**: buttress roots: 3 to 5 fins reaching this many blocks out from the trunk's foot, highest against the trunk (kapok, mahogany).
- **`hang`**: a block hanging down from the crown's underside, with a chance and a length (vines on kapok trees).
- **`conifer`** shape: a straight trunk with whorls of branches that shorten toward the top, needles around each branch. `crown_start` leaves a bare trunk below (pine); `tiers` with `flat_tiers` make the wide flat layers of a cedar.
- **`stalks`** shape: a clump of `stalks` thin stalks of mixed heights within `crown_radius` of the middle, with leaf tufts every other block from `crown_start` up, for bamboo. Its stalk is a thin post block, not a log.

A species that gives none of these grows exactly as a plain broadleaf did before they existed. Each species is a data file with ranges, so no two trees match.

# New Blocks and Models

Textures start from texture graphs (`art/textures/block/*.texgraph.yml`), copied from oak's with each wood's colors, ready to be repainted.

| For | Blocks | Model |
| --- | --- | --- |
| Each new wood: birch, maple, walnut, cherry, mahogany, teak, kapok, acacia, pine, cedar | `<wood>_log`, `<wood>_leaves`, `<wood>_planks` | cube column, cube all, cube all |
| Bamboo | `bamboo` (stalk), `bamboo_leaves`, `bamboo_planks` | new thin post model; cube all |
| Kapok trees | `vines` | new flat model against a wall, with `facing` |
| Forest floors | `needle_litter`, `leaf_litter` | cube bottom top, like grass |
| Dry lands | `dry_grass`, `red_sand`, `salt_crust` | cube bottom top; cube all |
| Plants | `fern`, `dry_shrub`, `flowers` | the grass tuft model |
| Mountains and the north | `snow`, `moss`, `granite` | cube all |
| Mesas and deserts | `sandstone`, `red_sandstone`, `pale_sandstone`, `mudstone` | cube all |
| Calderas | `tuff`, `basalt`, `ash_soil`, `obsidian` | cube all |
| Seabed | `clay` | cube all |

Stairs, slabs, doors and fences for the new woods come later, with the buildings that use them.

`snow` here is a full block laid by block rules on snowy peaks. Lying snow as a fill comes with weather and the [final pass](Features%20and%20Structures.md#final-pass-snow-and-ice); snowy peaks keep their snow blocks underneath.

# Code

All in Factory-Core `world/gen`, with fixtures and tests of their own:

- **Noise primitives** already in the [data format](Generation%20Data%20Format.md#primitives): `cellular` (channels `f1`, `f2`, `edge`, `cell`), `white` and `wave`. Calderas and islands need `cellular`; the sandstone layers need `white`.
- **Tree shapes** above: the broadleaf fields, `conifer` and `stalks`.
- **A surface picture** in `worldgen render`: `--target surface` looks down from the origin's y through the terrain, colors each column by its biome (`--palette` gives the colors), shades it by slope with contours every 250 m, and draws water over it, darker the deeper it is.
- **`worldgen batch <file>`** runs a file of commands in one run, so many pictures share the start-up cost. Arguments in double quotes may hold spaces.

# Roads and Settlements

What the new terrain does to the [road network](Features%20and%20Structures.md#networks) and to settlements:

- **Great ranges** are walls 8 to 20 km wide and up to 2000 m high. A road crosses only at a pass, by switchbacks up to it or a tunnel under the saddle; the route search has to find passes rather than climb straight over. Where a range has no pass within a road's maximum length, the two sides don't connect.
- **Deep oceans and sea gaps** end roads at the coast. Continents and islands across water stay unconnected until ferries or bridges exist.
- **Calderas** are rings of steep ground 200 to 600 m high around a lake. Roads go around the cone; a road into the crater needs switchbacks up the rim.
- **Mesas and sandstone cliffs** are sheer faces up to 120 m, too steep for switchbacks. Roads follow the canyons and the gaps between tables, or climb where a table's edge has crumbled into slopes.
- **Floating islands** are out of reach of any road, and their biome isn't settled, so they hold no settlements.
- **High ground** holds settlements up to y = 3000, where the slope allows: mountain villages stand on shoulders and in passes, not on the steep faces.
- **The ground search and `/locate` don't change:** they read the same terrain function, which now just has more in it.

# Checking

- `worldgen check` on the Lotomation data reports 0 errors.
- The worldgen tests pass. New noise and tree shapes have fixtures and tests of their own; existing golden lines don't change, because the old data and code paths keep their results.
- **Pictures:** `bin/worldgenPictures [folder] [name...]` writes, for each landform and forest at a place listed in the script, a surface picture from above and a cross section of blocks through it, where trees and undergrowth show. It runs every picture in one `worldgen batch`. The places come from a biome map of seed 1 within about 25 km of spawn; when the generator changes enough to move them, they need finding again.
- `worldgen structures` over a large area of seed 1 still finds hamlets, villages and towns, at about today's rates.

# Open Questions

- **Far views:** whether the client streams and draws 2000 m peaks from far away is a question for the streaming world's vertical view distance and far LOD.
- **High plateaus** behind great ranges, like Tibet, would make the ranges read as real but add a lot of high, empty ground.
- **Rivers and marshes** need fluid levels that follow the land, which a level fluid can't give except in closed basins like a crater. They wait for a river design.
- **Coral reefs** in warm shallow seas need coral blocks and their own features.
- **Desert dunes** with `wave`.
- **Placing landmarks by search:** biome searches are quick, but rare biomes such as calderas are often more than the default 6400 blocks away now that climate bands are wider; a larger default radius costs about a second more for each 6400 blocks when nothing matches.
- **Ground fitting for structure searches:** fitting a settlement reads terrain-and-fluids chunks and fits the nearby earlier settlements first, so a structure `/locate` still takes two to three seconds, most of it the terrain and fluid work for each chunk it reads.
