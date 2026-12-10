---
status: draft
---

# Inventories

How items are stored, counted, shown, found and moved: the player's inventory, storage blocks, machines, and the one transfer interface between them. Companion to [Machines](Machines.md), [Factory Network](../Simulation/Factory%20Network.md) and [Game Interface](../Rendering/Game%20Interface.md).

The player inventory works more like Factorio than Minecraft: it has no size limit, every stackable item type has one entry with one count, and it is always sorted. A player can carry a hundred thousand item types with billions of each, so storage, sorting and search are built for that.

# Items and Counts

- **An item key** is an item type id plus the components that stack overrides from the type's defaults (the Minecraft 1.20.5 model). Override sets are canonical and interned, so two keys are equal when they are the same object, and most keys are just the type id.
- **Counts are 64-bit**, capped at **2^61** (2,305,843,009,213,693,952). Adding any two counts at or below the cap fits in a `long`, so a merge adds, then compares with the cap; no checked arithmetic on the hot path.
- **Stacking modes**, chosen by the item definition:

| Mode | Examples | Storage | Merging |
| --- | --- | --- | --- |
| `plain` | blocks, ingots | key -> count | Counts add. |
| `pooled` | charge, freshness | key -> count and a pooled total | Counts and totals add; taking N items takes the average value. |
| `unique` | wands, part-filled portable tanks, renamed items | a list of records under the type | Never merge; the grid shows one icon that expands. |

