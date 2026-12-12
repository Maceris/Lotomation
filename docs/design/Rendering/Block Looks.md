---
status: draft
---

# Block Looks

How blocks look: art direction, the files a block's look is made of, and how those files get made. Looks are client owned ([Mods: Rules and Looks](../User%20Data/Mods.md#rules-and-looks)) and can be replaced by [resource packs](../User%20Data/Resource%20Packs.md). Companion to [Starting a Game](../Simulation/Starting%20a%20Game.md).

**Core rule: everything sits on a 1/16 m grid.** A block face is 16x16 pixels of pixel art, and anything that isn't a plain cube is a mesh whose vertices sit on 1/16 m steps and whose textures keep the same 16 pixels per meter. Rare, deliberate exceptions are allowed, such as a tasteful lamp.

# Art Direction

- Pixel art in the spirit of Minecraft (with something like the Decocraft mod for decoration), lit physically: closer in feel to Teardown or Shadows of Doubt than to Minecraft's flat light. The lighting stays physically based; see the renderer's sun, sky, shadows and fog.
- Standard block textures are 16x16 pixels per face; a block whose faces differ has its tiles side by side in one texture.
- Pixels stay sharp up close: block textures load with Graphics' `TextureFilter.PIXELS`, nearest when magnified, with mipmaps for distance. Far LOD draws each block as flat colors by direction (see Far Away).

# Files

Looks live in a plugin's content folder ([Mods: Content Folders](../User%20Data/Mods.md#content-folders)) beside the block they belong to. The base game's are in the Lotomation plugin's, and only the client reads them:

```
plugins/Lotomation/data/
  looks/block/<id>.kvt          what a block looks like: its model, texture and material
  render_materials/block/<name>.ika    how a surface reflects light (see Materials), shared by any blocks
  textures/block/<name>.ika     every map of a texture, with its mip levels (see Texture Sources)
  models/block/<name>.ika       a block's mesh, exported from the asset editor (see Models)
```

A texture file holds the base color (sRGB, in 16x16 tiles, alpha for cut-out or see-through pixels), the tangent-space normals (green up, laid out like the color), and optionally occlusion-roughness-metallic, emissive and mask maps, uncompressed. Where a pack or override has `textures/block/<name>.png` and `<name>.normal.png` but no `.ika`, the game reads those.

## Texture Sources

Texture sources live in `art/textures/`, which doesn't ship: texture graphs (`<name>.texgraph.yml`), instances that change a graph's values (`<name>.texinst.yml`), the PNG maps they bake beside themselves (their `maps` setting), and hand-painted PNG maps for textures no graph makes, like machine faces. Every current block texture is made by a graph from nodes alone. `bin/buildTextures` in the editor repo builds them all: each graph bakes its PNGs, then every texture's PNG maps become one `.ika` in the data folder, leaving files whose pixels wouldn't change alone:

```
bin/buildTextures ../Lotomation/art/textures ../Lotomation/plugins/Lotomation/data/textures
bin/buildTextures ../Lotomation/art/textures ../Lotomation/plugins/Lotomation/data/textures --uses ../Lotomation/art/textures/block/wear.texparams.yml
```

The second form bakes only the graphs that read a shared parameter file, after changing it. A test fails if a graph and the `.ika` that ships from it disagree.

## Look Files

Text KVT, like the worldgen data. A look names three pieces and holds no values of its own: a model, one texture and one material. Which part of the texture each face shows is the model's business, through its UVs, so stairs, lecterns and fences need nothing a cube doesn't. For example:

```
/* stone.kvt */  {model:"lotomation:block/cube_all", texture:"lotomation:block/stone", material:"lotomation:block/stone"}
/* grass.kvt */  {model:"lotomation:block/cube_bottom_top", texture:"lotomation:block/grass", material:"lotomation:block/grass"}
/* water.kvt */  {model:"fluid", texture:"lotomation:block/water", material:"lotomation:block/water"}
```

