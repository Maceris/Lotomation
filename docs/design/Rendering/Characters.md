---
status: draft
---

# Characters

How players and creatures are drawn. Characters are built by Ikala-Characters from a design and what is equipped, the same way its editor builds them, so a character looks in the game as it does in the editor.

# Appearance

An entity drawn as a character has an `Appearance` (Factory-Core): its design's id, each equipment slot's item id, and the player's own design from the character creator, if they saved one, as its text. Only names and text are kept, never meshes, so the server can own, save and send appearances without loading Ikala-Graphics or Ikala-Characters; it never reads the player's design, only refuses one over 16 KiB. Clients wear the player's design in place of the design id, and the design id when the player's design can't be worn with what they have loaded. It is simulated state, changed by commands like any other, so equipping something happens on a frame and rolls back with it. The equipment is kept sorted by slot, since the simulation may not depend on hash order.

Items keep only their id for now: no states (like a sheathed sword), no dyes and no "look as" another item.

# Drawing

`CharacterLooks` (Factory-Client) draws every entity that has an appearance and a movement. Each frame it:

- Swaps in looks whose builds finished, if the appearance they were built for is still the one wanted.
- Starts a build for each appearance that differs from the one shown, a few each frame so a crowd arriving at once doesn't stall.
- Places each shown look at its entity: feet at the movement's position, facing its yaw, and moving or idling by its speed along the ground.
- Closes the looks of entities that are gone or lost their appearance.

Builds read files and build meshes off the render thread. The game, like the character editor, reads only baked character files: the `.ika` beside each glTF file a definition names, already on its rig, written by the Ikala-Characters bake (`bin/bakeCharacters` in the asset editor, or Bake Characters in its menu). Bake the `characters` folder after changing its glTF files. `-Dikala.characters.raw=true` has the game read the glTF files instead, to try parts before they are baked. A build hands back what creates the shown character, which runs on the render thread only if its look is still wanted: a build overtaken by another change is dropped before it takes anything on the GPU. The old look stays until the new one is ready, so equipping a helmet never makes a character blink out.

The looks are kept by the system, not as local components on the entities. The ECS drops local components of entities that a rollback removes without telling anyone, which would leave their characters on the GPU.

A look that fails to build, like one naming a design the client doesn't have, is logged once and not tried again until the appearance changes.

# Facing

Forward at yaw 0 is -Z, as for the player's walking, and characters face +Z at rest, so a character turns half a turn less its yaw.

# Who Is Drawn

The player and other players come first. NPCs wait for more of their design, and creatures for their body plans.

Each player's appearance is kept in their player file. A player wears the design they saved in the character creator, and the default design, `lotomation:design/default`, until they save one. Its body is made of bare parts, the `average` ones, tinted with a skin color. Bare parts (`lotomation:part/bare/<variant>/<slot>`, in `part/bare.json` and `bare/male.glb`, `bare/female.glb`) are human body parts with normal skin, a style like any other: MakeHuman variants of the reference body made by Ikala-Characters' `tools/blender/bare_variety.py` from `bare_variants.json` (builds `average`, `slim`, `muscular`, `heavy` and `older` for every slot, and heads `face_a` to `face_f`). They are textured with MakeHuman's skins made neutral, so the design's skin color sets the tone and the eye color the irises. Every piece meets its neighbors at the reference body's seam rings, so any mix of variants welds, and carries the reference weights, so the sliders work on all of them. Their files also hold the reference body's idle and walk clips, which the biped animation set uses. Other players reach the client as described in [Other Players](../Simulation/Command%20Frames.md#other-players); fake players ("bots") are drawn the same way, which is how one game tests drawing many characters.

# Character Creator

The main menu's Character button opens the character creator: Ikala-Characters' editor without its authoring tools (no Content, Equipment or Align tab, no bone view), on the game's character folders. It starts from the player's saved design, or the default design. Save keeps the design as text in the Home, `character/look.json`, so it goes with the player to every game, local or on a server. After joining, the client sends it in `SetLook`; the server puts it in the player's appearance, which the player file keeps and every client near them is sent. Changing costume inside a game may come later.

# First Person

The player's own head, and what is attached to it like hats, helmets and hair, are hidden from the camera's view but still cast shadows (and would show in reflections, once there are any). The rest of the body is drawn.

- **The player is drawn with the others,** from a local entity placed each frame where the camera is (the predicted movement, between the last two frames), not two frames in the past like other players. Its look is the one the server sends for the player.
- **Which parts are the head's** is worked out from the build: every part with more than half its skin weight on the head slot's bones or the bones below them (`CharacterBuilds.partsOnSlot`). That takes in hair, hats and helmets, skinned or on a head socket, with no list of them to keep.
- **Shadow-only parts** are an Ikala-Graphics feature of skinned parts (`SkinnedPart.shadowOnly`): they get shadow draws and no camera draws, so the head is whole in the sun's and lamps' shadow maps.
- **Characters are scaled to the player's size:** each is scaled about its feet so its eyes (the `eye.L` and `eye.R` bones at rest, or the head bone without them) are at the player's eye height, 1.62 m, which the camera and collisions use. Otherwise a tall design would see from inside its own neck.

# Matching the Editor

A character in the game draws what the character editor shows for the same design, though the editor builds every part it offers and the game only the worn ones. A shown character's fingerprint (`ShownCharacter.fingerprint`) describes what it draws at rest in its own space, so neither the order of parts, how they were split nor where it stands counts:

- each visible triangle: where it is, to a tenth of a millimeter, its material, tint slots and fallback colors, and whether it takes the decal; hidden regions only take triangles out;
- the tint colors, the decal, the proportions, the held items, and the effects with their bones, offsets and tints.

The check has two halves. The asset editor's `plugins/Asset-Converter/scripts/checks/editor_match.iks` shows each test design and writes its fingerprint and a frame into a folder; then `plugins/Factory-Client/scripts/checks/editor_match.iks` here adds each design as a bot and checks its fingerprint against the file, logging the sections that differ, and saves a frame beside the editor's to look at. Both runs need the test and gen content folders in their Ikala-Characters config, and each takes the folder as `-Dikala.test.scriptArgs`. Poses aren't compared: the editor holds characters still, and the game idles them.

`plugins/Factory-Client/scripts/checks/creator.iks` checks the creator the same way in one run: it opens the creator from the main menu, saves a test design as the player's, joins a new world, adds a bot with `/bot add Twin me`, which copies the player's look, and checks the bot draws what the creator drew. It needs the same content folders, and takes a folder for the fingerprint and frames.

Seam caps follow the worn parts on both sides: a cap shows where the worn part across its seam is open.

Effects scale with the character, as its meshes do.