- **`plain` and `unique` are built first.** Wands (a sequence of spell cards) and part-filled portable tanks are the first planned `unique` items ([Machines](Machines.md#what-this-asks-of-inventories)).
- **`pooled` is reserved.** Nothing uses it yet, though freshness for the few processes that spoil ([Materials](Materials.md#organics-and-biology)) and tool charge ([Tools](Tools.md#wear-and-charge)) are candidates. It is a reserved name in the item definition, and the inventory save format carries a version so adding it is a migration.
- **Wear is not `pooled`.** Worn parts are plain items with a rounded wear component; see [Wear](#wear).
- **Names can come from components**, like "Bucket of Water", and search matches those names too.
- **Items from a missing plugin** are kept as placeholder records with their original key and count. They show as "unknown item", can't be used, and turn back into the real item when the plugin returns. Nothing is deleted because a plugin is gone.

# Merged Inventories

The player inventory and storage blocks (chest-like containers) are merged inventories: a map from item key to count, with no slots.

- **Items only.** The player inventory holds fluids only inside containers (buckets, bottles, jars, portable tanks). Fluid storage blocks are tanks, not merged inventories.

- **One entry per stackable key.** A key at the cap takes nothing more: pickups, transfers and crafting results stop there.
- **Partial moves:** when an item entity, a container or a machine offers more than fits, the part that fits moves and the rest stays where it was.
- **Crafting** is refused when its result would go past the cap, rather than voiding the result.
- **When a key is full**, the player sees "\<item\> is full" once, not on every tick while standing on a pile.
- **Storage blocks have no size limit** for now.
- **Death never drops the inventory.**

## Pickup Lists

Each player has three lists of item keys (or searches):

- **No pickup:** these items stay on the ground.
- **Auto-void:** these are destroyed as they are picked up.
- **Void when full:** these are picked up normally, and the part that would go past the cap is destroyed instead of left on the ground.

## Item Entities

- **One entity holds one key and a 64-bit count**, never one entity per stack.
- **Entities of the same key within 0.75 m of each other merge**, so a dropped mountain of items is still one entity.

# Showing Counts

- **Exact** up to 9,999.
- **Then 3 significant figures** with a suffix: `10.2K`, `152K`, `1.52M`, `2.14B`, `3.07T`, `4.11Qa`, `2.30Qi`.
- **Always rounded down**, so 999,999 shows `999K`, never `1M`. The player never sees more than they have.
- **An option** switches the suffixes to scientific notation (`2.30e18`). The default is the suffixes.
- **The tooltip** shows the exact count with thousands separators.

# The Inventory Screen

A scrolling grid of item icons (or models) with their counts, a search bar above it, and a sidebar of filters. The grid only builds the rows on screen.

- **Opening:** E opens and closes it. Escape closes it too.
- **Layout:** the search line across the top, with a toolbar under it for the sort, its direction, the grouping, the recently acquired bar, saving the search, making a pinned list, and completions for the word being typed. Below them, the sidebar, the inventory's grid with the recently acquired bar over it, and in creative the creative menu's grid; the shown hotbar runs along the bottom. Each section sits on a bordered panel, and each grid fills its panel with empty slots past its last item, so it reads as a grid even when nearly empty. The screen is as large as it wants to be, but never past the window's edges.
- **Scrolling:** a grid with more rows than fit scrolls with the mouse wheel, and only the rows in view are drawn. With the screen open, the wheel scrolls rather than moving the hotbar selection.
- **The text fields have the keyboard only while typing in them,** so keys like E and the number keys type there. Enter or a click elsewhere leaves them, and the keys act on the screen again.
- **Tooltips** show an item's name, its exact count (in the creative menu, how many the player has), its key, its mod, its material and its tags.
- **The item menu** opens on Shift-click over an item in either grid: its name and count, taking an exact amount, and which pinned lists it is on.

## Taking and Depositing

- **A click takes the whole entry** onto the cursor.
- **Right-click takes half.**
- **Taking an exact amount:** in the item menu, a slider and a text field. The slider is logarithmic, because counts span nine orders of magnitude. The field accepts `64`, `1,000`, `1k`, `1.5m`, the suffixes up to `Qi`, `half` and `all`, shows what it reads as, and takes at most what there is; Enter or Take puts it on the cursor. The last amount typed is remembered per item, on the player's computer.
- **Clicking a held stack on an inventory deposits as much as fits**, which can be far less than what is held, like dropping an entry of 2 quintillion onto a machine slot that holds 10. The rest stays on the cursor.
- **Clicking held containers on a machine** empties or fills whole containers only, as many as fit, through the machine's container rule ([Containers](#containers)).
- **Closing the screen** returns whatever is on the cursor to the inventory.
- **Quick-stack to nearby containers** (Terraria style): deposits everything a storage block within 10 m already holds, and nothing else.
- **Locked items** are skipped by quick-stack and every other deposit-all. The lock is a per-player list of item keys, toggled from the item menu, and locked entries show a small lock on their icon.

## Hotbars

- **The selected item's name** shows above the hotbar for 2 s when the selection changes, fading out over the second half.
- **Hotbar slots refer to inventory entries.** They are not a container and hold no items: a slot shows an item and its inventory count, and using it draws from the inventory. A slot whose item runs out keeps its reference and shows 0.
- **10 hotbars of 10 slots**, one shown at a time, with its number beside it.
- **The selected slot goes with every input,** so placing on the server uses the slot the client had selected in that frame ([Command Frames: Inputs](../Simulation/Command%20Frames.md#inputs)).

| Input | Does |
| --- | --- |
| 1-0 | Select a slot in the shown hotbar |
| 1-0 over an item, with the inventory screen open | Point that slot of the shown hotbar at the item |
| Left Ctrl + 1-0 | Show that hotbar |
| Mouse wheel | Move the selection along the shown hotbar: down for the next slot, wrapping around |
| Left Ctrl + mouse wheel | Cycle through the hotbars, keeping the selected slot |
| Middle mouse button | Pick block: point the selected slot at the item of the block aimed at, in any game mode, as slots hold no items; nothing happens aimed at nothing or at a block no item places |

- **On the inventory screen,** the shown hotbar sits below the grids. Clicking a slot while holding items points it at their item, and the items stay where they came from; right-clicking a slot empties it.

Left Ctrl is also sprint, so while sprinting the number keys switch hotbars rather than slots. Left Alt isn't used because holding it frees the mouse ([Game Interface](../Rendering/Game%20Interface.md#key-bindings)), so the wheel would scroll whatever GUI is under the cursor.

Each of these is a control the player can rebind ([Game Interface: Key Bindings](../Rendering/Game%20Interface.md#key-bindings)). Checked in game by `plugins/Factory-Client/scripts/checks/hotbar_wheel.iks` (the wheel, with and without Ctrl) and `pick.iks` (picking a ladder, and the sky).

A clickable hotbar switcher like Factorio's may come later.

## Sorting

- **The grid is always sorted.** Sort by **name**, **count**, **mod** or **material**, ascending or descending. Ties break by name, then by key, so the same inventory always gives the same order.
- **Group by** category (the first sidebar category an item is in, in the sidebar's order, else Other), mod or material (No material last), with a header over each group.
- **No jumping:** the order is worked out again when the screen opens, when the search, sort, grouping or sidebar entry changes, and when the mouse leaves the grid. Items that arrive in between go after the rest under a New header, with a green frame for 2 s, and take their sorted place at the next of those. Items that run out stay where they are, showing 0, until then.
- **Recently acquired** is a separate small bar of the last ~10 item keys picked up, which can be turned off. Only those few are tracked, not times for the whole inventory.

## Search

EMI's syntax, since players coming from modpacks already know it:

| Syntax | Matches |
| --- | --- |
| `word` | name or key contains the word (localized and English) |
| `@mod` | the item's mod or plugin starts with it |
| `#tag` | the item has the tag, from itself, its material, or a parent tag; with or without the tag's namespace |
| `$text` | tooltip text |
| `/regex/` | name or key matches the regular expression somewhere, ignoring case; it may hold spaces and `\|` |
| `"two words"` | the exact phrase in the name |
| `a b` | both |
| `a\|b` | either |
| `-term` | excludes the term |
| `key:value`, `key>value` | a field: `material:iron`, `count>1m` |

- **Fields** extend the search without spending a new symbol on each: `material:`, `mod:` and `tag:`, and `count` with `:`, `=`, `>`, `<`, `>=` and `<=` and amounts as the exact-amount field reads them. A word with a colon that names no field, like a whole key, is a plain word.
- **Half-typed terms** like `count>` or an unclosed `/(regex` match nothing until they are whole.
- **Autocomplete** for mod, tag and material names: after `@`, `#`, `mod:`, `tag:` or `material:`, the toolbar shows up to eight completions, and clicking one completes the word.
- **Speed:** each item key keeps a lowercased name (localized and English), its tag ids as a bitset, and a collation key for sorting by localized name. A substring scan over 100,000 names takes milliseconds, so there is no search index. Tooltip text is built in the background and cached.

## Sidebar

- **Every sidebar entry is a filter.** Selecting one combines it with whatever is in the search bar, and each entry shows how many items it matches.
- **Built-in categories** are saved searches: Machines `#machine`, Containers `#container`, Ores `#ore`, Food `#food|#beverage`, Liquids `#liquid` and Blocks `#block|#solid`, in that order.
- **User entries** are either saved searches or pinned lists of chosen items. Save search keeps the search line's text as an entry named by it; New list makes an empty list, and the item menu puts items on lists and takes them off. Each user entry has a button to remove it.
- **Kept on the player's computer,** in `<home>/settings/inventory.kvt`, with the sort, grouping, the recently acquired bar and the remembered amounts, so they carry across games and servers.

## Creative Menu

A second grid, beside the inventory's in creative mode, holding every item the game has: every registered item and every block's item, like Minecraft's creative inventory or NEI's cheat mode.

- **Same screen, same tools:** it uses the inventory screen's search syntax, sidebar and sorting, so finding a block in it works like finding one in the inventory.
- **Taking:** a click takes one of the item onto the cursor, right-click 64, and the exact-amount field any amount. Depositing it into the inventory adds it there like any other item.
- **Hotbar:** clicking an item from the menu onto a hotbar slot, or pressing a slot's number key over it, points the slot at it, and adds nothing to the inventory, since slots hold no items ([Hotbars](#hotbars)). In creative, using the slot takes nothing, so it works whether or not the player has the item. Back in survival the slot shows the player's count, 0 if they have none.
- **Destroying:** dropping a held stack onto the menu's grid destroys it.
- **The server checks:** taking from the menu is a request the server refuses unless the player is in creative mode.
- **Item icons:** a block item shows a picture of its block: its look's own model, unturned as an item lying in the world is, seen from above with the top, south and east sides showing. The client draws each icon on the CPU the first time it is shown, 64 by 64 pixels, with sharp texels, faces shaded by the way they point (top brightest, then south, then east), see-through texels left as holes, and a 1 m cell filling the picture so a slab or a tuft looks as small beside a full block as it does in the world. An item with an item look, as every item that isn't a block has and a torch has, shows its picture instead, scaled up with its pixels kept sharp ([Block Looks: Item Looks](../Rendering/Block%20Looks.md#item-looks)). An item with neither, and a block without a look, shows a colored square picked from its name, with its initials. The `icons.iks` check takes pictures of the hotbar and the inventory screen to look at.

# Moving Items

All item and fluid movement goes through one interface, whatever is on either side: players, merged inventories, machines, tanks, pipes and item entities. It is generic over the resource: item keys moved in counts, and fluid keys moved in ml.

```java
interface Storage<K extends ResourceKey> {
	long insert(K key, long amount, AccessContext context, Transaction tx);
	long extract(K key, long amount, AccessContext context, Transaction tx);
}
```

- **Each returns how much it actually moved.** Partial moves are normal.
- **Fluid keys** work like item keys: a fluid type plus component overrides, interned. Fluid amounts use the same 2^61 cap, in ml.
- **Transactions** commit or roll back every side together, so nothing is ever in two places or none. One transaction can move items and fluids at once, like a full bucket whose water goes to a tank while the empty bucket goes to a slot. Fabric's Transfer API (`Storage<ItemVariant>` and `Storage<FluidVariant>` with transactions) is the model.
- **Simulating is just rolling back:** a pipe asks how much a machine would take by inserting in a transaction it then aborts. Rules decide during the transaction, and nothing outside the inventories changes until commit, so a simulated move and a real one always agree.
- **The access context** says who is moving (a player, a pipe, a machine) and through which port: a machine face, or a multiblock hatch. The same inventory can answer a player and a pipe differently.
- **Committing wakes machines.** A Starved or Blocked machine sleeps until something changes ([Status](Machines.md#status)), so a committed insert into it, or extract from it, wakes it to check again.
- **Auto-output** is the machine itself moving: it extracts from its own output slots and inserts into whatever is on a pushing port, as the actor.
- **The server decides.** Client prediction only changes what the player sees until the server's answer arrives.

# Machine Inventories

Machines have fixed slots and tanks instead of a merged map. A slot holds one item key and a tank one fluid key; each has a capacity and a role, and never merges with its neighbors. The roles are those in [Item slots](Machines.md#item-slots): input, output, byproduct, fuel, catalyst, tool part, shape, program, pattern, upgrade, container and payload. Each role has its own rule for when it's consumed, which the recipe reads.

Whether a machine takes something is decided in layers, and each layer can only narrow what the one before it allowed:

1. **Inherent limits:** from the machine type, the same for every block of it. The slots and tanks, their capacities, and what each role can hold, as a union of sources. Plugins widen a role only by registering a source.
2. **Configuration:** set by the player on each machine. Recipes, slot filters and locks, and port assignments. Which of these each machine type offers is up to the type.
3. **Current state:** free space, and how much of each ingredient the configured recipes want buffered. This turns "allowed" into an amount.

## Capacity

- **Capacity depends on the machine's grade and upgrades,** and is worked out again with its acceptance tables. A parallel-64 machine needs 64 crafts' worth of each input.
- **Shrinking never destroys anything.** When an upgrade comes out and a slot holds more than its new capacity, the items stay; the slot takes nothing more until it's below capacity again.

## Hand-Only Roles

Shape, program, pattern and upgrade slots set what a machine does rather than feeding it, so **automation doesn't fill them** unless a port is assigned to that slot, for setups that swap molds or programs on purpose. Players fill them by hand. Without this, a pipe of molds could land in the shape slot and quietly change what the machine makes.

## Wear

- **Wear is tracked in the slot while a part is in a machine,** exactly, as a value on the part in use. A tool-part slot holding several parts wears only the one in use.
- **Wear is rounded only when a part comes out,** toward more worn (to steps such as every 10%), and kept as a wear component. Rounding toward fresher would let taking a part out and putting it back undo wear.
- **Taking out N parts** gives N-1 fresh ones and 1 worn one, as two keys. A fresh part has no wear component, so fresh parts stack as one plain entry.
- **Putting a worn part in** reads its wear component into the slot.

## Containers

- **Whole-only containers** (buckets, bottles, essence jars) hold exactly their size of a fluid, or nothing. The fluid is a component, so full buckets of water are one plain key. Machines fill and drain them whole: the fluid moves to or from a tank, and the container goes to or from a container slot, in one transaction.
- **Any-amount containers** (portable tanks) store a fluid by the ml. Empty ones are plain and stack; a filled one is `unique`.

## Multiblocks

A multiblock's slots and tanks are spread over its hatches. The controller sees one combined inventory per role; each hatch is a port that pipes connect to, and the access context names the hatch an insert came through. Ritual pedestals are one-slot hatches.

## Item Entities as a Source

Machines that take dropped items, like the Transmutation Pool, turn an item entity touching them into an ordinary insert with the entity as the source.

Example sources for the inherent limits:

```
input slots    <- inputs of every recipe this machine type can run
fuel slot      <- items with a burn value
upgrade slots  <- items tagged #upgrade/<machine type>
```

## Recipes

- **A recipe is both a filter and a behavior.** A machine configured with recipes accepts only the union of their inputs, and only makes those recipes.
- **Ingredients are limited by amount, not just allowed:** each configured recipe asks for a couple of crafts' worth of its inputs, and an ingredient several recipes share gets the sum. Without that, a pipe full of one shared ingredient fills every slot and the machine stalls waiting for another.
- **A "fill up" toggle** drops the per-recipe buffer and takes as many inputs as the slots hold.
- **When several recipes can run,** the first in the configured order runs.

## Where an Item Goes

A rule picks the slot, not just yes or no. For an item that could go in more than one slot, such as wood that both burns and smelts, the first of these that decides wins:

1. **Port assignment:** this face or hatch feeds that slot.
2. **Slot filter or lock.**
3. **Configured recipe.**
4. **A slot already holding that key** gets more of it, so pre-filling a slot steers what follows.
5. **The machine type's default order of slot roles,** such as input before fuel. Hand-only roles are never in it.

There is always an answer, so an insert behaves the same way every time. Every decision carries the rule that made it (`ROUTED: fuel via north face`, `REFUSED: input filter`), which the UI shows on pipe connections and in a "why isn't this moving" view, and tests can check.

## Who the Rules Apply To

- **Configuration applies to automation.** A player can put items in by hand that a filter or port assignment would turn away from a pipe.
- **Inherent limits apply to everyone.** A machine refuses an item it could never use, from a player too.

## Items a Machine No Longer Accepts

- **Filters only decide what goes in.** They never invalidate what is already inside.
- When the configuration changes or a plugin's recipe goes away, items already in the input slots stay where they are. If the machine can't use them, it stops. Automation doesn't pull them out; the player takes them out by hand.

## Breaking a Machine

Everything in its slots, upgrade slots and hatches goes to the player who broke it, as items. **Fluid in its tanks is lost**, since the player inventory holds fluids only in containers. The machine itself becomes a plain item ([Identity](Machines.md#identity)).

## Speed

Pipes ask machines what they accept constantly, so rules don't run on each ask. Item and fluid keys are interned integer ids, and each machine keeps an acceptance table per slot and port: the intersection of its inherent limits and its configuration, with the capacities. The table is rebuilt when the configuration, grade or upgrades change, when the recipe, item or fluid registries change, or when a plugin loads or unloads. Each tick, an ask is a lookup plus a free-space check.

Rules that plugins register come with handles, and unloading the plugin removes them and rebuilds the tables.

# Networking and Saves

- **The server sends inventory changes keyed by item key,** never the whole inventory. The client keeps the sorted view and patches it.
- **Saves** store each inventory as its keys and counts, with a format version (see [Save File Format](../User%20Data/Save%20File%20Format.md)).

# Steps

The inventory comes first in the order of work toward ladders ([Block States: Steps](../Simulation/Block%20States.md#steps)):

1. **The player inventory:** item keys and counts, saved in the player file, with changes sent by key.
2. **The hotbar:** 10 hotbars of 10 slots, the selected slot in each frame's input, drawn at the bottom of the screen.
3. **The inventory screen:** the sorted grid with taking and depositing, search and sidebar.
4. **The creative menu.**
5. **The rest of the screen:** exact amounts, sorting choices and grouping, the sidebar, recently acquired, and the remaining search syntax (`$tooltip`, `/regex/`, fields).
6. **Still to come on the screen:** locked items, renaming saved searches and pinned lists, the scientific-notation option for counts, and localized names.

Machine inventories, the factory network and quick-stack come later, with machines.

`plugins/Factory-Client/scripts/checks/inventory.iks` checks the player's side in a running game: `/give`, opening the screen, pointing a hotbar slot with a number key, taking from and destroying into the creative menu, picking slots and hotbars, recently acquired items, each sort and grouping, sidebar entries, fields in the search, taking half from the item menu, saved searches, and arrivals under New. Run it headless (`-Dikala.headless=true`), so the player's own mouse doesn't move the one it drives, with a folder for pictures of the screen as `-Dikala.test.scriptArgs`.

# Open Questions

- **Hotbar switcher:** whether to add a clickable one like Factorio's.
- **Quick-stack targets:** only storage blocks, or machines as well.
- **Machine types:** the slots, capacities and configuration options each machine type offers.
- **Storage block limits:** unlimited for now; a limit by types, by total count or by tier may come later.
- **Pooled values:** if charge or freshness are ever added, whether averaging is too generous.
- **Wear steps:** how coarse the rounding is when a part comes out ([Machines](Machines.md#open-questions)).