- **Models:** a namespaced model name, a path under the namespace's `models` folder such as `lotomation:block/cube_all` (the default), or `fluid`, which the renderer's water system draws instead of a block mesh (see [Water](Water.md)). A model file that is missing or broken is logged and drawn as a cube.
- **Names** are namespaced paths under the `models`, `textures` or `render_materials` folder of the plugin the namespace names, without the extension; with no namespace, `lotomation`. Another plugin's `overrides/<namespace>/` wins over the plugin's own file.
- **The texture is the base color**, under the material's values. A block with no material is a matte non-metal (roughness 0.85, specular 0.5), see-through if it is a fluid; a material that is missing or broken is logged and drawn the same way.
- A block with no look file is drawn as a cube in a color picked from its name, so new blocks are never invisible.
- **Forms and slots:** a block whose states take different shapes names a model per form (`forms`), and a generated model's named material slots each take a texture and material (`slots`), slots left out taking the look's own; see [Block States: Looks by State](../Simulation/Block%20States.md#looks-by-state). Slotted models come from model graphs, whose texture coordinates are positions in meters, so their textures repeat; hand-made models pick parts of their texture, so theirs clamp.
- **Light and effects:** a look may give off a point light (`light`) and show particle effects (`effects`), as fire does. Places in the cell are in sixteenths as the block faces north, and turn with the block.

## Light and Effects

Emissive pixels only light themselves: nothing gathers their glow onto other surfaces. A block that lights its surroundings, like fire or a torch, does it with a point light from its look, and its emissive material and particles are only what it looks like.

```
/* fire.kvt */
{model:"lotomation:block/fire", texture:"lotomation:block/fire", material:"lotomation:block/fire",
 light:{color:[D;1.0, 0.55, 0.22], intensity:100.0F, range:12.0F, flicker:0.3F, at:[I;8, 6, 8]},
 effects:[N;{effect:"lotomation:fire_flames", at:[I;8, 2, 8]},
            {effect:"lotomation:fire_smoke", at:[I;8, 15, 8]}]}
```

| Key | Meaning | Default |
| --- | --- | --- |
| `light.color` | Linear RGB, brightest channel 1 | `[1, 1, 1]` |
| `light.intensity` | Candela; a block fire about 100, a torch a few tens. 0 gives no light | 0 |
| `light.range` | How far it reaches in meters, so a flicker doesn't change its reach; 0 follows the intensity | 0 |
| `light.flicker` | The most of its intensity a flicker takes away, 0 to 1; each block flickers out of step with the others | 0 |
| `light.at`, `effects[].at` | Where in the cell, in sixteenths. Values past 0 to 16 are allowed: a full block that lights a room, like a fluorescent ceiling panel, puts its light just outside its face (`[8, -2, 8]`) so its own faces don't shadow it | `[8, 8, 8]` |
| `effects[].effect` | A particle effect, `effects/<name>.effect.yml` under the namespace's folder, in Graphics' effect format | required |

- **Forms may have their own,** `forms:{wall:{model:..., light:{...}, effects:[N;...]}}`, where the flame sits elsewhere, as on a torch's wall sconce; forms that leave them out take the look's.
- **Only the nearest show.** The client lights the nearest 256 lit blocks within 48 m of the camera, and shows the effects of the nearest 32 within 24 m, choosing again a few times a second, so a village of torches doesn't fill the scene with particles. Light past 48 m is left out; fire at that distance is its glowing texture alone.
- **Keep effects sparse:** a few particles a second each, or a dozen or two for a small flame that lives a fraction of a second. Particles are discs; smoke that is lit by its own fire reads as warm puffs at night.
- **Particle glow is `emissive`,** in cd/m^2 like a material's, with the color as its tint. Flames and sparks are `lit: true`, so they also pick up the sun, sky and lamps around them; an unlit particle shows only its emission (none at `emissive: 0`) and skips the scene's lighting, which is cheaper.
- **Emission is set for night.** A real flame is about 10,000 cd/m^2, but with one exposure for the whole view that clips to flat white at night. Fire's material glows at 20 cd/m^2 and a torch's head at 5, bright and still colored at night; the torch lights less around it, so the view is exposed brighter. By day the sunlit texture carries them.

## Materials

A material is how a surface reflects light, on its own so many blocks can share one. The game loads it as an `.ika` file holding one `MATL` section, a fixed record it copies straight into the GPU's material table; people edit it as text, or in the asset editor.

- **Sources** live in the repo under `art/render_materials/block/<name>.material.yml`, and the game's files are made from them with the asset editor's converter, which turns each file into its other form beside it, or to a named file:

```
../Ikala-Asset-Editor/bin/convertAsset art/render_materials/block/grass.material.yml -o plugins/Lotomation/data/render_materials/block/grass.ika
../Ikala-Asset-Editor/bin/convertAsset plugins/Lotomation/data/render_materials/block/grass.ika    (writes grass.material.yml beside it)
```

- **In the asset editor,** the workbench's material panel opens and saves material files in either form (Open file, Save file), so a material can be tuned on any model and saved back.
- **The text form** is YAML. Every key is optional, and a source lists only what differs from the default; converting a binary file back writes every key.

| Key | Meaning | Default |
| --- | --- | --- |
| `transparency` | `opaque`; `cutout` for holes where alpha is low, like leaves; `translucent` for see-through by alpha, like glass | `opaque` |
| `roughness` | 0 polished to 1 matte | 0.85 |
| `metallic` | 0 for a non-metal, 1 for a metal, which reflects its base color and has no diffuse light | 0 |
| `specular` | How strongly a non-metal reflects head on: 0.5 is 4% (index of refraction 1.5, most solids), 0.25 is 2% (water), 1 is 8% | 0.5 |
| `specularTint` | How much a non-metal's reflection takes on its base color | 0 |
| `subsurface` | Flattens the diffuse light as light scattered under the surface does: leaves, grass, wax, skin | 0 |
| `sheen`, `sheenTint` | A soft grazing glow for cloth and fuzz, and how much it takes on the base color | 0, 0 |
| `clearcoat`, `clearcoatGloss` | A clear varnish layer on top, and how glossy it is | 0, 1 |
| `anisotropic` | How much the highlight stretches, as on brushed metal | 0 |
| `emissive` | Light given off, in cd/m^2 per channel, linear; a block glows in its texture's own color times this. A screen or lit sign is a few hundred to 1,000, a frosted bulb tens of thousands. In full sun a white wall is about 32,000, so a sign looks dim by day as real ones do | `[0, 0, 0]` |
| `baseColor` | sRGB red, green, blue and alpha, for a face with no texture | `[1, 1, 1, 1]` |
| `normalGreenDown`, `packedOcclusion`, `triplanar` | Flags for maps made the DirectX way, packed maps whose red is occlusion, and level of detail projecting the texture along each axis | `false` |
| `textures` | `baseColor`, `normal`, `packed` and `emissive` image paths relative to the material file, as the asset editor saves them; blocks take their textures from the look instead | none |

## Matching Real Materials

The lighting is physical, so a block looks right when its base color's average, in linear light, is the real material's albedo; roughness can't make up for a texture that is too bright or too dark. Paint the pattern freely, then scale the texture so its average lands on the measured value. Metals' base color is their reflectance, which is bright.

| Block | Linear albedo (R, G, B) | Material |
| --- | --- | --- |
| Stone | 0.20, 0.20, 0.19 | roughness 0.85 |
| Dirt | 0.16, 0.115, 0.075 | roughness 0.95 |
| Sand (dry) | 0.50, 0.40, 0.22 | roughness 0.9 |
| Concrete | 0.32, 0.32, 0.30 | roughness 0.85 |
| Grass block top | 0.06, 0.12, 0.03 | roughness 1, specular 0.35, subsurface 0.3 |
| Grass tufts | 0.06, 0.12, 0.03 | roughness 0.8, subsurface 0.5, cutout |
| Oak leaves | 0.045, 0.10, 0.025 | roughness 0.55, subsurface 0.5, cutout |
| Oak bark | 0.10, 0.078, 0.055 | roughness 1, specular 0.35 (0.85 read as plastic on dark bark) |
| Oak end grain | 0.45, 0.28, 0.12 | roughness 1, specular 0.35 (one material with the bark) |
| Bronze | 0.80, 0.58, 0.36 | roughness 0.4, metallic 1 |
| Steel | 0.56, 0.57, 0.58 | roughness 0.3, metallic 1 |
| Glass | tint in the texture, see-through by alpha | roughness 0.02, translucent |
| Cobblestone | 0.17, 0.16, 0.14 | roughness 0.9 |
| Stone bricks | 0.21, 0.20, 0.18 | roughness 0.85 |
| Bricks | 0.26, 0.14, 0.10 | roughness 0.9 |
| Lime plaster, whitewashed | 0.63, 0.59, 0.50 | roughness 0.95 |
| Thatch | 0.23, 0.16, 0.05 | roughness 1, specular 0.35, subsurface 0.2 |
| Terracotta roof tiles | 0.20, 0.05, 0.02 | roughness 0.7 |
| Gravel | 0.16, 0.15, 0.12 | roughness 0.95 |
| Hay | 0.32, 0.24, 0.06 | roughness 1, specular 0.35, subsurface 0.2 |
| Tilled soil | 0.07, 0.04, 0.02 | roughness 1, specular 0.35 |
| Wool and linen | dyed in the texture | roughness 1, specular 0.35, sheen 0.3 to 0.5 |
| Water | drawn by the water system | roughness 0.05, specular 0.25, translucent |

- **Foliage is darker than it seems:** grass and leaves reflect most of their light in the infrared, and only about 10% of visible light.
- **A face that stands in for many small parts is rougher than the parts.** A grass block's top is a mat of blades that shade most of its reflection, so it is fully rough with a weaker specular; at roughness 0.8 its sky reflection at grazing angles reads as plastic.

## Maps That Are Hard to Paint

Base color comes from a graph, or for a texture no graph makes, is painted by hand. The other maps are hard to paint directly, so tools make them from things that are easy to paint:

- **Texture graphs make the maps.** Each block texture has a texture graph, `art/textures/block/<name>.texgraph.yml`, edited in the asset editor's Graph panel and baked with its Bake button or with `bin/buildTextures` (see Texture Sources). A graph's Output node takes base color, height, occlusion, roughness, metallic, emissive and mask for each face, and the bake writes `<name>.png`, `.normal.png`, `.height.png` (16-bit), `.orm.png`, `.emissive.png` and `.mask.png` for whichever are linked, laid out the way the look's model expects; the layout is read from the model's UVs. Maps whose pixels wouldn't change are left alone.
- **Normals from height:** the bake makes the normal map from the height with a Sobel filter that wraps within each face's 16x16 tile, green up, after spreading the tile's heights to 0..1; see-through pixels don't count toward the height. How deep the bumps go is the Output's strength: stone 2.5, bark 1.5, dirt 1.6, grass 1.2, sand 1.2, concrete 0.8, metals 0.4, and glass and water none. The game reads the map from the texture's `.ika` and samples it pixel-sharp like the color, so each texel is its own small facet.
- **Painted base color:** for a hand-painted texture, an Image node reads the painted PNG, and the graph makes the other maps around it. Where nothing better is painted, the height is the base color's brightness (the Image node's brightness output); a grayscale height painted by hand goes into an Image node of its own. Touch up the height, not the normal, and bake again.
- **Roughness and metallic from a mask:** paint a mask where each color stands for a material (for example rough stone, polished metal, glass), read it into the graph with an Image node, and turn it into roughness and metallic with a Mask to ORM node, whose setting lists each color with its roughness and metallic (`#808080:0.9:0 #c0c0c0:0.3:1`); a pixel takes the nearest listed color's. This may become choosing a whole material per pixel instead of writing an ORM map, since the G-buffer already holds a material index per pixel; it would also give a grass block's dirt sides dirt's material.

