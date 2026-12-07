---
status: draft
---

# Item Entities

Items lying in the world: dropped by a block that broke, thrown by a player, spat out by a machine. They fall, slide, settle and merge, all in the deterministic simulation, and are picked up into the inventory. Companion to [Inventories](../Types%20of%20Things/Inventories.md#item-entities), which sets how they stack, and [Command Frames](Command%20Frames.md), which runs them.

**Core rule: an item entity is one item key and a count.** One entity holds one key and a 64-bit count, never one entity per stack, and entities of the same key within 0.75 m merge ([Inventories](../Types%20of%20Things/Inventories.md#item-entities)). A mountain of dropped cobble is one entity.

# What One Is

Simulated components, small immutable records like a player's ([Simulated State](Command%20Frames.md#simulated-state)):

- **Item:** the item key (type plus overrides) and the count.
- **Body:** position, velocity, on-ground and resting flags, in the simulation's fixed point.
- **Times:** the world frame it despawns on, and the frame before which it can't be picked up (so a thrown item isn't caught straight back).

# Physics

Items are the first world things, so they arrive with world frames ([Command Frames, step 2](Command%20Frames.md#steps)): a world-thing system, on the world clock, so `/tick` freezing and stepping applies to them as to the rest of the world.

- **A box 0.25 m across**, as Minecraft's, swept through block shapes with the same `BoxSweep` as players, y first, then x, then z. Slabs, stairs and ladders stop it by their boxes; a grass tuft doesn't.
- **Gravity** of 16 m/s^2 with air drag, so items fall a little softer than players and top out near 40 m/s (Minecraft's 0.04 blocks a tick squared, 2% drag a tick).
- **On the ground** they slide to a stop by friction. It is the same for every block for now; friction by the block under them, so ice keeps them going, comes with block properties for it.
- **Resting:** an item that is on the ground and not moving stops being stepped. It wakes when a block in or under its cell changes, or something touches it. Most items in the world are resting, and cost nothing.
- **Inside a block:** an item a block appears around (placed on it, or a falling block landing) is pushed toward the nearest open neighbor cell, as Minecraft does.
- **Thrown and dropped** items start with a small toss, from a random seeded by the entity, the frame and a salt ([Determinism](Command%20Frames.md#determinism)), so a broken block's drop pops out the same way on every replay.
- **Fluids:** fluid blocks don't stop an item, so it falls through water as through air for now; sinking slowly, floating and being carried by flowing water come with fluids.

# Merging

- Every few world frames, each item that moved looks for items of the same key within 0.75 m, using a grid of cells; resting items are found but don't search.
- The older entity takes the other's count, at the average position weighted by count. Order is by entity id, so it is the same every run.
- Counts add without overflow: past 2^63 - 1 the rest stays a separate entity.
- The merged entity keeps the later despawn frame.

# Despawning

- **An item despawns after 5 minutes in loaded chunks,** as in Minecraft. Only time while its chunk is simulated counts: an item in a chunk nobody is near waits.
- **Stored as a frame:** the despawn frame is on the world clock, so `/tick` freezing pauses it like everything else. When its chunk unloads, the time left is saved instead, and the frame is set again from it on load.
- Resting items despawn too; a resting item needs no step for it, only a check of its despawn frame. Every item's frame is checked each world frame for now; a queue per chunk, in despawn order, is for when there are many.

# Pickup

- **A player picks up** an item whose box touches theirs grown by 1 m sideways and 0.5 m up and down, once its pickup frame has passed: 0.5 s for a block's drop, 2 s for an item the player threw.
- **The server decides,** and the client draws the item flying to the player. Pickup isn't predicted, since a wrong guess would show an item vanishing and coming back.
- **How much is taken** follows the inventory's rules ([Inventories](../Types%20of%20Things/Inventories.md#merged-inventories)): the part that fits moves and the rest stays on the ground. Pickup lists, which refuse or void an item, are not built yet.
- **Throwing:** Q throws one of the selected item and Ctrl+Q all of it, forward from the eye at 6 m/s with a little lift ([Game Interface](../Rendering/Game%20Interface.md#key-bindings)). A creative player throwing an item they have none of throws one anyway, as the creative hotbar is a palette.
- **Creative players** pick up like anyone else.

# Looks

Drawn by the client alone; nothing here is simulated:

- **Block items** draw their block's look (default state) at 0.25 m.
- **Other items** draw their icon as a flat cutout 1/16 m thick, a voxel per pixel, as Minecraft does. That needs item looks (`looks/item/<id>.kvt`), which don't exist yet; until then an item draws as a colored cube picked from its name, as blocks with no look do.
- **More of them** draws up to four copies, slightly apart, by the count (1, 2+, 16+, 64+), so a big pile reads as a pile.
- **Bobbing and spinning** are drawing only, from the client's clock.

# Network

- **Server authority:** clients don't predict items. Each frame the server sends each player one reliable `ItemUpdates` message, only when something changed: an item's key the first time that player sees it, its count and position when they change, the items gone, and who picked each one up, so the client knows where to fly it. Nothing is sent for an item at rest.
- **Clients interpolate** between the positions, drawn a couple of frames behind, the same way remote players are ([Other Players](Command%20Frames.md#other-players)).
- **Interest:** clients get the items in chunks they have, like blocks.

# Items for Blocks

Every block has an item of the same name, made by the registry when no item file of that name exists, so breaking `oak_ladder` drops `oak_ladder`. An item file can still name a different drop (an ore dropping its ore item) once drops are data.

# Saving

In each chunk's entity file ([Save File Format: Entity Contents](../User%20Data/Save%20File%20Format.md#entity-contents)), with the item and count in `data`, saved and loaded with their chunk ([When Chunks Are Saved](../User%20Data/Save%20File%20Format.md#when-chunks-are-saved)). Despawn and pickup times are kept as frames left, so an item saved with a minute to go still has a minute when it comes back.

# Steps

Built: world frames with item entities in them (components, physics, resting, merging and despawning), drops from blocks broken in survival, throwing, replication with client interpolation, looks for block items, pickup into the inventory, and saving with their chunks. Still to come:

1. **Pickup lists** that refuse or void items.
2. **Friction by block, and fluids** carrying and floating items.
3. **Item looks** for items that aren't blocks.

# Open Questions

- **Item looks:** whether items that aren't blocks get hand-made icons or icons made from graphs. Block items' icons are drawn from their block's model ([Inventories](../Types%20of%20Things/Inventories.md)).
