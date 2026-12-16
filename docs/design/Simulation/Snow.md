---
status: implemented
---

# Snow

How snow exists in the world, how it falls, and how it is drawn, with footprints that fill back in. The look is in the spirit of God of War Ragnarok: deep, soft snow that takes prints and fills over time.

# Two Kinds of Snow

- **Snow blocks:** full, solid cubes, for drifts, packed snow and anything deeper than one position. They are ordinary blocks and take no footprints.
- **Snow layers:** snow lying in a position as a **fill** (see [Save File Format: Fills](../User%20Data/Save%20File%20Format.md#fills)), with a level in 1/16 m steps. Because it is a fill, it lies around whatever block is there: a fence post, a lamp, a grass tuft. This is the snow that takes footprints.

A fill never goes past its own position. Snow deeper than one position is snow blocks with a layer on top.

# State

The level is a rule: the server owns it, saves it, syncs it, and gameplay can use it (slower walking, buried items).

- **Natural depth:** snowfall stops at half a meter (level 8).
- **Where it lies:** snow falls straight down through every position whose collision shape is empty (air, grass tufts, flowers, but not fluids) and stops at the first block with collision. It lies in the position above that block if the block's top face is solid; a slab or stair top holds none. So a roof shelters what is under it, and snow lies on the roof.
- **Open sky:** a column counts as open to the sky only if the highest loaded chunk above it is open all the way through at that column. The server can't see past its loaded chunks, so snow doesn't lie under the top of a loaded stack of chunks until the chunk above it loads.
- **Cold enough:** only in snowy biomes (see [Weather](Weather.md#where-it-rains-or-snows)), read at the snow's own position.
- **Settling:** the first time the server works out a chunk's snow, every place it can lie is set to the natural depth at once, as if the snow had always been there. A chunk at the top of a loaded stack settles only if it is open all the way through, so its sky is known. Settling alone doesn't mark a chunk to save, because loading it again settles it the same way; snow that rose or was cleared is saved.
- **Edits:** setting a block clears the snow in its position, and snow left where it can no longer lie (under a new roof, on a block that was mined away) is cleared on the server's next sweep. The client draws only snow whose supporting block still holds it, so a mined block's snow vanishes at once.

## Snowfall

- Snowfall builds up as a store on the server: each world tick adds the precipitation (0 to 1). Every 900 ticks of full snowfall (45 seconds) owes one step.
- The server sweeps its loaded chunks column by column, eight columns of chunks each upkeep. A sweep that starts while a step is owed raises every snowy place that is below the natural depth by one level. Snow trodden lower by footprints isn't touched, since footprints are only drawn; dug or built-over snow comes back a step at a time.
- At full snowfall a cleared place is back at its natural depth in six minutes. There is no offline progress and no melting.
- Each changed chunk goes to the players who have it as one `SnowLevels` request: the chunk's packed levels, not one change per position, because each change makes the renderer rebuild that section.

# Drawing

The renderer's deformable surfaces draw snow layers; the Graphics side is in the Ikala-Graphics design doc, "Deformable surfaces". Lotomation's part:

- **Surfaces:** each section's mesh build adds a surface layer: for each column of positions, the highest block in the section with snow lying on it gives the column's top (the block's top plus the level, in 1/16 m steps) and depth (the level). A block at the section's top uses the snow in the chunk above. The ring of columns around the section comes from the neighbors, so side faces meet. The renderer eases the drawn top toward a new level over the material's blend time (30 seconds), so snow rises smoothly as it falls.
- **Material:** the `lotomation:snow` block look's material, repeated across the surface. Its texture is close to flat white (average linear albedo about 0.86, a little blue), and its material gives pressed snow a darker, bluer, smoother look and breaks the sun's highlight into glints off the grains. Its scatter distance (0.5, 1 and 2 cm for red, green and blue) spreads sunlight under the surface, so at Ultra quality light glows blue into the shadow side of edges and into prints.
- **Refill rate:** set on the snow material by the weather where the player is: slow when calm, fast while snow falls, so tracks fill in during a storm and stay sharp when it is calm.
- **Footprints are client-only.** Each client presses a foot into the snow every 0.75 m that a walking player goes, alternating sides of the way they walk, for the player and every other player drawn. A foot is a 0.28 by 0.12 m ellipse, pressing 0.12 m deep with a low rim of snow pushed up around it. They aren't game state, aren't sent and aren't saved. Only stamps near the camera count, and far surfaces, level of detail and lighting always treat snow as undisturbed.
- **Stacked snow:** a roof and the ground under it are separate surfaces; a print counts for a surface only within about 0.25 m of it. A layer pressed all the way down shows the block under it.

# Not Built Yet

- **World generation's final pass** (see [Features and Structures: Final Pass](../World%20Generation/Features%20and%20Structures.md#final-pass-snow-and-ice)): snow from generation, with a sky check that sees past loaded chunks. Today the server settles snow when it first sweeps a chunk, so the top of a loaded stack has none until the chunk above loads.
- **More prints:** creatures, dropped items, and swept shapes for bodies, sleds and carts.
- **Gameplay:** slower walking in deep snow, items buried in it.
- **Melting**, and snow that drifts with the wind.

# Open Questions

- Whether some blocks without collision should hold snow (leaves have collision, so snow lies on them), or some with it should let it through.
- Whether snow on a full position (level 16) should become a snow block, so drifts can grow past half a meter.