## Far Away

Far sections are drawn as flat colors, each triangle its material's average, with separate materials for faces pointing up and down. `BlockMeshes` works out from each material's triangles and UVs what its up, down and side faces show once the block is turned (`FaceAverages`, holes left out), so a log on its side shows bark on top. Where they differ, as grass's green top and dirt sides do, it gives the material top and bottom variants that draw the same up close and state their own far color (Graphics' `Material.averageColor`).

## Item Looks

An item that isn't a block has an item look, `looks/item/<id>.kvt`, and so may a block's item that would be too small drawn as its block, like the torch's. It names a `texture` and optionally a `material` (`ContentSchemas.ITEM_LOOK`). The texture is a 16 by 16 picture, hand painted as a PNG under `art/textures/item` and built like block textures. Its icon is the picture scaled up with its pixels kept sharp (`IconRaster.picture`); lying in the world it is the picture a pixel thick (`SpriteMesh`): a cube per pixel that isn't clear, with only the faces that show, each face colored from the middle of its pixel so nothing bleeds in from its neighbors. It is drawn at a quarter size like a block item, so it comes to half a meter across with pixels 1/32 m on a side. An item look wins over a block's look; a block's item without one looks like its block. The `item_looks.iks` check takes pictures of the hotbar and of a thrown flint and steel beside a thrown torch.

