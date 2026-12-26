---
status: draft
---

# Block States

How a block's state (its facing, half, corner shape, growth stage, whether a machine is running) changes how it is turned, what it collides with, how it looks, where it can be placed, and what happens when its neighbors change. The first block that needs all of it is the ladder, which navigation needs for climbing ([Navigation](Navigation.md#blocks-for-navigation)). Companion to [Item Entities](Item%20Entities.md), which catches what a block drops, and [Block Looks](../Rendering/Block%20Looks.md), which draws it.

**Core rule: a state is a form and an orientation.** Every state of a block resolves, once, when the registry loads, to:

- a **form**: which shape it is, such as a straight, inner or outer stair, or a plant's growth stage. A form has its own collision boxes and its own model, both written as the block faces north, right way up;
- an **orientation**: one of the 24 ways a cube can be turned (no mirror images), applied to the form's boxes and model alike;
- what else the state changes: which texture or material slots it swaps (a lit furnace), which faces are climbable, which face needs support.

**Why:** collision, navigation, drawing and placement all ask the same question of a state. Answering it once, in one place, keeps the server's boxes and the client's mesh turned the same way, and keeps every per-block lookup an array read.

# States

A block file lists its state keys and their values, the first value being the default:

```
/* oak_stairs.kvt */
{
  tags:[T;"wooden"],
  states:{facing:[T;"north","east","south","west"], half:[T;"bottom","top"],
          shape:[T;"straight","inner_left","inner_right","outer_left","outer_right"]},
  orient:"stairs",
  forms:{straight:{collision:[N;{from:[I;0,0,0], to:[I;16,8,16]}, {from:[I;0,8,0], to:[I;16,16,8]}]},
         inner:{collision:[N;...]}, outer:{collision:[N;...]}},
  place:"stairs"
}
```

