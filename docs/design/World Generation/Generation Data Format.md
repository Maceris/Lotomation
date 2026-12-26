---
status: implemented
---

# Generation Data Format

The data files that drive world generation: what each kind can do and how it is laid out. Companion to [Cubic Chunk Generation](Cubic%20Chunk%20Generation.md).

Guiding rule: **the types are fixed in code, the configurations are data.** Every object has a `type` field naming a type that code registers: a noise primitive, a density node, a feature type, and so on. Data can only configure and combine those types. Mods that include code can register new types.

# File Conventions

- Files are KVT string format, with one object per file.
- **The ID comes from the path.** `worldgen/<kind>/<path>.kvt` in a plugin's content folder gets the ID `<namespace>:<path>`, the namespace being the plugin's name in lower case ([Mods: Content Folders](../User%20Data/Mods.md#content-folders)). For example, `plugins/Lotomation/data/worldgen/density/overworld/terrain.kvt` → `lotomation:overworld/terrain`.
- **Wherever a value of some kind is expected, it can be given three ways:**
  - a string ID referring to another file of that kind
  - an inline object `{type:...}`
  - for density only, a bare number, which is shorthand for a constant
- **KVT arrays are typed**, so lists of objects are `[N;...]` and lists of IDs are `[T;...]`. Inside an `[N;...]` list, a reference has to be written `{type:"ref", id:"..."}`.
- A `#` prefix in an ID list means a tag, for example `"#lotomation:overworld_biomes"`.
- **Checks when data loads:** unknown types, missing references, reference cycles (including parameter ↔ density cycles), arguments out of range, and a maximum tree depth. Any failure rejects the file with a message naming the file and the field.

## Mod merging

- **Same ID replaces.** The later mod wins, and the mod load order is fixed and saved with the world.
- **Most extension is additive, with no patching.** Placed features and structure sets say *which biomes* they appear in (`biomes:"#lotomation:forest_biomes"`), so a mod can add a tree or a flower to an existing biome by adding one file. Biomes don't have to list everything.
- **Patch files for the rest:** `<id>.patch.kvt` with `add` / `remove` / `set` operations on lists and fields, for example to add a biome to an existing world type.

# Directory Layout

| Folder                     | Kind                              | Code-defined types                                           |
| -------------------------- | --------------------------------- | ------------------------------------------------------------ |
| `worldgen/noise/`          | Noise sources                     | `simplex`, `cellular`, `subdivision`, `wave`, `white`        |
| `worldgen/density/`        | Scalar fields `f(x,y,z) → double` | the node catalogue below                                     |
| `worldgen/parameter/`      | Biome selection inputs            | one type (wraps a density)                                   |
| `worldgen/biome/`          | Biomes                            | one type                                                     |
| `worldgen/terrain_style/`  | Terrain shape + where it applies  | `shape`, `overlay`                                           |
| `worldgen/block_rules/`    | Which block goes where            | rule and condition types                                     |
| `worldgen/fluids/`         | Fluid filling                     | `none`, `level`, `aquifer`                                   |
| `worldgen/feature/`        | Placed things, any size           | `block`, `tree`, `column`, `blob`, `scatter`, `template`, ... |
| `worldgen/placed_feature/` | Feature + where/how often         | placement modifiers                                          |
| `worldgen/tree_species/`   | A kind of tree                    | shape types: `broadleaf`, `conifer`, `stalks`                |
| `worldgen/structure/`      | Villages, ruins, buildings        | `template`, `building`, `group`, `village`; `jigsaw` later   |
| `worldgen/structure_set/`  | Structure grid placement          | one type                                                     |
| `worldgen/road/`           | Kinds of road between settlements | links: `neighbors`, `nearest`                                |
| `worldgen/cover_rules/`    | The final pass: snow and ice      | rule and condition types, as block rules                     |
| `worldgen/template/`       | Saved block arrangements          | none (raw data)                                              |
| `worldgen/building/`       | Buildings put together from parts | one type                                                     |
| `worldgen/material_set/`   | What a building is built of       | none (a block per role)                                      |
| `worldgen/settlement_style/` | How settlements look, by biome  | one type                                                     |
| `worldgen/room/`           | Kinds of room and their furniture | one type                                                     |
| `worldgen/loot/`           | Container contents                | pool / entry types                                           |
| `worldgen/world_type/`     | Ties it all together              | one type                                                     |

# Noise Sources

A noise file defines a deterministic field together with its fractal settings. Every noise outputs a value in **[-1, 1]**, so ranges that are symmetric around 0 make thresholds natural, except for channels that measure distance in blocks, like subdivision's `wall`, `floor` and `ceiling`. Each noise reports the range of each channel, so bounds stay exact. Cellular and subdivision noise output several *channels*.

Common fields:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `type` | string | required | which primitive |
| `dimensions` | int | 3 | 2 = ignores y (cached per column automatically), 3 = full |
| `wavelength` | double or `[D;x,y,z]` | 64 | feature size in blocks, per axis if needed. More intuitive than frequency |
| `salt` | string | the file's ID | seed = `mix64(worldSeed, hash64(salt))` |
| `fractal` | node | none | see below |

Two references to the same noise ID give **the same field**, which is deliberate sharing. To get an independent copy, override the salt where it is used: `{type:"noise", noise:"x", salt:"x_copy"}`.

## Fractal

```
fractal:{mode:"fbm", octaves:6, lacunarity:2.0, gain:0.5}
```

- **`fbm`**: the normal sum of octaves. Gives rolling hills and climate.
- **`ridged`**: `1 − |n|` per octave, with each octave weighted by the one before it. Gives sharp ridgelines and mountains.
- **`billow`**: `|n|` per octave, rescaled. Gives puffy clouds and dunes.
- Each octave gets its own seed (`noiseSeed + octaveIndex`, mixed). The total is normalised back into [-1, 1].

## Primitives

| Type          | What it looks like                                  | Extra fields                                                                                                        | Channels                                                                                                                                                             |
| ------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `simplex`     | Smooth blobs (OpenSimplex2S)                        | —                                                                                                                   | `value`                                                                                                                                                              |
| `cellular`    | Voronoi cells                                       | `metric`: `euclidean` (round cells) / `manhattan` (diamonds) / `chebyshev` (cubes); `jitter` 0–1 (0 = perfect grid) | `f1` distance to nearest point, `f2` second nearest, `edge` = f2 − f1 (0 at cell walls), `cell` = random value per cell                                              |
| `subdivision` | Recursive box splitting: rooms of varying sizes, joined by doorways and corridors | `root_size [I;x,y,z]`, `min_size [I;x,y,z]`, `max_size [I;x,y,z]` (larger boxes always split; default the root size), `split_chance` (default 0.75), `axis_weights [D;x,y,z]` (default 1 each; 0 never splits that axis), `doors {width, height, spacing, level, wide_chance}` (see below; default none), `corridors {chance, width}` (default none) | `wall` blocks to the nearest side face (x or z), `floor` / `ceiling` blocks above the room's bottom layer and below its top layer, all 0 in the room's outermost blocks; `room` random value per room; `size` room volume as a share of a root box, both in [-1, 1]; `door` 1 in a doorway, -1 elsewhere |
| `wave`        | Periodic bands                                      | `shape`: `sine` / `triangle` / `saw` / `square`; `direction [D;x,y,z]`; `phase`                                     | `value`                                                                                                                                                              |
| `white`       | An independent random value per cell (no smoothing) | `cell [I;x,y,z]`, default 1×1×1                                                                                     | `value`                                                                                                                                                              |

How the primitives serve the target cases:

- **Tendrils and spaghetti caves:** two `simplex` fields, combined in density (see the recipes below).
- **Cube-ish endless libraries:** `cellular` with `chebyshev` and `jitter:0`, or `subdivision` for rooms of mixed sizes. The `wall` and `floor` channels mark where shelves, floors and doorways go.
- **Building interiors:** `subdivision`, where `room` picks each room's style and `size` separates halls from closets.

Subdivision doorways and corridors:

- **Doorways connect every room.** With `doors`, each wall a split makes across x or z gets doorways, and so does each face between root boxes. Each half of a split is connected inside itself, so every room can be reached from every other. A doorway is `width` blocks wide (default 3) and `height` tall (default 3), starting one block above the bottom of the box that was split. A wall gets one doorway per `spacing` blocks of its length (default 16), and always at least one. `level` repeats doorways every that many blocks up a box (0, the default, for only the bottom), for boxes several storeys tall. `wide_chance` is the chance a doorway becomes a wider opening, up to its share of the wall. The `door` channel is 1 in the room's outermost side blocks wherever a doorway passes, so a carver of `door` above 0 opens them. Splits across y get no doorways: storeys connect only through rooms tall enough to span them.
- **Corridors are rooms too.** With `corridors`, a split across x or z leaves a corridor between its halves with chance `chance`: a room `width` blocks wide (default 5, its walls included) that runs the whole length of the box and never splits again. Its walls get doorways like any other.
- **Waves, terraces, strata:** `wave`, or a `quantize` transform.
- **Mountains:** `simplex` with `fractal:{mode:"ridged"}`.
- **Speckle and scatter:** `white`.

# Density Functions

A density function is a tree of nodes computing a scalar for any (x, y, z). The terrain uses `> 0 = solid`, but the same machinery feeds parameters, block-rule conditions, fluid levels and feature conditions.

**Every node type must provide two things:**

- `value(x, y, z)`
- `bounds(box) → [min, max]`, for whole-chunk early-outs. Standard interval arithmetic covers this.

On top of that, every node knows which axes it depends on (worked out automatically), so subtrees that only use x and z are cached per column.

## Node catalogue

### Sources

| Node | Fields | Output |
| --- | --- | --- |
| `constant` | `value` | the value (or write a bare number) |
| `noise` | `noise` (ID or inline), `channel`, optional `salt`, `wavelength` override | noise value |
| `axis` | `axis`: `x` / `y` / `z` | the raw coordinate |
| `parameter` | `id` | the value of a named parameter |
| `ref` | `id` | another density file |

### Arithmetic

| Node | Fields |
| --- | --- |
| `add`, `mul`, `min`, `max` | `args [N;...]` |
| `neg`, `abs`, `square`, `cube` | `arg` |
| `clamp` | `arg`, `min`, `max` |
| `remap` | `arg`, `from [D;a,b]`, `to [D;c,d]`. Linear, not clamped |
| `spline` | `arg`, `points [N;{x,y}...]`, `interp`: `linear` / `cubic`. Shaping curves, like the old height curve |
| `lerp` | `t`, `a`, `b` |
| `smooth_min`, `smooth_max` | `args`, `k`. Blends shapes together without creases |
| `step` | `arg`, `threshold`, `below`, `above` |
| `range_mask` | `arg`, `min`, `max`, `falloff`. 1 inside the range, easing to 0 outside |

There's no general division or `pow`: they make bounds hard to compute and can blow up. `square` / `cube` / `spline` cover the useful cases.

### Coordinate transforms

These change where the child is evaluated, not its value.

| Node | Fields | Use |
| --- | --- | --- |
| `translate` | `arg`, `offset [D;x,y,z]` | move a pattern |
| `scale` | `arg`, `factor [D;x,y,z]` | stretch: flatten caves, tall mountains |
| `rotate` | `arg`, `axis`, `degrees` | break up grid alignment. The trig is done once, at load time |
| `warp` | `arg`, `by [N;dx,dy,dz]`, `amplitude` | domain warp, for organic swirls and twisted tendrils |
| `repeat` | `arg`, `period [I;x,y,z]` (0 = no repeat on that axis) | endless tiling: library floors, pillar halls |
| `mirror` | `arg`, `axes` | symmetry |
| `quantize` | `arg`, `step [I;x,y,z]` | blocky or terraced results |

### Shapes

Signed-distance style. The convention is **positive inside**, so a shape can be used as terrain directly.

| Node | Fields |
| --- | --- |
| `sphere` | `center`, `radius` |
| `box` | `center`, `half_size [D;x,y,z]`, `rounding` |
| `cylinder` | `center`, `axis`, `radius`, `half_height` |
| `plane` | `normal`, `offset` (positive on one side) |

### Sampling

| Node | Fields | Use |
| --- | --- | --- |
| `interpolated` | `arg`, `cell [I;x,y,z]` | evaluate `arg` on a coarse grid and interpolate. Works both as the speed-up and as smoothing |
| `blur` | `arg`, `radius` | a large-scale average, built on `interpolated` with a coarse cell. This is how `enclosure` gets made |

## Operations

- **Union** (add solid): `max(a, b)`
- **Carve** (subtract): `min(terrain, carver)`, where `carver` is positive except inside the hole
- **Intersect**: `min(a, b)`
- **Blend**: `smooth_max` / `smooth_min`, or `lerp` driven by a parameter

## Recipes

Plain overworld, where the surface comes entirely from the data:

```
{type:"add", args:[N;
  {type:"spline", arg:{type:"parameter", id:"lotomation:continentalness"},
   points:[N;{x:-1.0,y:-200.0},{x:0.0,y:0.0},{x:0.6,y:80.0},{x:1.0,y:600.0}]},
  {type:"neg", arg:{type:"axis", axis:"y"}},
  {type:"mul", args:[N;{type:"noise", noise:"lotomation:overhangs"}, 24.0]}]}
```

Spaghetti caves and tendrils, where two noise fields are both near zero:

```
// tunnel field: negative inside a thin tube
{id:"lotomation:caves/spaghetti", type:"add", args:[N;
  {type:"max", args:[N;
    {type:"abs", arg:{type:"noise", noise:"lotomation:spaghetti_a"}},
    {type:"abs", arg:{type:"noise", noise:"lotomation:spaghetti_b"}}]},
  -0.05]}

// carve tunnels out of terrain
{type:"min", args:[N;{type:"ref", id:"lotomation:overworld/base"}, {type:"ref", id:"lotomation:caves/spaghetti"}]}

// solid tendrils floating in air: negate the same field and union it
{type:"max", args:[N;{type:"ref", id:"lotomation:void"}, {type:"neg", arg:{type:"ref", id:"lotomation:caves/spaghetti"}}]}
```

Endless library: cube rooms 16×8×16 with walls and floors 1 block thick:

```
{id:"lotomation:library/structure", type:"max", args:[N;
  // walls: each room's outermost blocks, so 2 blocks thick where rooms meet
  {type:"step", arg:{type:"noise", noise:"lotomation:library_cells", channel:"wall"}, threshold:0.5, below:1.0, above:-1.0},
  // floors: each room's bottom layer
  {type:"step", arg:{type:"noise", noise:"lotomation:library_cells", channel:"floor"}, threshold:0.5, below:1.0, above:-1.0}]}
// lotomation:library_cells = {type:"subdivision", root_size:[I;64,32,64], min_size:[I;8,8,8], ...}
// doorways: min() with a carver that is negative where the `door` channel is above 0, when
// library_cells has `doors`. The Strange world type's endless halls (density/strange/halls*.kvt)
// are built this way.
// block rules then choose bookshelf vs planks with a density condition on the `wall` channel
```

Rolling waves in terrain: a `wave` added to the surface spline, run through `warp` so the crests aren't straight lines.

Mountains: `ridged` simplex, multiplied by `spline(erosion)`, so they only rise where erosion is low.

Terraces: `quantize` with step `[I;1,6,1]` around the height term, or a staircase-shaped `spline`.

# Parameters

```
{density:"lotomation:climate/temperature_field", display_range:[D;-1.0,1.0]}
```

A named density function used to select biomes. A world type lists which parameters it uses, and biomes give ranges in the same units, which are the density output, usually [-1, 1]. `display_range` is only for debug views.

# Terrain Styles

The design is in [Cubic Chunk Generation: Terrain Styles](Cubic%20Chunk%20Generation.md#terrain-styles). A terrain style is one region's terrain shape plus where it applies, in its own file under `worldgen/terrain_style/`.

```
// worldgen/terrain_style/mountains.kvt
{kind:"shape",
 weight:{type:"range_mask", arg:{type:"parameter", id:"lotomation:erosion"}, min:-1.0, max:-0.3, falloff:0.2},
 density:{type:"add", args:[N;
   {type:"mul", args:[N;
     {type:"noise", noise:"lotomation:mountains/ridged"},
     {type:"spline", arg:{type:"parameter", id:"lotomation:erosion"},
      points:[N;{x:-1.0,y:1800.0},{x:-0.3,y:200.0}]}]},
   {type:"neg", arg:{type:"axis", axis:"y"}}]},
 tags:[T;"lotomation:overworld_styles"]}

// worldgen/terrain_style/chasms.kvt
{kind:"overlay", op:"carve", priority:100,
 weight:{type:"range_mask", arg:{type:"noise", noise:"lotomation:chasms/region"}, min:0.6, max:1.0, falloff:0.1},
 density:"lotomation:chasms/slot",
 interpolation:[I;1,8,1],
 tags:[T;"lotomation:overworld_styles"]}

// worldgen/terrain_style/floating_islands.kvt
{kind:"overlay", op:"union", priority:50,
 weight:{type:"range_mask", arg:{type:"noise", noise:"lotomation:islands/region"}, min:0.7, max:1.0, falloff:0.15},
 density:{type:"mul", args:[N;
   {type:"range_mask", arg:{type:"axis", axis:"y"}, min:250.0, max:550.0, falloff:50.0},
   {type:"noise", noise:"lotomation:islands/shape"}]},
 tags:[T;"lotomation:overworld_styles"]}
```

| Field           | Applies to | Meaning                                                                                                                        |
| --------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `kind`          | all        | `shape` (part of the weighted average that makes the base surface) or `overlay` (applied on top of it)                          |
| `weight`        | all        | A density, clamped to 0..1: how strongly the style applies. May use parameters and noise, never anything that reads terrain     |
| `density`       | all        | The style's terrain, `> 0` = solid, like any density                                                                            |
| `op`            | overlay    | `union` (adds solid, like islands) or `carve` (removes it, like chasms)                                                         |
| `priority`      | overlay    | Overlays apply from low to high priority; ties are broken by ID                                                                 |
| `interpolation` | overlay    | Optional sampling cell for this style's `density`. Such overlays apply after the others, at every block, so finer cells keep thin shapes sharp |
| `tags`          | all        | Accepted but not used yet: world types list styles by ID until tags are supported                                               |

How the engine combines them, with `w` the clamped weight and `s` the style's density:

- **Shapes**: `base = (sum(w * s) + max(0, 1 - sum(w)) * f) / max(1, sum(w))`, where `f` is the world type's `fallback_style`. So where the shape weights add up to less than 1, the fallback fills the rest. Bounds are the lowest and highest bounds of the shapes (and fallback) that can contribute.
- **Union overlay**: `terrain = max(terrain, lerp(w, -M, s))`. At weight 0 the overlay is `-M`, which never wins a `max`.
- **Carve overlay**: `terrain = min(terrain, lerp(w, M, s))`, the same idea for holes.
- `M` is the world type's `style_fade` (for example 64): how far out of range a faded-out overlay sits. A larger value fades it more sharply at the edge of its weight.
- A style whose weight is 0 at a point has no effect there. Overlays with their own `interpolation` are skipped in any chunk where their weight bounds are `[0, 0]`.
- Errors when data loads: a `kind` other than `shape` / `overlay`, an `op` other than `union` / `carve`, `op` / `priority` / `interpolation` on a shape, a fallback that is an overlay, and a weight that reads terrain (any listed style's density, the fallback's, or the world type's `density`).

**Parameters from styles.** Every style's weight is also readable as the parameter `style:<id>`, both in density (`{type:"parameter", id:"style:lotomation:chasms"}`) and in biome climate ranges:

```
// worldgen/biome/sky_meadow.kvt
{climate:{"style:lotomation:floating_islands":[D;0.5,1.0], temperature:[D;0.0,0.6]},
 block_rules:"lotomation:grassy",
 tags:[T;"lotomation:overworld_biomes"]}
```

The quotes around the key are needed because it contains a `:` (see [KVT](../User%20Data/KVT.md)). The weight is clamped to 0..1, and a world type only adds a `style:` parameter when one of its biomes names it.

# Biomes

```
{climate:{temperature:[D;0.1,0.7], precipitation:[D;-1.0,-0.4], enclosure:[D;-1.0,-0.2]},
 weight:1.0,
 block_rules:"lotomation:grassy",
 visual:{sky_light:1.0, ambient:[F;1.0,1.0,1.0], fog:"lotomation:clear"},
 tags:[T;"lotomation:overworld_biomes","lotomation:forest_biomes"]}
```

- `climate`: a range per parameter name. Parameters the biome leaves out match anything.
- Selection uses the existing nearest-midpoint algorithm. `weight` breaks ties and lets rare biomes be rare.
- No features are listed here: placed features choose biomes by tag.

# Block Rules

An ordered list where the first match wins. Nested lists act as groups. Any rule without a match falls through to the world type's default block.

```
{rules:[N;
  {if:{type:"air_above", max:1}, then:{block:"lotomation:grass"}},
  {if:{type:"air_above", max:4}, then:{block:"lotomation:dirt"}},
  {if:{type:"air_below", max:1}, then:{block:"lotomation:moss"}},
  {if:{type:"density", id:"lotomation:strata/basalt", min:0.0}, then:{block:"lotomation:basalt"}},
  {then:{block:"lotomation:stone"}}]}
```

Condition types:

| Condition | Fields |
| --- | --- |
| `air_above`, `air_below` | `min`, `max`. Measured in blocks, capped at 16 |
| `steepness` | `min`, `max` |
| `biome` | `ids [T;...]` (tags allowed) |
| `density` | `id` or inline, `min`, `max`. The general escape hatch: any density field can drive block choice |
| `fluid` | `adjacent: true/false` |
| `sky_open` | `distance` (how far up to check). See [Final Pass](Features%20and%20Structures.md#final-pass-snow-and-ice) |
| `below` | `blocks [T;...]` (tags allowed): the block under the cell, as the terrain and block rules give it. For features |
| `all`, `any`, `not` | `of [N;...]` |

`then` can also be `{rules:"other_rule_file"}` to reuse rule sets.

# Fluids

- `{type:"none"}`
- `{type:"level", level:<density>, fluid:"lotomation:water"}`. Open space below the level fills. An ocean is `level: 0`.
- `{type:"aquifer", cell:[I;16,12,16], level:<density>, fluid_rules:[N;...]}`. Each cell picks its own level, and walls appear where neighbouring cells disagree.

# Features

A feature says what gets built; a placed feature says where and how often. How placement works, at any size and across chunk borders, is in [Features and Structures](Features%20and%20Structures.md).

Feature types:

| Type | Fields |
| --- | --- |
| `block` | `blocks` (weighted). One block in its own cell, for grass tufts and flowers |
| `tree` | `species`, which gives its shape and ranges |
| `column` | `block`, `height` range, `direction` (up / down), for spikes and stalactites |
| `blob` | `block`, `size` range, `replace` (block tag), for boulders |
| `scatter` | `feature`, `count`, `radius`: a small group of another feature |
| `template` | `template`, `rotation`: `random` / `none` |

```
// feature: lotomation:grass_tuft
{type:"block", blocks:[N;{block:"lotomation:grass_tuft", weight:1}]}

// placed_feature: tufts on grass, in patches
{feature:"lotomation:grass_tuft",
 biomes:"#lotomation:grassy_biomes",
 layer:"small",
 placement:[N;
  {type:"each_floor", chance:0.3},
  {type:"condition", if:{type:"below", blocks:[T;"lotomation:grass"]}},
  {type:"condition", if:{type:"density", id:"lotomation:vegetation/meadows", min:0.2}}]}

// tree_species: lotomation:oak
{type:"broadleaf", trunk:"lotomation:oak_log", leaves:"lotomation:oak_leaves",
 height:[D;7.0,16.0], crown_start:[D;0.3,0.5], crown_radius:[D;2.5,6.0], leaf_radius:[D;1.5,2.5]}

// placed_feature: an oak forest
{feature:{type:"tree", species:"lotomation:oak"},
 biomes:"#lotomation:forest_biomes",
 layer:"large",
 placement:[N;
  {type:"cells", size:[I;8,32,8], candidates:2, spacing:{min:4.0, max:9.0, by:{type:"noise", noise:"lotomation:forest_density"}}},
  {type:"attach", to:"floor"},
  {type:"condition", if:{type:"below", blocks:[T;"lotomation:grass","lotomation:dirt"]}}]}
```

Placement modifiers:

| Modifier | Fields |
| --- | --- |
| `each_floor` | `chance`. Every floor cell rolls once; only for features that stay inside their cell |
| `cells` | `size` (`[I;x,y,z]`, or one number for x and z with a height of 32), `candidates`, `spacing` (`min`, `max`, optionally `by`: a density clamped to 0..1 that moves the spacing from `max` toward `min`). Each candidate stands on the first floor below it in its cell; candidates are thinned so none is within the spacing of a stronger one. For the large layer |
| `chance` | `p` |
| `attach` | `to`: `floor` / `ceiling` / `wall` / `inside_solid` / `in_air`, `search` (max blocks to scan) |
| `axis_range` | `axis`, `min`, `max` |
| `condition` | any block-rule condition |

- `layer` is `large` (trees, boulders) or `small` (single blocks, the default). Within a layer, lower priorities go first, then by ID; a position holds the first feature that lands in it.
- Conditions on an `each_floor` position test the open position itself: `air_above` and `air_below` are 0 there, and `below` is the block under it. `below` takes block IDs; block tags come later.
- Biome lists in placed features take IDs and `#tags`; a biome's tags are its `tags` list.
- A feature's maximum extent is derived (for trees, from the species' largest height, crown and leaves); the layer uses it to decide how far around a chunk to look.
- Tree species: every shape takes `height` (blocks), `crown_start` (share of the height where the crown begins), `crown_radius` and `leaf_radius` (blocks), each a range every tree draws its own value from.
  - `broadleaf` grows by space colonization. Optional: `crown` (`round`, `flat` or `vase`), `trunk_width` (1 or 2), `forks` (how many stems the trunk splits into, a range), `roots` (how far buttress roots reach, a range) and `hang` (`{block, chance, length}`: a block such as vines hanging from the crown's underside). A species that gives none of them grows as a plain broadleaf.
  - `conifer` is a straight trunk with whorls of branches every `tiers` blocks (a range), shortening toward the top; `flat_tiers:true` makes wide, flat plates, like a cedar's. `roots`, `hang` and `trunk_width` work here too.
  - `stalks` is a clump of `stalks` (a range) thin stalks within `crown_radius` of the middle, with tufts of leaves every other block from `crown_start` up, like bamboo. The trunk block is the stalk.
- The large layer goes in before the small one; tree blocks only fill air, and logs also replace leaves. Small features only fill air that is left.

# Structures

How structures are placed and fitted to the ground is in [Features and Structures](Features%20and%20Structures.md#structures).

```
// template: lotomation:lone/well
{ground:3,
 palette:[N;
  {key:".", block:"air"},
  {key:"c", block:"lotomation:cobblestone"},
  {key:"~", block:"lotomation:water"},
  {key:"f", block:"lotomation:oak_fence"},
  {key:"s", block:"lotomation:roof_tile_slab[half=bottom]"}],
 layers:[N;
  {rows:[T;"     "," ccc "," ccc "," ccc ","     "]},
  {rows:[T;"     "," ccc "," c~c "," ccc ","     "]},
  ...
  {rows:[T;"sssss","sssss","sssss","sssss","sssss"]}]}

// structure: lotomation:lone/well
{type:"template", template:"lotomation:lone/well", rotation:"random",
 anchor:{min_air:5, max_step:2},
 adapt:{foundation:{block:"lotomation:cobblestone", max_depth:3}, carve:{max_height:4},
        budget:{cut:40, fill:40}},
 clearance:1}

// structure_set: lotomation:lone_places
{structures:[N;
  {id:"lotomation:lone/woodcutter_cabin", weight:3},
  {id:"lotomation:lone/well", weight:2}],
 spacing:640, separation:96, chance:0.6,
 biomes:[T;"lotomation:plains","lotomation:forest"],
 y_range:[I;-8,240]}
```

- **Templates** are plain KVT like every other worldgen file, so they stay human readable and can be edited and extended by hand.
  - `layers` go from the bottom up. Each layer's `rows` run north to south, and each row's characters west to east; every layer has the same rows and lengths.
  - `palette` maps one character to a block, which can name states (`mod:name[key=value,...]`) or be `air`. A space keeps whatever the ground has there, so a well can sink into the ground without digging a pit around it.
  - `ground` is how many layers go below the ground the structure stands on: 0 stands on it, 1 sinks a floor into it.
  - `anchors` names points people aim at, `{name:"sleep", at:[I;x,y,z]}` with the cell counted from the template's north-west bottom corner. They turn with the template. A bed's head is `sleep`, a chair at a table `eat`, a bench `sit`; a building's door is `door`.
  - A container will reference a loot table instead of fixed contents ([Loot Tables](#loot-tables)).
- **Structures:**
  - `type` is `template`, built from one `template`; `building`, put together from a `building` ([Buildings](#buildings)); `group`, several structures placed together ([Groups](#groups)); or `village`, houses along lanes ([Villages](#villages)). `jigsaw` comes later.
  - `rotation` is `random`, a quarter turn rolled per instance, or `none`.
  - **Anchor** (`anchor`): `min_air` (open blocks above the anchor, 4 by default) and `max_step` (how far any column's ground may be from the anchor's height, 3 by default). `height_span` is how far the ground under it must span from its lowest to its highest, least and most: `[I;0,1]` asks for flat ground, `[I;4,64]` for steep. A structure of one piece takes it, not a group or village. Anchor types other than the floor come later.
  - **Adaptation** (`adapt`):
    - `foundation`: `block` fills below down to the ground, at most `max_depth` (4 by default); without a block, gaps stay open.
    - `carve`: `max_height` clears the ground above the template, at most that high (4 by default).
    - `budget`: how many blocks it may `cut` and `fill`; a candidate over budget is rejected.
  - `clearance` (2 by default) is how far across and above it trees and plants keep away.
  - `tags` lists its tags, which `/locate structure #tag` finds it by.
- **Structure sets:**
  - `structures` (weighted), and `biomes` as IDs or `#tags`. A world type takes every set naming any of its biomes, as it does placed features, so a mod adds structures without editing the world type.
  - `spacing` is the cells' size across, in blocks. A structure starts at least `separation` in from its cell's east and south edges, so neighbors never touch.
  - `chance` (1 by default) is how likely a cell is to try.
  - `y_range` bounds the anchor's height (-64 to 320 by default); the search for the ground starts at its top.
  - `priority` (0 by default) orders the sets, low first, ties by ID. A structure whose footprint would overlap one an earlier set placed gives way, so villages, at priority -10, keep hamlets and lone places out, and a lone place never stands inside a hamlet.

## Settlements Option

The world option `settlements` (`none`, `sparse`, `normal`, `dense`; [Spacing](../People/Settlements.md#spacing)) changes the sets and roads that say how:

```
// structure_set: lotomation:villages
{structures:[N;{id:"lotomation:village/village"}], spacing:3000, separation:700, ...,
 settlements:{sparse:{spacing:5500, separation:1300}, dense:{spacing:2000, separation:600}}}
```

- **`settlements` on a structure set** marks it as places people live, even when empty (`{}`). `none` leaves out every marked set, and every road that needs one.
- `sparse` and `dense` give their own `spacing`, `separation` and `chance`; what one leaves out stays as in `normal`, which is the set as written.
- **On a road kind**, `sparse` and `dense` give their own `max_length` and `stop_spacing`.
- Every level is checked when the data is compiled, not only the one the world uses. `worldgen` commands take `--settlements`.

## Groups

A group places several structures together, such as a hamlet's houses, barn and fields around its well. Its middle piece is placed like any structure; the others stand in a ring around it, each turned so its front (the south side as written) faces the middle, and each fitted to its own ground, so a hamlet follows a slope instead of sitting on one slab.

```
// structure: lotomation:hamlet/hamlet
{type:"group",
 group:{center:"lotomation:lone/well", always:[T;"lotomation:hamlet/barn"],
        pieces:[N;{id:"lotomation:lone/cottage", weight:4}, {id:"lotomation:lone/farmhouse"},
                {id:"lotomation:hamlet/field", weight:2}],
        count:[I;4,7], radius:[I;14,34], gap:3, path:"lotomation:dirt_path", path_width:2,
        steps:"lotomation:cobblestone_stairs[facing=north,half=bottom,shape=straight]"},
 anchor:{max_step:8}, clearance:4}
```

- `center` is the structure in the middle (optional). Without one, the middle needs only ground in one of the set's biomes.
- `always` are placed once each, first, such as a hamlet's one trade; `pieces` (weighted, as in a structure set) fill the rest. `count` is how many stand around the middle, fewest and most (3 to 6 by default), counting the ones always placed; if fewer than the fewest fit, the cell holds nothing.
- `radius` is how far each piece's middle is from the group's, nearest and farthest (10 to 30 by default). Each piece tries a dozen places in the ring and keeps `gap` blocks (3 by default) from every piece already placed; one that fits nowhere is left out.
- Pieces keep their own `anchor` and `adapt`; the group's `anchor` `max_step` is how far a piece's anchor may be above or below the middle's. Its `clearance` keeps trees and plants out of the whole group, paths included, so a hamlet stands in a clearing.
- `path` (optional) is the block laid on top of the ground from each piece's `door` anchor, or its middle if it has none, to the middle piece, `path_width` wide (2 by default, at most 4). It starts straight out of the door, takes the cheapest way around pieces, water and steep ground, and stops at the first path or piece it meets; where there is no way, it runs straight and stops at what is in its way.
- `steps` (optional), stairs written rising to the north, are laid where a path climbs.
- A group's pieces can't be groups or villages.

## Villages

A village is laid out along lanes. A middle piece stands on a green with public places around it facing it; lanes wander out from the middle over the ground, with side lanes off them; houses line both sides of every lane facing it, nearest the green first; and outskirts such as fields take the lanes' far ends.

```
// structure: lotomation:village/village
{type:"village",
 village:{center:"lotomation:lone/well",
          around:[T;"lotomation:village/tavern", "lotomation:village/headman_house",
                  "lotomation:village/shrine"], green:18,
          houses:[N;{id:"lotomation:village/cottage", weight:3},
                  {id:"lotomation:village/farmhouse", weight:2}],
          count:[I;40,90],
          outskirts:[N;{id:"lotomation:hamlet/field", weight:3}, {id:"lotomation:hamlet/barn"}],
          outskirts_count:[I;8,16],
          lanes:[I;3,5], length:[I;150,260], branches:[I;4,9], branch_length:[I;60,120],
          lane:"lotomation:dirt_path", lane_width:3, path:"lotomation:dirt_path", path_width:1,
          works:{steps:"lotomation:cobblestone_stairs[facing=north,half=bottom,shape=straight]",
                 fill:"lotomation:dirt", deck:"lotomation:oak_planks",
                 railing:"lotomation:oak_fence[...]", max_bridge:24, max_cut:3},
          gap:2, setback:2},
 anchor:{max_step:24}, clearance:4}
```

- **Where it stands:** a village tries six sites in its cell, keeping the first where its `center` fits in one of the set's biomes and at least the fewest houses fit; otherwise the cell gives the reason from the site where most houses fit.
- **The green:** `around` (optional) are public places, each placed once around the middle within about `green` blocks (16 by default) and facing it, before any lane. Houses keep out of the green.
- **Lanes:** `lanes` run out from the middle, evenly spread with a little jitter, each `length` blocks long (80 to 160 by default); `branches` side lanes (2 to 6 by default) leave them past the green at right angles, `branch_length` long (30 to 80 by default). A lane walks out a point every 4 blocks, turning a little at each. Where water, ground more than 2 blocks up or down, a public place or another lane is in its way, it turns up to about 45 degrees to get around; if it still can't go on it ends there. It also ends where it strays more than the village's `anchor` `max_step` above or below the middle. `lane` is the block laid on top of the ground, `lane_width` wide (3 by default, at most 5).
- **Lane works:** `works` (optional) builds lanes instead of only laying them on the ground.
  - Between its points a lane runs at an even slope, climbing at most 2 blocks from one to the next. The ground is cut away or banked up with `fill` to meet it, by at most `max_cut` blocks (3 by default, at most 8), and `steps`, stairs written rising to the north, lie where it climbs.
  - Where a lane can't turn aside from water or a drop, a level bridge of `deck` with `railing` along its sides goes straight on to the first dry ground within `max_bridge` blocks (24 by default, at most 64). `railing` is written with its joined sides as states, which are set to join along the bridge.
  - Paths from doors to lanes use the same steps, and all paths find their way as a group's do ([Groups](#groups)).
- **Houses:** `houses` (weighted) stand beside the lanes, `setback` blocks (1 by default) back from a lane's edge and `gap` blocks (3 by default) from every other piece, each turned so its front faces its lane and fitted to its own ground within its own `max_step` (plus 4) of the lane's height there. `count` is how many, fewest and most (40 to 80 by default); with fewer than the fewest, the site fails.
- **Outskirts:** `outskirts` (weighted, optional) take the places farthest along the lanes first, before any house, `outskirts_count` of them (none by default).
- `path` (optional) runs from each piece's `door` anchor to the nearest lane it meets, or to the middle for public places, `path_width` wide (1 by default).
- **Footprints by parts:** trees and plants keep `clearance` away from each piece and each stretch of lane, not the whole village, so woods can stand between its houses. Later sets' structures keep out of the whole village's box.
- A village's pieces can't be groups or villages.

### Towns

A town is a village with three more things, all optional, so the same type lays out both:

```
// structure: lotomation:town/town
{type:"village",
 village:{center:"lotomation:town/fountain",
          around:[T;"lotomation:town/inn", "lotomation:town/chapel", "lotomation:town/smithy",
                  "lotomation:town/notice_board", "lotomation:town/stall", ...],
          green:26, square:"lotomation:stone_bricks",
          square_steps:"lotomation:stone_brick_stairs[facing=north,half=bottom,shape=straight]",
          houses:[N;{id:"lotomation:village/cottage", weight:3}, {id:"lotomation:village/farmhouse"}],
          count:[I;300,640],
          core:[N;{id:"lotomation:town/stone_house"}], core_radius:190, core_gap:0,
          lanes:[I;6,8], length:[I;280,400], branches:[I;16,24], branch_length:[I;90,170],
          lane:"lotomation:cobblestone", lane_width:5,
          side_lane:"lotomation:dirt_path", side_lane_width:3, back_lanes:true, ...},
 anchor:{max_step:28}, clearance:4}
```

- **A square:** `square` paves the green, a square `green` blocks each way from the middle, flat at one height: the middle of the heights of the ground under it, so it cuts about as much as it fills, by at most 8 blocks a column. The middle and the public places on it stand at its height. Where the ground around it is higher or lower, rings of `square_steps` (stairs written rising to the north; the square's block when not given) step up or down to the ground a block at a time, up to 8 rings out. Lanes cross the square at its height and leave it by the steps; they and paths aren't laid over it or its steps, and houses keep 2 blocks off it.
- **Streets and side lanes:** `side_lane` and `side_lane_width` make side lanes of another block and width than the main lanes from the green (the lanes' by default), such as cobbled streets with earthen lanes off them.
- **Back lanes:** `back_lanes:true` (false by default) runs a side lane behind each row of houses along every lane, beyond the houses' depth, joined to the lane it backs at both ends by short side lanes, with a second row of houses along it. Only stretches at least 4 points long that keep to the ground and clear of other pieces and lanes are laid, so a town on rough ground gets fewer.
- **A core:** houses whose place along a lane is nearer the middle than `core_radius` come from `core` (weighted) instead of `houses`, such as stone town houses near the square and timber ones past them. `core_gap` (the `gap` by default) is how far core houses keep from other pieces; at 0 they stand wall to wall in rows. In the core there is a place beside the lanes every block instead of every few, so rows close up.

## Buildings

A building is put together from parts instead of drawn whole, so one file makes many different houses. Each instance rolls its size, splits its storeys into rooms and furnishes them from its own seed.

```
// material_set: lotomation:timber_thatch
{wall:"lotomation:plaster", frame:"lotomation:oak_log[axis=y]", sill:"lotomation:cobblestone",
 floor:"lotomation:oak_planks", inner_wall:"lotomation:oak_planks", gable:"lotomation:oak_planks",
 roof_stairs:"lotomation:thatch_stairs[facing=east,half=bottom,shape=straight]",
 roof_slab:"lotomation:thatch_slab[half=bottom]", window:"lotomation:window[facing=north]",
 door:"lotomation:oak_door[facing=north,half=lower,hinge=left,open=false]",
 ladder:"lotomation:oak_ladder[facing=north]"}

// room: lotomation:bedroom
{area:[I;6,48],
 items:[N;
  {template:"lotomation:furniture/bed", place:"wall", count:[I;1,2]},
  {template:"lotomation:furniture/lantern", place:"corner"},
  {template:"lotomation:furniture/crate", place:"corner", count:[I;0,1]}]}

// building: lotomation:farmhouse
{width:[I;9,11], depth:[I;11,15], storeys:[I;2,2], storey_height:4,
 materials:"lotomation:timber_thatch", window_spacing:3,
 rooms:{min_size:4, max_size:7, split_chance:0.7, first:"lotomation:hall",
        kinds:[N;{id:"lotomation:bedroom", weight:3}, {id:"lotomation:kitchen"},
              {id:"lotomation:storeroom"}]}}

// structure: lotomation:lone/farmhouse
{type:"building", building:"lotomation:farmhouse", rotation:"random", ...}
```

- **Material sets** give a block for each role. `wall` and `floor` are needed. `frame` (corner posts and the beams along upper floors), `sill`, `inner_wall`, `gable` and `roof_stairs` fall back to `wall`, and `roof_slab` to `roof_stairs`. Without `window`, `door` or `ladder` there are none: an open doorway instead of a door. A `frame` block with an `axis` state stands up at corners and lies along the walls as beams.
  - Blocks are written for one direction and turned for the others. `roof_stairs` is the west slope, rising east. `window` is for the north and south walls. `door` is the lower half of a door in the south wall; its `half` becomes `upper` above. `ladder` is against a wall to its north.
- **Buildings:**
  - `width` (west to east, across the roof's slope) and `depth` (north to south, along the ridge) are ranges, outer walls included, from 4 to 64. `storeys` is a range from 1 to 8 (1 by default), and `storey_height` (4 by default, at least 3) counts a floor and the room above it.
  - `rooms`: each storey splits into rooms with `subdivision`'s splitter, at least `min_size` and at most `max_size` across, a room's wall on one side included, and `split_chance` (0.6 by default). The door opens into a ground floor room of kind `first`; every other room picks from `kinds` by weight among those whose `area` fits, or stays empty.
  - `window_spacing` (3 by default; 0 for none) spaces windows along the outer walls, centered, one block above the floor's first, where nothing inside meets the wall.
  - `households` (0 by default) is how many households live in the whole building, and `households_per_storey` (0 by default) how many more live on each storey it was rolled: a cottage has one, a town house of three storeys one to each floor, a barn or a chapel none. [Population](../People/Population.md#households) puts a household in each. `worldgen structures` adds them up for each village and town.
  - In `rooms`, a kind's `upper_weight` is its weight above the ground floor (its `weight` when not given), so bedrooms can be mostly upstairs and the kitchen always down; a weight of 0 keeps a kind off those floors.
  - `roof` is `gable` (the default), `steep` (rising two blocks and one in turn, with eaves a block past the walls at its ends) or `flat` (a floor with a low wall around it). `raise` (0 by default) stands the building that many blocks above the ground on posts, with steps up to its door.
  - A building of more than one storey needs a `ladder`.
- **Rooms:** `area` is the floor a kind fits, least and most (any by default). `items` are templates written with their back to the north, placed in order: `wall` against a wall, `corner` in a corner, `middle` away from the walls in a random turn, each `count` times (a range, 1 by default). A piece goes only where people can still reach the door, the ladder, every doorway and every piece already placed; one that fits nowhere is left out. Its anchors become the building's.
  - An `open` room (false by default) on the top storey under a flat roof has beams over it instead of a roof, as a courtyard.
- **What gets built:**
  - A `gable` roof pitches east and west from the tops of the walls to a ridge: stairs, with a slab along the ridge over an odd width and gables at the ends.
  - Walls between rooms are one block thick, with a doorway two blocks tall through enough of them to reach every room from the door, or upstairs from the ladder.
  - The ladder stands against an outer wall, through a hole in each upper floor, where every storey has room for it.
  - The door is in the south wall. The template keeps a row of yard behind the building and three in front, stepping up a block a row, so ground above the floor is cut away in steps up from the door.

## Settlement Styles

How places people live look in a group of biomes, with the same plans ([Cultures](../People/Settlements.md#cultures)).

```
// settlement_style: lotomation:jungle
{biomes:[T;"lotomation:jungle", "lotomation:bamboo_forest", ...],
 materials:[N;{from:"lotomation:timber_thatch", to:"lotomation:jungle_teak"},
              {from:"lotomation:stone_tile", to:"lotomation:jungle_mahogany"}],
 blocks:[N;{from:"lotomation:oak_planks", to:"lotomation:teak_planks"},
           {from:"lotomation:oak_log", to:"lotomation:kapok_log"}],
 raise:2}
```

- **The biome at a settlement's middle picks the style,** so a whole village has one. Only sets marked with `settlements` are styled; with no style for the biome, places are built as written. Two styles naming the same biome is an error.
- **`materials`** swaps the material sets buildings use. **`blocks`** swaps blocks in templates, foundations, squares, lane works and steps, keeping their states; lanes, paths and furniture keep theirs.
- **`roof`** and **`raise`** replace the building's own. **`rooms`** adds kinds of room to pick from, by weight.


# Roads

Kinds of road between settlements; see [Roads](Roads.md). Each file is one kind.

```
// road: lotomation:road
{sites:[T;"lotomation:towns"], link:"neighbors", max_length:12000, width:5,
 surface:"lotomation:gravel", edge:"lotomation:cobblestone", fill:"lotomation:dirt",
 max_grade:0.083,
 bridge:{deck:"lotomation:stone_bricks", pier:"lotomation:stone_bricks",
         railing:"lotomation:stone_brick_slab[half=bottom]", max_span:96},
 tunnel:{lining:"lotomation:stone_bricks", light:"lotomation:lantern[attach=wall,facing=north]"},
 stops:{structures:[N;{id:"lotomation:road/inn", at:"crossing"},
                      {id:"lotomation:road/toll_house", at:"bridge"},
                      {id:"lotomation:road/fort", at:"pass"},
                      {id:"lotomation:road/inn", weight:2}, {id:"lotomation:road/waystation"},
                      {id:"lotomation:road/signpost", at:"end"}],
        spacing:[I;2500,5000]},
 priority:0}

// road: lotomation:path
{sites:[T;"lotomation:hamlets"], link:"nearest", to:[T;"lotomation:villages", "lotomation:towns"],
 max_length:2500, width:2, surface:"lotomation:dirt_path", fill:"lotomation:dirt",
 max_grade:0.167, stops:{structures:[N;{id:"lotomation:road/signpost", at:"end"}]}, priority:20}
```

- **`sites`:** the structure sets whose placements it joins. A cell that holds no settlement is no site, so roads only run to settlements that fit.
- **`link`:**
  - `neighbors` (the default) joins every pair of sites no farther apart than `max_length`, with no third site closer to both than they are to each other.
  - `nearest` joins each site to the nearest site of the `to` sets within `max_length`.
- **`priority`:** kinds are joined low first, ties by ID. A pair an earlier kind joined isn't joined again, so a track between villages and towns doesn't double the road between two towns.
- **`width`:** how wide the bed is, in blocks. Roads 3 wide or narrower ford water a block deep rather than bridging it.
- **`surface`:** the bed's top block. **`edge`:** the top block of the outer column on each side; without it, the surface goes all the way across.
- **`fill`:** fills under the bed and its embankments.
- **`max_grade`:** rise over run. The bed never climbs faster over any stretch. Steeper ground is crossed by switchbacks, cuttings and embankments.
- **`bridge`:** how it crosses water and deep valleys. Without it, the road goes around water.
  - `deck`, `pier` and `railing` blocks;
  - `max_span`, the widest water it crosses.
  - A deck stands at least 3 blocks above the water, with a pier every 10 blocks down to the ground.
- **`tunnel`:** what lines and lights the road where it passes more than 24 blocks under the ground ([Tunnels](Roads.md#tunnels)). Every road tunnels there; without it, the bore is bare rock and dark.
  - `lining`: the walls and ceiling; none for bare rock.
  - `light`: hung on alternate walls, maybe with states; its `facing` is turned to face the wall it hangs on, so write it as hung on a north wall. None for no lights.
  - `light_spacing`: how far apart along the road lights are, in blocks; 16 if left out.
- **`stops`:** what stands beside the road along the way, such as inns ([Stops](Roads.md#stops)). None for nothing.
  - `structures`: what a stop can be, by `id` and `weight` as in a structure set. Each is a single structure, not a group or village; its front faces the road.
  - `at` on a structure: the kind of place it stands at: `crossing` (where another road comes close), `bridge` (off a bridge's end), `pass` (the top of a climb), `end` (beside each of the road's ends, whatever the spacing) or `anywhere`, the default. A stop near such a place is one of the structures for it; elsewhere, one of those for `anywhere`. A road with none for `anywhere` has stops only at such places.
  - `spacing`: how far apart along the road stops are, least and most, in blocks, counting the settlements at its ends as stops. A road shorter than twice the least has none. Not needed when every stop is at an `end`.
- **A world type takes every kind whose sets it places.**
- **The route** is found over the terrain functions on a grid 16 blocks apart (32 for roads longer than 3 km), inside a corridor a quarter of the road's length wide (at least 384 blocks) around the straight line. Its costs are in code for now.

# Cover Rules

The final pass, in the style of block rules but for the air cell on top of a surface: first match wins.

```
{rules:[N;
  {if:{type:"all", of:[N;{type:"sky_open", distance:256},{type:"density", id:"lotomation:temperature", max:-0.3},{type:"fluid", adjacent:false}]},
   then:{fill:"lotomation:snow", depth:8}},
  {if:{type:"all", of:[N;{type:"sky_open", distance:256},{type:"density", id:"lotomation:temperature", max:-0.5}]},
   on_fluid:{block:"lotomation:ice"}}]}
```

# Loot Tables

```
{pools:[N;
  {rolls:[I;2,5], entries:[N;
    {item:"lotomation:copper_ingot", count:[I;1,4], weight:10},
    {item:"lotomation:gear", weight:2}]}]}
```

A container gets loot in two ways, and may use both.

## Per-container tables

The container's per-block KVT names a table: `{loot:"lotomation:village/house"}`. This works the same for containers placed by structures, by `template` features, or anywhere else.

- **Seed:** `hash(worldSeed, tableId, x, y, z)`, using the container's world position. A multi-block container (a double chest, a large crate) uses its origin block, so it rolls once. Including `tableId` keeps several tables on one container independent (a furnace with a fuel table and an output table).
- **Why position, not an index:** an index into the template or jigsaw depends on the order blocks are listed in. Editing a template by hand, or a mod patching a jigsaw pool, would renumber the containers and reshuffle every chest.
- **Store the seed when the container is placed,** with the table ID, in the block's data. The roll happens lazily, when the container is first opened. Storing the seed means a container moved before it is opened (by a piston, a frame mover, or a player picking it up) still rolls the same loot.

## Loot groups (shared rolls)

For loot that a structure deliberately spreads over several containers: "exactly one map somewhere in the village", or "this much iron, split between the smithy's chests and furnaces".

```
// in the structure file
loot_groups:[N;
  {id:"map", table:"lotomation:village/map"},
  {id:"smithy_iron", table:"lotomation:village/smithy_iron"}]

// in a template's per-block KVT: join a group, optionally with a table of its own as well
{loot_group:"smithy_iron", loot:"lotomation:village/furnace_fuel"}
```

- **Seed:** `hash(worldSeed, structureInstance, groupId)`. `structureInstance` is the structure cell hash, so it is stable.
- **One roll, then distribute.** The group's table is rolled once, and each resulting stack goes to a member container picked with the group's RNG. A stack that doesn't fit goes to the next member with room, and is dropped if every member is full.
- **Members are ordered by position relative to the structure origin** (by y, then z, then x), never by template order, so editing a template doesn't reshuffle the loot.
- **Resolved at stamp time.** Every chunk the structure touches regenerates the same layout from the cache, computes the whole distribution, and writes only its own containers' shares into them as fixed contents. No chunk depends on another having generated first.

# World Type

```
{border:{min:[I;-30000000,-30000000,-30000000], max:[I;30000000,30000000,30000000], kill_distance:1024},
 density:"lotomation:overworld/terrain",
 interpolation:[I;4,8,4],
 default_block:"lotomation:stone",
 parameters:[T;"lotomation:temperature","lotomation:precipitation","lotomation:continentalness","lotomation:erosion","lotomation:weirdness","lotomation:enclosure"],
 biomes:"#lotomation:overworld_biomes",
 fallback_biome:"lotomation:plains",
 styles:[T;"lotomation:plains","lotomation:mountains","lotomation:chasms","lotomation:floating_islands"],
 fallback_style:"lotomation:plains",
 style_fade:64.0,
 fluids:"lotomation:overworld/fluids",
 spawn:{anchor:{type:"floor", min_air:3}, origin:[I;0,0,0], radius:4096, y_range:[I;-64,320]}}
```

With [terrain styles](#terrain-styles), `styles` lists them by ID (by tag once tags are supported), `fallback_style` fills in where the shape weights add up to less than 1, and `style_fade` (default 64) sets how far out of range a faded-out overlay sits. `density` is the whole terrain for world types that list no styles, and is ignored, with a warning, when they do.

Debug tooling, including a viewer that renders any density, noise or parameter as a slice, is planned in [Generation Debug Tooling](Generation%20Debug%20Tooling.md): the Worldgen Lab is a plugin loaded into the asset editor, plus in-game commands and overlays.

# Open Questions

- Should `subdivision` support non-box room shapes later (L-shaped rooms), or stairs between storeys?
- Should mods be able to register new condition and placement types from data, or only from code?
- Terrain styles: should `style_fade` be per overlay instead of per world type?