## Item Icons

A block item's icon is its look drawn on the CPU (`IconRaster`), not by the renderer: the look's own model and the CPU copies of its textures that `BlockLooks` already keeps for far colors, seen from above with the top, south and east sides showing. `ItemIcons` makes each icon the first time a slot shows it and uploads it as a small texture for the interface. Drawing them on the CPU keeps them out of the frame: no render target, no scene and no lights, and an icon looks the same by day and night ([Inventories](../Types%20of%20Things/Inventories.md)).

# Models

Many blocks aren't cubes and aren't very voxel-like either: chests, lecterns, torches, desk lamps, tall grass, flowers, fence posts, ladders. They are ordinary meshes of vertices and indices with UVs into 16x16-pixel textures, so a model is free in shape but keeps the pixel grid:

- **Meshes are data, never code.** Every fixed shape, the plain cube included, is a model file, so adding a block shape never needs a code change. The one exception is a fluid's surface, whose shape follows its level.
- **Cubes come in three, by how the texture is laid out,** each face 16x16 pixels of it:

| Model | Texture | For |
| --- | --- | --- |
| `cube_all` | 16x16, on every face | stone, sand, leaves |
| `cube_column` | 32x16: the sides, then both ends | logs |
| `cube_bottom_top` | 48x16: the sides, the top, then the bottom | grass |