- **States are small and fixed,** as the [Save File Format](../User%20Data/Save%20File%20Format.md#state-and-block-entities) says: they live in the chunk palette, so a block with 40 states costs nothing until those states appear. Anything that changes freely (a chest's contents) is block entity data, never state.
- **State ids:** the registry numbers every state of every block, densely, at load. A chunk's palette entry resolves to a state id once; collision, nav shapes, looks, tags, solid faces and climbable faces are arrays by state id. State ids are only for the running game: disk and the network carry names and state values, so mods loading in another order change nothing saved.
- **Unknown values:** a state value the definition doesn't list (an old save, a removed mod) falls back to that key's default, and is logged once per value.
- **Blocks keep every value:** the server writes each block's state out in full before it goes in a chunk, so two ways of naming the same state make the same palette entry, and the client compares blocks by value.
- **In code:** `StateList` (keys, values, state numbers, `k=v,k=v` text), `OrientKind`, `PlaceKind` and `Orientation` (the 24 turns) in Factory-Core; `BlockDefinition.States` holds a block's list, kind, forms and placement; `StateTable` numbers every state at load and keeps the per-state arrays (form, orientation, turned shape, turned outline, nav shape, solid faces); `BlockShapes` answers by state through it.

## Orientation

`orient` names how a block's state turns it. Each kind is a short rule in Factory-Core, so content doesn't spell out 24 rotations:

| Kind | State | Turns | For |
| --- | --- | --- | --- |
| `none` | | never | dirt, stone, planks |
| `facing` | `facing`: 4 sides | quarter turns about up, clockwise from north | ladders, chests, furnaces, machines |
| `facing6` | `facing`: 4 sides, `up`, `down` | north turned to any of the 6 | pistons, observers, anything that points |
| `axis` | `axis`: `x`, `y`, `z` | the y-axis form laid along x or z | logs, pillars |
| `stairs` | `facing`, `half`, `shape` | `facing` as above; `half:"top"` is the bottom form turned half a turn about its front-back line; `shape` picks the form | stairs |
| `slab` | `half`: `bottom`, `top` | `top` is the bottom form turned half a turn | slabs |
| `door` | `facing`, `half`: `lower`, `upper`, `hinge`: `left`, `right`, `open` | `facing` as above; an open door is the other hinge's form turned a quarter turn toward its hinge side | doors ([Doors](#doors)) |
| `fence` | `north`, `east`, `south`, `west`: `false`, `true` | the joined sides pick one of six forms and turn it | fences ([Fences](#fences)) |
| `gate` | `facing`, `open` | `facing` as above; `open` picks the form, `closed` or `opened` | fence gates ([Fence gates](#fences)) |
| `bed` | `facing`, `part`: `foot`, `head` | `facing` as above; `part` is the form | beds ([Beds](#beds)) |

**Facing means the way you face to use it.** You face north to walk up north-facing stairs, and to climb a north-facing ladder, which hangs on the north face of its cell. Stairs already work this way (`BlockShapes`). Minecraft's ladders face the other way (away from their wall); this keeps one rule for both.

**Stair corners need only three forms.** An `inner_left` corner is an `inner_right` corner turned a quarter turn, and turning a stair upside down about its front-back line swaps left and right. So `stairs` maps the five shapes onto three forms (`straight`, `inner`, `outer`) and an extra quarter turn. Each form is written facing north, right way up, as its left-hand corner: `straight` has its top step on the north half; `inner` (`inner_left`) has it on the north and west halves, leaving the south-east quarter open; `outer` (`outer_left`) has only the north-west quarter. A right-hand corner is the left-hand one turned a quarter turn clockwise. The state keeps Minecraft's left and right, so a corner that loses its neighbor goes back to straight facing the way it was placed.

Later, a block may give a table from state to form and turn when no kind fits.

## Forms

- **Forms are named by the block,** and a state key picks one: for stairs, `shape` through the `stairs` kind; for a plant, `age` (`forms:{age_0:{...}, age_1:{...}}`); a block without forms has one, unnamed.
- **Each form has its own collision:** `"full"`, `"none"` or boxes in 1/16 m steps, as today's `collision` ([Navigation](Navigation.md#blocks-for-navigation)), written facing north, right way up. A block with one form writes `collision` at the top level, as it does now.
- **A form may have its own outline and support,** where they differ from the block's: a torch on a floor is aimed at by its stick and stands on the block below, and one on a wall by its sconce and hangs on the wall ([Torches](#torches)). Forms that leave them out take the block's (`BlockDefinition.formOutline`, `formSupport`).
- **Turning boxes:** the orientation turns each box about the cell's middle. Every box stays on the 1/16 m grid, since a quarter turn maps the grid onto itself. `BlockShape.turned` grows from quarter turns about up to all 24.
- **Derived per state at load,** from the turned boxes: the nav shape (top, bottom, rise per side), and the **solid faces**, a 6-bit mask of the cell faces the boxes cover entirely (a full block: all six; stairs: the bottom and the back; a bottom slab: the bottom only).

# Looks by State

Looks stay client owned ([Mods: Rules and Looks](../User%20Data/Mods.md#rules-and-looks)). Rules decide the form and the orientation; a look decides only how each form is drawn.

```
/* looks/block/oak_stairs.kvt */
{forms:{straight:{model:"lotomation:block/stairs"},
        inner:{model:"lotomation:block/stairs_inner_corner"},
        outer:{model:"lotomation:block/stairs_outer_corner"}},
 slots:{body:{texture:"lotomation:block/oak_planks", material:"lotomation:block/oak_planks"}}}

/* looks/block/oak_ladder.kvt */
{model:"lotomation:block/ladder",
 slots:{rung:{texture:"lotomation:block/oak"}, rail:{texture:"lotomation:block/oak_upright"}}}

/* looks/block/furnace.kvt */
{model:"lotomation:block/cube_front",
 slots:{front:{texture:"lotomation:block/furnace_front"}},
 when:[N;{state:{lit:"true"}, slots:{front:{texture:"lotomation:block/furnace_front_lit",
                                            material:"lotomation:block/furnace_glow"}}}]}
```

- **Slots are named for the part, not the material,** since the same model is drawn in many: the stair models have one slot, `body`, which oak stairs fill with planks and cobblestone or concrete stairs with theirs. The ladder's `rung` and `rail` are parts too.
- **A model per form,** turned by the state's orientation. The model library's meshes are untextured and carry named material slots (Asset-Converter's `docs/design/Model Graphs.md`), so a look gives each slot a texture and material. A look with one texture and no `slots` (every look today) still works: it fills every slot.
- **Drawn by another cell:** a form whose model is `none` draws nothing. A door's upper half is one: the lower half's model is two cells tall and draws the whole door ([Doors](#doors)).
- **Swaps by state:** `when` lists state matches, in order, each replacing some slots' texture or material. A running machine glows by swapping in an emissive material; a plant's stages are forms, each its own model. `when` waits for the first block that needs it.
- **Turning a mesh** turns positions, normals and tangents. UVs stay as they are, so a ladder's grain turns with it.
- **Hidden faces** come from the turned mesh: the faces of the cell it covers are worked out per form, then turned, so a top stair hides its neighbor above, not below.
- **Far away,** a form's up and down colors are turned too: a log lying on its side shows bark on top.
- **Meshing** asks once per chunk palette entry how its state is drawn: the parts (a mesh and material per slot) and the turn, made the first time a form is seen turned that way, so chunk meshing never reads state values. Parts are shared by the turns that leave the same side of the model on top, since only far colors differ between them. Every part of a block is its own placement in the same cell, and which faces neighbors hide is worked out once from the whole model.
- **In code:** `BlockLook` (forms and slots) and `BlockLooks` (slot lists from the model's `SLOT` section, repeating textures) in Factory-Client's `render.looks`; `BlockMeshes` makes each state's parts and matches `Orientation` with Graphics' `CubeRotations`, which the section baker turns placements by; `ChunkSections` places them; `FaceAverages` works out far colors from the turned faces.
- **Checked in game** by `plugins/Factory-Client/scripts/checks/looks.iks`, which sets rows of stairs, planks and logs in every kind of state and saves a picture of each row to compare by eye.

# Placing and Breaking

Both are predicted, like movement ([Command Frames: Blocks in Frames](Command%20Frames.md#blocks-in-frames)): the client changes the block at once, stamped with its input's frame, and the server accepts it or sends the real block.

- **Aiming** is a ray from the eyes along the look, in fixed point, against the same collision boxes as movement, so the server finds the same block and face from the input alone. Reach is 4.5 m in survival and 5 m in creative. The ray meets each block's **outline**, which is its collision unless the block file gives `outline` boxes (1/16 m steps, written facing north, turned with the state like collision). Blocks without collision give one so they can be aimed at, outlined, broken and placed into, as Minecraft's outline boxes are: a grass tuft's is `outline:[N;{from:[I;2,0,2], to:[I;14,13,14]}]`. A block with neither, like water, is looked through.
- **Placing** is the place button (the right mouse button by default) with the selected hotbar slot pointing at a block's item ([Inventories: Hotbars](../Types%20of%20Things/Inventories.md#hotbars)); the item places the block of its own name. The new block goes in the cell next to the face aimed at, or into the aimed cell when that holds something replaceable: air, a fluid, or a block tagged `replaceable`, like a grass tuft. It is refused if its collision would overlap a player (creatures too, once they have bodies), if the cell's chunk isn't one the player has, or for spectators. In survival it takes one item from the inventory, and is refused with none; in creative it takes nothing.
- **Holding** the place button places in the frame it goes down, then every 0.2 s (12 frames) while it stays down, as in Minecraft; a quicker second click waits for the repeat. The server refuses places closer together than that. Each place is a press in that frame's input, with the selected slot, so the server places from the same movement, look and slot the client did ([Command Frames: Inputs](Command%20Frames.md#inputs)).
- **On screen:** a small cross marks the middle of the screen, and the aimed block's outline boxes are drawn.
- **In code:** `Aim` (the ray, against `BlockView.outline`; the client's `BlockHistory` keeps each change's outline beside its shape, so replayed frames aim as the server did), `Placing` (where a block goes, what it replaces, overlap with players), `Breaking` (the system that counts up breaking, and the cap), `BreakRule` and `Hardness` (times from block files) in Factory-Core, used alike by `ServerWorld` and the client's `ClientSession`; `AimOutline` and `CrackOverlay` in Factory-Client draw the outline and the cracks.
- **Checked in game** by `plugins/Factory-Client/scripts/checks/placing.iks`, run headless like the other checks: it builds a wall, then places against it with and without dirt, holding the button, toward the player, and in creative. `states.iks` places an oak log against a wall (lying along z), stairs against the wall's upper half (upside down), and stairs beside a west-facing stair (an outer corner) that turn the stair beside them, and sets stairs by `/setblock` with state, then takes one away to straighten its neighbor. `outlines.iks` aims at a grass tuft by its outline and over its top, places dirt into its cell, and breaks it. `support.iks` takes a ladder's wall away by command (the ladder drops, the one below keeps its wall), breaks a wall with a ladder on its side (predicted at once, and the server agrees), and places against a stair's stepped front (refused) and its whole back. `breaking.iks` breaks dirt by holding and letting go early, holds on steel by hand, and breaks a row in creative. Check scripts hold mouse buttons for the game's controls with `t.holdKey("mouse_right")`.
- **Breaking** is holding the use button (the left mouse button by default) on a block. It takes time:
  - a block file's `break` gives the action and tier a tool needs ([Tools: Actions](../Types%20of%20Things/Tools.md)) and `hardness`, the seconds it takes with the right tool at speed 1, such as `break:{action:"dig", hardness:0.15}` for dirt or `break:{tier:1, hardness:5}` for steel. Left out, the action is `break`, the tier 0 and the hardness 1 s. The base blocks use Minecraft's times: dirt 0.75 s by hand, stone 7.5 s, a log 3 s;
  - a tool with the right action and a high enough tier breaks it at the tool's speed; the wrong action, or bare hands, takes five times as long; with too low a tier, breaking makes no progress at all, since the tier is what decides how deep a player digs. Blocks tagged `indestructible` never break outside creative;
  - **at most 20 blocks a second,** however fast the tool: each break waits until 50 ms after the same player's previous one, kept as time owed so the average holds although frames are 16 ms. Only fast tools get near the cap;
  - progress is simulated state (the block, how long it has been held, the time owed to the cap), so it rolls back and replays like movement. Looking at another block or letting go starts over;
  - **in creative** a block breaks at once, but holding use breaks only one block every 0.3 s, as in Minecraft, and drops nothing;
  - the cracks and the aim go by the outline, so a grass tuft breaks like any block (at once, since its hardness is 0).
- **Bulk changes,** such as a tool or command that clears a large group of blocks at once, are a different operation, not fast breaking. They aren't possible yet, and need their own design: one change message for many blocks, remeshing many sections at once, permissions over everything they touch, and what they drop.
- **The breaking overlay** is ten stages of cracks over the block being broken, from the predicted progress: a 16 x 16 crack texture cut out on a box just outside each box of the block's shape, laid on each face by its place in the block, so cracks line up across faces and a slab shows its part. The cracks are generated, growing from the middle a little further each stage, and lit like any surface. Only the player's own breaking shows so far; other players' breaking is to reach clients as the stage changes, so everyone sees a block being broken.
- **Drops:** a broken block drops its item ([Items for Blocks](Item%20Entities.md#items-for-blocks)) as an item entity, in survival only.

## Placement Rules

Placing works out the state, then checks the block may stand there.

- **Placement kinds** set the state from how it was placed, the same way on the client and the server (`Placing.placed`), which reads the neighbors for stair corners. `place` in the block file names one:

| Kind | Sets | For |
| --- | --- | --- |
| `plain` | nothing | most blocks |
| `facing_player` | `facing` toward the player (they face the block's back) | furnaces, chests, machines |
| `facing_face` | `facing` into the face clicked; refuses the top and bottom of a block | ladders, wall signs |
| `axis_face` | `axis` along the clicked face's normal | logs |
| `stairs` | `facing` from the player, `half:"top"` against a ceiling or the upper half of a side, then `shape` from the neighbors | stairs |
| `slab` | `half` the same way | slabs |
| `door` | `facing` from the player, `half:"lower"`, and `hinge` from the blocks beside it; the upper half goes above | doors ([Doors](#doors)) |
| `floor_or_wall` | `attach:"wall"` and `facing` into the side clicked, or else `attach:"floor"` and `facing` from the player: on the top or bottom of a block, or where the side wouldn't hold it | torches ([Torches](#torches)), lanterns |
| `fence` | each side `true` toward a fence or a solid face, and again whenever a block beside it changes | fences ([Fences](#fences)) |
| `bed` | `facing` from the player and `part:"foot"`; the head goes in the cell ahead, which must be free | beds ([Beds](#beds)) |

- **A place kind needs its states:** a block whose kind sets a key it lacks, or a value it doesn't list, is refused at load with a warning (`PlaceKind.problem`), as an orient kind's are.

- **Support:** `support` names a face, relative to the block's orientation (`front`, `back`, `left`, `right`, `up`, `down`, as `RelativeFace`; `none` when left out), that must be against a **solid face** of the neighboring block. A ladder has `support:"front"` (the wall it hangs on). Solid faces come from collision ([Forms](#forms)): the flat back of stairs holds a ladder; air, water, a bottom slab's side, a stair's stepped front and a grass tuft don't. Each state's support faces are turned like its collision (`StateTable.supportFaces`), and `StateTable.supported` checks them. Blocks the table doesn't know count as whole, as they do for collision, and so do places whose chunk isn't known, so nothing falls at the edge of what is loaded. Placing where the block wouldn't have its support is refused (`Placing.placed`).
- **Refused placing** leaves everything as it was, and the client's predicted block is put back ([Command Frames: Blocks in Frames](Command%20Frames.md#blocks-in-frames)).
- **`/setblock` takes state,** `/setblock ~ ~ ~ oak_ladder[facing=east]`, skips placement kinds and support (an operator can put anything anywhere), and still runs neighbor updates on the blocks around it. Keys left out take their defaults; a key the block doesn't have, or a value it doesn't list, is refused with the values it does.

# Neighbor Updates

When a block changes, the server checks the six blocks around it, in the same command frame (`NeighborUpdates` in Factory-Core, which `ServerWorld.setBlock` runs after every change, whatever made it):

- **Support lost:** a block whose `support` face no longer touches a solid face breaks and drops its item, like a ladder whose wall was dug out, or whose wall turned into a bottom slab. It drops whatever game mode the player who caused it is in, since the cause may not be a player at all.
- **Half a door alone:** a door's half whose other half is gone goes too, dropping nothing, since the half that went first dropped the item if anything did (`StateTable.whole`).
- **Connected forms:** a block whose state follows its neighbors works it out again: stairs set `shape` from the facing and half of the stairs beside them, by the same rule as placing. Later, fences, panes and walls join the same way.
- **A changed block is not checked itself,** only its neighbors, so a block set by `/setblock` keeps the state given and stays without support until something beside it changes.
- **The client predicts them** for its own places and breaks, running the same updates over the blocks it has: each change is a predicted change of its own, so it goes back with its cause if the server refuses that. Broken blocks' items come from the server.
- **One batch:** every change an update causes is stamped with the same frame as its cause and goes in the same `BlockChanges` message, so navigation and clients see the wall and the ladder go together.
- **Cascades:** each change checks the blocks around it in turn, until nothing changes, in rounds, each in position order (by y, then z, then x), so they are deterministic. A frame checks at most 4096 blocks and carries the rest to the next, where they run before anything else, so a long chain of collapsing blocks can't stall a frame.
- **Drops** become [item entities](Item%20Entities.md), as when a player breaks the block.

# Ladders

A ladder is a thin board against one face of its cell. The rest of the cell is open, so a body stands in it; climbing means a body in that cell holding the board moves up and down.

```
/* oak_ladder.kvt */
{
  material:"wood",
  tags:[T;"climbable"],
  break:{action:"chop", hardness:0.4},
  states:{facing:[T;"north", "east", "south", "west"]},
  orient:"facing",
  place:"facing_face",
  collision:[N;{from:[I;0, 0, 0], to:[I;16, 16, 2]}],
  climb:"front",
  support:"front"
}
```

- **Facing** is the way the climber faces, toward the wall. A north-facing ladder hangs on the north face of its cell, which is how the ladder model graph is built.
- **Collision:** 2/16 m against the wall, as deep as the model's rails and rungs. A body 0.6 m wide fits in the rest.
- **`climb`** names the climbable face relative to the orientation (`front`, `back`, `left`, `right`, `up`, `down`, as `RelativeFace`; `none` when left out). Each state gets a climbable-face mask, turned like its collision: `StateTable.climbFaces`, read through `BlockShapes.climbFaces` and `BlockView.climbFaces`, and kept in the client's `BlockHistory` so replayed frames climb as the server did. Navigation climbs by the same faces; the `climbable` tag marks the block for content. Vines will hang on any face with support, so their mask will come from state too.
- **Support** is the same face (`support:"front"`): a ladder can't be placed without a solid face to hang on, and breaking the wall, or replacing it with something without a solid face there, drops the ladder in the same frame ([Neighbor Updates](#neighbor-updates)). Ladders don't hold each other up, so each in a column needs its own wall. A ladder can't be placed on a top or bottom face.

## Climbing Movement

Movement ([Command Frames: Movement](Command%20Frames.md#movement)) gets a climbing case, in fixed point like the rest:

- **Holding on:** a body whose feet are in a cell with a climbable face is climbing: the cell holding the middle of its feet. Horizontal speed is capped at 3 m/s (Minecraft's 0.15 blocks a tick), so stepping into and along the ladder still works.
- **Up:** moving into the climbable face (the keys point toward it, even when the board stops the body), or holding jump, climbs at 2.35 m/s.
- **Holding still:** sneaking holds the body where it is.
- **Down:** with neither, the body slides down at most 3 m/s.
- **Getting off:** at the top, climbing lifts the feet above the top rung, and stepping forward walks onto the block above the wall (a step up of at most half a block). Stepping backward or sideways out of the cell lets go.
- These numbers are Minecraft's: `PlayerSimulation.CLIMB_SPEED` and `CLIMB_SLIDE_SPEED`, in `PlayerSimulation.walk`. The player's movement profile climbs at `CLIMB_SPEED`.
- **Checked** by `TestClimbing` in Factory-Core, and in game by `plugins/Factory-Client/scripts/checks/ladders.iks`: it places a ladder against a wall (facing it), stacks it three high, climbs part way, holds on sneaking, slides down, then climbs to the top and steps onto the wall.

## Climbing in Navigation

The details are in [Navigation](Navigation.md#moves); in short:

- **The board isn't a wall:** navigation leaves a ladder's board out of its cell, so a body stands at a ladder's foot and nothing stands on its top ([Navigation: Blocks for Navigation](Navigation.md#blocks-for-navigation)).
- **Clinging places** are the ladder's cells above its foot, where only climbers are held.
- **Moves:** climbing up to the next rung or over the top onto the wall, sliding down to the next rung or off the bottom, and getting on from the top, the side or the next ladder over. From a rung a climber also walks or drops off sideways.
- **Groups:** a ladder joins the ground around it only when every profile of the size class climbs; otherwise climbs are links with a climbing requirement, and creatures that can't climb never take them.
- **The path follower** climbs the way a player does: it holds jump to climb, sneaks to hold on, and lets go to slide down. `TestClimbing` in Factory-Server replays every climb through `PlayerSimulation.step`, and `nav.iks` sends a bot up a ladder over a wall.

# Doors

A door is two cells tall, placed and broken as one block, and opens and closes without being edited.

```
/* oak_door.kvt */
{
  material:"wood",
  tags:[T;"door"],
  break:{action:"chop", hardness:0.6},
  states:{facing:[T;"north", "east", "south", "west"], half:[T;"lower", "upper"],
          hinge:[T;"left", "right"], open:[T;"false", "true"]},
  orient:"door",
  place:"door",
  forms:{left:{collision:[N;{from:[I;0, 0, 13], to:[I;16, 16, 16]}]},
         right:{collision:[N;{from:[I;0, 0, 13], to:[I;16, 16, 16]}]},
         upper:{collision:[N;{from:[I;0, 0, 13], to:[I;16, 16, 16]}]}},
  support:"down"
}
```

- **Two cells, one block:** each half is a block in its own cell, and both hold the same `facing`, `hinge` and `open`; `half` says which is which. Anything that asks whether a door is open, such as a navigation search reading the world's snapshot, gets the same answer from either half.
- **Facing** is the way the player looked placing it, as for stairs. Closed, the panel is 3/16 m deep on the side of the cell nearest whoever placed it, as Minecraft's are.
- **Hinge** is the side, for someone facing the door's way, it turns on. Placing picks it as Minecraft does: away from a door of the same kind beside it, so the two make a double door; else against the side with more full blocks beside its two cells; else the side of the cell that was clicked.
- **Forms:** `left` and `right` are the lower half closed with each hinge, written facing north, and `upper` is the upper half. An open door is the other hinge's form turned a quarter turn toward its hinge side (clockwise for a left hinge), so its panel lies against that side with the hinge where it was and the handle at the free end. Every form's collision is the same panel, so every state's is a panel no more than 3/16 m deep against one side of its cell, which navigation drops from a door's cell to see the doorway, deciding by `open` who may pass ([Navigation: Blocks for Navigation](Navigation.md#blocks-for-navigation)).
- **Placing** puts the lower half in the cell placed into and the upper half above, which must be free too (air, a fluid or `replaceable`), with neither overlapping a player, or places nothing (`Placing.placed`, `Placing.alsoPlaced`). The lower half needs a solid floor (`support:"down"`); the upper half stands on the lower and needs none.
- **Breaking** either half breaks the door: the other half goes in the same frame's neighbor updates ([Half a door alone](#neighbor-updates)), and the item drops once.
- **Opening and closing:** the place button on a door opens a closed one and closes an open one, whatever the hotbar holds, unless the player sneaks, which places against it as against any block. It repeats while held, as placing does. Both halves change, and so do both halves of the door it makes a double door with: the door beside it on the side away from its hinge, facing the same way with the other hinge. Clients predict it like a place, and the server's answer keeps it or puts it back.
- **Not an edit:** opening and closing changes only `open`. The server tells its chunk listeners apart from other changes (`ServerWorld.ChunkListener.blocksToggled`, after `blocksChanged` for the same frame, only for cells nothing else changed), so navigation needn't rebuild anything; a listener that doesn't say otherwise counts them as changes. Nothing around a door is updated when it opens, since its panel has no solid face either way. Placing and breaking one are edits like any other.
- **For creatures:** `ServerWorld.setDoorOpen`, `toggleDoor` and `doorOpen` open, close and read a door by position, either half, apart from any player's input.
- **Looks:** the lower half's model is two cells tall (`cells: [1, 2, 1]` in its model graph) and draws the whole door, and the upper half's form is drawn with `none`, so the two halves can never be drawn apart, as by one being meshed a frame before the other. A model that reaches out of its cell is fine for meshing: positions in a section are counted from its origin, the section's bounds grow to take in every vertex, and only faces inside the cell are hidden by its neighbors. The door's model graph, `door`, builds `door_left` and `door_right`, which differ only in the side the fittings are on: a solid 2/16 m panel, like a tavern door, with two iron straps running from the hinge side and a handle at the free end, each through the panel and standing out 1/16 m on each side, so the model stays inside its cells.

```
/* looks/block/oak_door.kvt */
{model:"lotomation:block/door_left",
 forms:{left:{model:"lotomation:block/door_left"},
        right:{model:"lotomation:block/door_right"},
        upper:{model:"none"}},
 slots:{panel:{texture:"lotomation:block/oak_planks", material:"lotomation:block/oak_planks"},
        fittings:{texture:"lotomation:block/steel", material:"lotomation:block/steel"}}}
```

- **`/setblock`** sets one half, as it sets any block, so an operator sets both.
- **In code:** `OrientKind.DOOR`, `PlaceKind.DOOR`, `Doors` (hinges, the upper half, what opening changes) and `StateTable.otherHalf` and `whole` in Factory-Core; `ServerWorld.place`, `setBlocks` and the door methods in Factory-Server; `ClientSession.predictPlace` in Factory-Client.
- **Checked** by `TestDoors` in Factory-Core, `TestServerDoors` in Factory-Server and `TestPredictedDoors` in Factory-Client, and in game by `plugins/Factory-Client/scripts/checks/doors.iks`: it places a door on the floor, walks into it closed, opens it, walks through, shuts it, places a second door beside it (hinged on the far side), opens the pair from one, and breaks the second by its upper half.

# Torches

A torch is one block with two forms: standing on a floor, or upright in an iron sconce on a wall, a plate against the wall with an arm out to a ring that holds the stick, so nothing tilts off the grid.

```
/* torch.kvt */
{
  material:"wood",
  tags:[T;"burning"],
  break:{hardness:0},
  collision:"none",
  states:{attach:[T;"floor", "wall"], facing:[T;"north", "east", "south", "west"]},
  orient:"facing",
  place:"floor_or_wall",
  forms:{
    floor:{collision:"none", outline:[N;{from:[I;7, 0, 7], to:[I;9, 11, 9]}], support:"down"},
    wall:{collision:"none", outline:[N;{from:[I;6, 1, 0], to:[I;10, 12, 7]}], support:"front"}
  }
}
```

- **`attach` picks the form,** as a state key whose values name forms does, and `facing` turns it. The wall form is written facing north against the wall on its north side, as a ladder is; the floor form turns too, which only spins its square stick.
- **Placing** against the side of a block hangs it there facing into it. On the top of a block, under a ceiling, or against a side that wouldn't hold it, such as a fence post's or glass's edge, it stands on the block below instead, if there is one; else nothing is placed.
- **Support** is the form's own: the floor form needs a solid face below, the wall form a solid face in front. Either breaks and drops when that goes ([Neighbor Updates](#neighbor-updates)).
- **No collision;** each form is aimed at by its own outline, the stick or the sconce.
- **Looks:** `torch_floor` and `torch_wall` model graphs, with slots `stick` (oak), `sconce` (steel) and `head` (glowing embers). The model has no flame: the flame is a particle effect rising off the head, beside a faint thread of smoke and the odd spark. Each form has its own light and effects, since the head sits 5/16 m from the wall on a sconce and in the middle of the cell on a floor ([Block Looks: Light and Effects](../Rendering/Block%20Looks.md#light-and-effects)).
- **Checked** by `TestTorchPlacing` in Factory-Core and in game by `plugins/Factory-Client/scripts/checks/torch.iks`: it hangs a torch on a wall, aims at its sconce, takes the wall away (it drops), stands one on stone, and takes pictures by day and at midnight.

# Fences

- **Four sides, six forms:** a fence's state is whether it joins each side (`north`, `east`, `south`, `west`). Those pick a form (`post` for none, `end`, `straight`, `corner`, `tee`, `cross`) and a quarter turn (`OrientKind.fenceTurn`). Each form is written with its arms from the north going clockwise: `end` north, `straight` north and south, `corner` north and east, `tee` north, east and south.
- **What it joins:** another fence, the end of a gate, or a block whose face toward it is solid, like a wall; not a torch, a slab's side or glass's edge. Placing works the sides out, and so does every change beside it, as stair corners are ([Neighbor Updates](#neighbor-updates)); a side whose block isn't known keeps what it had, so nothing changes at the edge of what is loaded.
- **Collision** is each form's post and arms a full cell tall; a jump of 1.3 m still clears it.
- **Fence gates** are doors one cell tall, of the `gate` kind: tagged `door` and opened with the place button, by creatures that open doors and by anything else that works a door (`Doors`), with no upper half, hinge or pair. A gate lies across the way it faces, and its leaves open to that side. Placing it is `facing_player`; its looks are `fence_gate.model.yml`, a variant per form.
- **World generation doesn't join fences,** so a template or a road's railing writes its fences' sides itself.
- **Looks:** one recipe, `fence.model.yml`, with a variant per form (`fence_post` to `fence_cross`), slot `wood`.
- **Checked** by `TestFencePlacing` in Factory-Core, and in game by `settlement_blocks.iks`, which sets fences unjoined and checks they join each other and a stone block.

# Beds

- **Two cells long:** the foot where it is placed, facing the way the player looks, and the head in the cell ahead, which must be free. Each half is its own form and draws its own cell (`bed_foot`, `bed_head`), unlike a door, whose lower half draws both.
- **Other halves are faces now:** `StateTable.otherHalf` names the face of the cell the other half is beyond (up and down for doors, ahead and behind for beds), so a broken half takes the other with it the same way for both ([Neighbor Updates](#neighbor-updates)).
- **Beds are where people sleep:** a bed is the anchor a resident's night routine aims at ([Settlements](../People/Settlements.md#what-a-settlement-plan-adds)). Players don't sleep in them yet.
- **Checked** by `TestBedPlacing` in Factory-Core, and in game by `settlement_blocks.iks`.

# First Blocks

Built from the model and texture graphs in `art/`, via `buildModels` and `buildTextures`. `oak_planks` and `oak_stairs` are in the base content with their looks, and `oak_log` has the `axis` kind and `axis_face` placing, and `oak_ladder` has `facing_face` placing and its climbable front.

| Block | Model graph | Texture graphs | Rules |
| --- | --- | --- | --- |
| `oak_planks` | `cube_all` | `oak_planks` | full |
| `oak_stairs` | `stairs`, `stairs_inner_corner`, `stairs_outer_corner` | `oak_planks` | `stairs` orientation and placing |
| `oak_ladder` | `ladder` (slots `rung`, `rail`) | `oak`, `oak_upright` | as above |
| `oak_door` | `door` (meshes `door_left`, `door_right`; slots `panel`, `fittings`) | `oak_planks`, `steel` | [Doors](#doors) |
| `oak_fence` | `fence` recipe, a variant per form | `oak_planks` | [Fences](#fences) |
| `oak_fence_gate` | `fence_gate` recipe, a variant per form | `oak_planks` | [Fences](#fences) |
| `bed` | `bed_foot`, `bed_head` (slots `frame`, `blanket`, `linen`) | `oak_planks`, `wool_blanket`, `linen` | [Beds](#beds) |

The settlement blocks are listed in [Settlements](../People/Settlements.md#blocks).

Each block also gets an item of the same name ([Item Entities](Item%20Entities.md#items-for-blocks)).

# Changes This Needs

- **Factory-Core:** `Block` keeping its state id beside its name and state, so hot paths skip the lookup in `StateTable`.
- **Factory-Client:** `when` in looks.
- **Inputs:** the alternate use button ([Abilities](../Gameplay/Abilities.md)).

# Steps

The order of work toward ladders. Each step is something a player can try in game, which is why inventories and placing come first: without them nothing below can be tested by hand.

1. **Inventories and hotbars** as in [Inventories](../Types%20of%20Things/Inventories.md): the player inventory, the inventory screen and the hotbar, and the creative menu holding every item ([Creative Menu](../Types%20of%20Things/Inventories.md#creative-menu)).
2. **Placing** from the hotbar, taking the item in survival ([Placing and Breaking](#placing-and-breaking)).
3. **Breaking over time** with the crack overlay.
4. **Item entities** ([Item Entities](Item%20Entities.md)): broken blocks drop their items, and players pick them up.
5. **States and orientation:** state lists, state ids, forms, all 24 turns for boxes, nav shapes and solid faces per state, `/setblock` with state, `BlockChanges` with state, and placement kinds that set facing, half and stair corners.
6. **Looks by state:** looks with forms and slots, turned meshes, and the first blocks (planks, stairs) drawn turned in game.
7. **Shaped collision** from forms, for every block that isn't a full cube: stairs, slabs, ladders; and outline boxes for aiming at blocks without collision, like grass and flowers.
8. **Ladders:** the block, climbing movement for players, then climb moves and links in navigation and the follower.
9. **Placement rules and neighbor updates:** support, ladders breaking and dropping with their wall, and the general update with cascades (stair corners already follow their neighbors).

# Open Questions

- **Bulk changes:** how area tools and commands change many blocks at once ([Placing and Breaking](#placing-and-breaking)).
