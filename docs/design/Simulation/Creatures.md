---
status: draft
---

# Creatures

Things that move on their own and aren't players: people, animals, monsters. This page covers how they move, how they are made, driven, sent and drawn. What they want and where they go are in [People](../People/People.md) and [Navigation](Navigation.md). Companion to [Command Frames](Command%20Frames.md), which runs their movement.

**Core rule: a creature moves like a player.** It runs the same movement code against the same blocks, from an input of buttons and a look. Only its body and its numbers differ. What makes the input is a behavior on the server, as for bots ([Fake Players](Command%20Frames.md#fake-players)), so nothing a creature does is beyond what movement allows.

# Bodies and Gaits

Movement takes two records where it used the player's constants:

- **Body:** half its width, its height and its eye height. A box, like the player's, swept through block shapes by `BoxSweep`.
- **Gait:** walking and sprinting speeds, the speed a jump starts with, and climbing speeds (up, the fastest slide down, across). Gravity, the fastest fall and how quickly speed changes on the ground and in the air are the same for everyone.

The player's body and gait are built into the code from the numbers in [Movement](Command%20Frames.md#movement), so a player moves exactly as before, bit for bit.

- **A creature's gait comes from its movement profile** ([Movement Profiles](Navigation.md#movement-profiles)), so navigation and movement read the same numbers and can't disagree about how far a creature jumps. This answers where movement numbers live: in the profile, per creature kind.
- **The jump speed is found by stepping:** the smallest speed, in fixed-point units, whose jump rises at least the profile's `jump_height` under the movement code's own gravity. A square root on doubles would be close, but stepping matches what movement does frame by frame.
- **Step height** stays half a block for every body, as navigation assumes for every size class ([Sizes](Navigation.md#sizes)).
- **A body must fit its size class:** no wider or taller than the class box. A kind whose body doesn't fit is refused on load, since navigation plans with the class box.

# Creature Kinds

Content, one file per kind in `creatures/<name>.kvt`:

- `movement`: the movement profile's full name.
- `width`, `height` and `eye_height`, in meters: the body. A person's (0.6, 1.8 and 1.62) when left out.
- `color`: the box it is drawn as, as `#rrggbb` ([Looks](#looks)). Optional. It goes away once creatures have character looks.

Kinds load after movement profiles and are registered like other definitions, so mods can override them the usual way. A kind that names no profile, or whose body doesn't fit its profile's size class, is skipped with a warning.

The base content has three test kinds until real animals and people come: `person` (a player's body and movement, opening doors and climbing ladders), `critter` (a small animal, 0.5 m wide and 0.6 m tall, quick, no doors or ladders) and `spider` (small, clinging to any surface), with movement profiles of the same names.

# Clinging

Creatures whose profile climbs `any` surface (their gait `clings`) hold on to walls and ceilings, as spiders do. Clinging isn't a movement mode: each frame movement looks at what the body's box touches, so nothing more is kept or sent.

- **Walls are ladders:** a solid collision box touching a side of the body counts as a ladder's face, with the ladder's rules: moving into it or holding jump climbs at the climbing speed, sneaking holds, and with neither the body slides down. Past the top, the body rises clear and walks on over the edge, as at a ladder's top. On the ground a wall it only touches isn't climbed, so walking along one stays walking.
- **Ceilings hold:** off the ground, with its top against a solid box, the body stops falling and the keys move it along at the climbing speed across. Sneaking lets go. In a corner, a wall below the ceiling, letting go of every key slides down the wall instead, so a climber comes down from the ceiling by the corner.
- **The box never turns,** on walls or ceilings, so what is drawn is still exactly what moves.
- **Slick blocks can't be held:** blocks tagged `unclimbable`, glass among them, are walls and ceilings like any other, but nothing clings to them.
- **Outside edges:** a body crawling off a ceiling's edge falls; it doesn't wrap around onto the face above the edge.
- **Navigation plans walls, not ceilings:** a climb up or down a wall is one move from the floor at its foot to the floor on top ([Moves](Navigation.md#moves)). Movement holds a creature on a ceiling, but no path goes across one.

# Flight

Creatures whose profile has a `fly_speed` (their gait `flies`) fly the way creative flight hovers a player: one rule of movement for both, with the body and speed as its only inputs.

- **The flight button flies:** while it is held, the creature hovers when no other key is held, goes where the keys point, turned by the yaw, with jump and sneak rising and sinking straight up and down, all at its fly speed, and blocks stop it as they stop walking. Coming down onto the ground marks it on the ground.
- **Letting go walks:** without the button, it walks, jumps and falls as any creature does, so letting go in the air starts a fall from rest. A creature that doesn't fly walks whether or not the button is held.
- **No sprinting in the air:** a creature flies at its fly speed alone.
- **Navigation plans the flight:** taking off, flying through leaves of open air, and landing are moves of their own ([Moves](Navigation.md#moves)), and the follower holds the button through them and while it hovers at a goal in the air.

# Swimming

Creatures swim by the players' rule ([Movement](Command%20Frames.md#movement)), at their profile's `swim_speed`; one without it sinks and walks the bottom. A fish's profile has `leaves_fluid: false`, which holds it in the water. Navigation plans swimming in, through leaves of open water, and out ([Moves](Navigation.md#moves)); the follower holds jump and sneak to rise and sink through them, and jump into the bank to climb out.

The base content gives people a swim speed of 2 m/s, critters 1 m/s, and a fish 3 m/s; birds and spiders don't swim.

# Special Moves

Movement profiles give some creatures a move of their own ([Movement Profiles](Navigation.md#movement-profiles)), with the ability button, a held button like the others:

- **Leaping:** on the ground, holding the ability button leaps, up the profile's leap height and at a speed that carries it its leap on level ground. In the air it steers at ground control while the button is held, so it lands where it aims.
- **Gliding:** in the air, holding the ability button moves it across at its glide speed where the keys point and lets it sink no faster than its glide sink. Letting go falls.
- **Teleports:** a creature's behavior asks for one with the feet it wants. The server moves it there before its movement step when its kind teleports, the place is within reach, its body fits there, and its teleport is ready again. That is a frame after a blink, and its cooldown after one with a cooldown. It lands at rest, walking.
- **Not in water:** the ability button does nothing to a creature swimming or wading.

**Why the ability button and not jump:** a leaper still jumps a block, and a glider still falls when it walks off an edge without meaning to glide.

**Why the server teleports and not movement:** a teleport is an ability's effect, not a way of moving ([Abilities](../Gameplay/Abilities.md)), and only the server has a creature's cooldowns. Players will teleport through abilities.

The base content has a `frog` (tiny, leaping 4 blocks and 2.2 m high), a `flying_squirrel` (tiny, gliding 4 m/s across, 1.5 m/s down), a `shade` (small, blinking 4 blocks in 0.4 s) and an `imp` (small, teleporting 8 blocks, then not again for 5 s).

# Creature Entities

- **Components:** the same `Movement` and `PlayerInput` a player has, and a `Creature`: the kind's name, its body and its gait. The players' movement system skips entities with a `Creature`.
- **Blocks:** the server's loaded world; missing chunks are solid, so a creature at the edge of the loaded area stops instead of falling. A creature in a chunk that isn't loaded waits, as items do, and its behavior isn't asked for input.
- **They step in world frames,** with item entities, so `/tick` freezing, stepping and changing the rate apply to them ([Clocks](Command%20Frames.md#clocks)). A world frame is 16 ms like a command frame, so the follower and behaviors work the same on both.
- **Inputs come from behaviors:** the bot behaviors (idle, walk, circle, follow, replay) and the path follower (`GoTo`) with the kind's own profile, which already only make inputs. A behavior runs just before the world frame it makes the input for. Behaviors are given the command frame's number, so the crowd's claims and a door's wait count on the same clock as bots'. The follower drives a creature with its kind's body, so it aims at doors from the creature's own eyes.
- **Doors are all they use:** a creature whose kind opens doors and that presses the place button opens or closes the door it aims at, from its own eyes with a survival player's reach, no more often than a player can place. It doesn't place blocks or use items.
- **Bots stay players.** They step in command frames with their player body, as now; creatures are a separate kind of entity.
- **No collision with each other or with players,** as players don't collide yet. The crowd's claims keep followers apart ([Many Agents](Navigation.md#many-agents)).
- **Not saved for now.** Saving comes with spawning, since what a person is lives in their person record, not the entity ([Population](../People/Population.md)).
- **Commands, for tests:**
  - `/creature add <kind> [x y z]` puts one in the middle of a block, or with no block in front of the sender, facing them (from the console, in front of the first person who joined, or at the spawn). A kind's name can leave out its namespace when only one kind has it. It answers with the creature's number, its entity.
  - `/creature remove <number|all>` and `/creature list`.
  - `/creature do <number> <behavior>`, with the bots' behaviors.
  - They need `lotomation.command.creature`, which operators have.

# Network

- **Server authority:** clients don't predict creatures, as with items. Each frame the server sends each player one `CreatureUpdates` message, only when something changed: a creature's kind the first time that player sees it, its feet and facing when they change, and the creatures gone.
- **Interest:** clients get the creatures in chunks they have, like blocks and items.
- **Drawing:** clients interpolate between states, a couple of frames behind, the same way as other players and items ([Other Players](Command%20Frames.md#other-players)).

# Looks

- **For now, every creature is a box** the size of its collision box, so what is drawn is exactly what moves.
- **Colored by kind:** the kind's `color`, or one picked from a hash of its name when it has none, so kinds side by side tell apart.
- **Unturned:** the box doesn't turn with the creature's facing, since its collision box doesn't.
- **Its kind's name above it** while the debug overlay's entity boxes (F3) are on, for scenes with many kinds.
- **A kind the client doesn't have** is drawn as a gray box with a player's body.
- **Later, looks come from a [character](../Rendering/Characters.md) body plan,** made by hand or by a recipe for variety. That waits on body plans, parts, skeletons and animations for non-humans, and on more human costume parts.

# Testing

- **Unit tests** in Factory-Core (`TestBodies`): the player's movement is unchanged (a fixed course of inputs hashes to the same positions), a small body walks under a gap a player can't, a gait's jump rises its profile's height and less than a frame's rise over it, and a body is checked against its size class.
- **Kinds** (`TestDefinitionLoader`): a kind loads with its profile, body and color, gets a person's body and a picked color when it leaves them out, and is skipped when it names no profile or its body is too big for the profile's size.
- **Stepping** (`TestCreatures`): a creature walks at its own gait, the players' system and the creatures' step leave each other's entities alone, and a creature outside the simulated world waits.
- **On the server** (`TestServerCreatures`): `/creature` adds, lists, steers and removes creatures, a creature walks at its kind's speed, and a frozen clock holds it.
- **On the client** (`TestClientCreatures`, `TestCreatureRenderer`): creatures are drawn between the places sent, a little behind, and go once the frame they went in is drawn; a move for a creature the client hasn't been told of is ignored; the box is the body, facing out.
- **Flight** (`TestCreatureFlight`): a bird flies up at its fly speed until a ceiling stops it, hovers, flies forward, and falls back to the floor when it lets go; a walker holding the flight button only jumps.
- **Special moves** (Factory-Core `TestSpecialMoves`): a leaper leaps at least its leap and rises its leap height, steers in the air, and only jumps without the ability button; a player's ability button does nothing; a glider sinks no faster than its sink, goes across at its glide speed and lands about its glide ratio out, and falls straight without the button; a teleport lands at rest, on the ground when there is a floor, not into a block nor out of water for a fish; and a leap's frames in the air match movement's.
- **Following** (`TestCreatureGoTo`): a follower brings a small creature through an opening a block high, the only way past a wall, and a person-sized one gives up.
- **Doors** (`TestServerDoors`): a small creature that opens doors opens one it looks a little up at; from a player's eyes the same look passes over the door, and a kind that doesn't open doors leaves it shut.
- **Looks in the game:** the `creature_look.iks` check, headless, adds a person and a critter, checks that both are sent and drawn and that a walking one moves on the client, takes pictures with and without names, and removes them.
- **Clinging** (`TestClinging`): only `any` climbers cling; walking into a wall climbs it at the climbing speed and over the top, and neither a body that doesn't cling nor one at a slick wall leaves the ground; sneaking holds on a wall, nothing pressed slides down, and walking along a wall stays on the ground; a jump to a ceiling hangs from it, crawls along it and lets go when sneaking, but not at a slick ceiling; climbing into a corner holds at the ceiling, turning away crawls along it, and letting go slides down the wall.
- **Navigation in the game:** the `creatures.iks` check, headless, sends a critter and a person to a goal past a wall with an opening a block high, checks that only the critter goes through, then puts a closed door in the wall and checks that the person opens it and comes through, walks a spider into the wall and checks that it climbs it and goes over, sends the spider to the top of a pillar nine blocks high and back down to the floor, which it reaches only by climbing, sends a bird onto the pillar, which it reaches only by flying, and then to a point in the air, where it must hover, and last fills a pool across the arena, sends a person across it, which it crosses only by swimming and climbing out, and a fish to the pool's far end and then onto the bank, where it must not go. Then a frog leaps the pool, a flying squirrel glides from the pillar's top to the far side, a shade blinks into a sealed stone box, and an imp teleports across the pool rather than walking round it.

# Steps

None left here.

# Open Questions

- **Step height by size class:** half a block for every class now. Half a block for tiny, small and medium, a block for large and huge, and two blocks for gargantuan would suit big bodies better. Navigation needs a change first: a big body stands only where nothing under its footprint is higher than its own cell's floor, so a taller step does nothing for it until it can stand on the highest floor under its footprint within its step. On the generated fixture terrain today, with a player's jump, the largest connected area holds 99.9% of a medium body's places, 45 to 50% of a large one's, 4 to 5% of a huge one's and 3 to 4.5% of a gargantuan one's.