- **Made in the asset editor.** Models are authored or imported in the asset editor and exported in the engine's own `.ika` format to `models/block/<name>.ika`; the game doesn't read source formats like OBJ or glTF. The file holds one mesh (a `MESH` section: vertices, triangles, bounds) and no materials, since the look file chooses those.
- **Sources** live in the repo under `art/models/block/`: model graphs (`<name>.modelgraph.yml`), which `bin/buildModels` in the editor repo builds into meshes with named material slots (Asset-Converter's `docs/design/Model Graphs.md`), and files the asset editor imports (OBJ for now). A block model fills its cell from 0 to 1 m; sources centered on their bottom, as Blockbench and Minecraft models are, are moved to the cell's corner on export.
- **Exporting:** open the source in the asset editor's workbench, and use the Export section (whole scene or the selected node, with "The file's origin is the middle of the bottom" for Blockbench-style sources). It reports the vertex and triangle counts, the bounds and any vertices off the 1/16 m grid. Scripts can do the same without the window: `converter.exportMesh(source, target, bottomCenter)`, to re-export every model in one go.
- Vertices sit on 1/16 m steps, and UVs map one texture pixel to 1/16 m, except for the rare exceptions.
- A look file names the model, and the one texture its UVs read.
- **Hidden faces come from the shape.** Graphics works out which faces of the block's cell a mesh covers from its geometry (`BakeSource`): triangles flat on a cell face are dropped when a neighbor hides that face, and a covered face hides its neighbor's. A model doesn't list them, so a cross of grass blades hides nothing and a slab hides only below.

# Making the First Textures

- **Procedural start:** new textures start as texture graphs built from noise and pattern nodes, and are baked, then painted over or kept procedural. The asset editor's Graph panel opens one of its starter graphs (stone, dirt, grass, oak leaves, oak log, water, sand, concrete, steel, bronze, glass and a grass tuft), made from nodes alone, as a new graph to change; Graphics keeps its own `benchmark/BlockTextures` for benchmark scenes.

# Changes This Needs

- **Factory-Client:** `BlockLooks` searches a list of folders, first match wins, but only Factory-Client's data folder is in it; resource packs and mods add theirs in front once they exist.

# Open Questions

- **Model authoring:** which tools feed the asset editor (Blockbench, Blender, or both), and what the export holds besides the mesh.
- **Animated textures,** such as flowing water or lava: frames in one image, or a shader effect.
- **Connected textures,** such as glass panes that join seamlessly.
- **Bright emission:** physical flame brightness wants local exposure from Graphics (bloom alone spreads the glow but still clips the flame), so a fire glows and keeps its color at the same time.
