---
status: draft
---

# Abilities

How anything a player, NPC, item or machine *does* to the world is defined and simulated: sword swings, thrown potions, drinking a potion, fireballs, wand spells, dashes, guns, auras and passive bonuses. It also covers the stats, modifiers, status effects, damage types and equipment that abilities read and change. The base game uses a small part of this; the rest is there so mods can build RPG systems, spell schools and firearms on one foundation instead of each bringing its own.

Related: [Command Frames](../Simulation/Command%20Frames.md) (simulation, prediction, determinism), [Tools](../Types%20of%20Things/Tools.md) (actions, weapons, armor, damage types, wands), [Magic Branch](Magic%20Branch.md#spell-engines) (spell cards, potions), [Inventories](../Types%20of%20Things/Inventories.md) (items, wands as `unique`), [Side Branches](Side%20Branches.md#combat) (combat is optional), [Mods](../User%20Data/Mods.md) (registries, sides, rule sync), [KVT](../User%20Data/KVT.md) (data files), [Design Pillars](../Design%20Pillars.md).

**Core rule: an ability is data that says how a payload reaches things and what it does to them.** The engine provides a fixed set of building blocks (activation, timeline, delivery, filter, resolution, effect). Content puts them together, and mods add new blocks through registries. A sword, a potion and a fireball are the same kind of thing, just put together differently.

# Principles

1. **One system for every verb.** Melee, projectiles, hitscan, self-buffs, area denial, movement abilities and passive bonuses all use the same definition, simulation and prediction path. A mod's gun and the base game's wand differ only in their data.
2. **Delivery and effect are separate.** *How it gets there* (a swept arc, a lobbed bottle, a ray, a dash) is independent of *what it does* (damage, heal, ignite, push, slow). Each can be swapped without touching the other, and each is its own registry.
3. **Every effect changes a stat or is a named special.** Damage, healing, buffs, debuffs, status effects and speed changes are all modifiers on registered stats. The few things that aren't numbers (spawning, teleporting, granting an ability, editing a block) are their own effect types. This keeps the effect list short and makes new stats free for mods.
4. **Buffs and debuffs are the same thing with a different sign.** There is no separate "debuff" category; a slow is a negative modifier on movement speed.
5. **Abilities are pure steps.** They follow the [Command Frames](../Simulation/Command%20Frames.md#determinism) rules: integer and fixed-point math, times stored as end frames, seeded randomness, no hash-order iteration. Every piece of ability state is a simulated component, so rollback needs no undo logic.
6. **Stats are content, not engine.** The engine knows how to store, modify and read stats; it has no built-in list of them. Lotomation registers the few the base game needs, and a mod registers the rest, including a full 5e-style stat block ([Stats](#stats)).
7. **Bounded numbers.** Following [Tools](../Types%20of%20Things/Tools.md#combat), combat numbers stay small and bounded: gear helps, but a modest gap stays winnable. The engine does not enforce this; the base game's content and default formulas follow it.
8. **Combat is optional, abilities aren't.** Most of the base game's abilities are peaceful: a dig spell, a mining-speed potion, a dash for travel, a ward. Anything harmful is tagged `harmful`, so a server can limit it (PvP, protected areas) without touching utility abilities ([Tags and Categories](#tags-and-categories)).
9. **Everyone uses the same abilities.** Players, creatures, NPCs, enemies and machines all use the same definitions, timelines, deliveries and effects ([Users](#users)). A creature's bite and a turret's shot are abilities like a player's sword swing, so a modded weapon works for anyone that holds it.

# Anatomy of an Ability

```
Ability definition
  activation   how it starts: press, hold, charge, channel, toggle, passive, use-item
  requirements expressions that must be true to start it
  costs        what it spends, and when
  timeline     phases in frames: windup, active, recovery; cooldown; charges
  deliveries[] how each payload reaches things, attached to a phase
    filter     who or what can be affected
    resolution how a hit is decided: always, attack roll, saving throw, chance
    effects[]  what happens to each thing affected
    then       an optional delivery that starts where this one lands
```

| Part | Answers | Registry |
| --- | --- | --- |
| Activation | When does it start, and how does input keep it going? | `activation_types` |
| Requirements | May this entity use it right now? | expression functions |
| Costs | What does it spend? | `cost_types` |
| Timeline | How long does each part take, and when can it be used again? | (engine) |
| Delivery | How does the payload reach things? | `delivery_types` |
| Filter | Which things in reach are affected? | `target_filters` |
| Resolution | Did it hit, and how well? | `resolutions` |
| Effect | What does it do to each thing it hits? | `effect_types` |

## Activation

| Activation | Behavior | Examples |
| --- | --- | --- |
| `press` | Starts on a press; runs its timeline once | Sword swing, fireball, dash |
| `hold` | Repeats its active phase while held, at a set rate | Automatic gun, flamethrower, mining beam |
| `charge` | Holding builds a charge level; releasing starts it at that level | Bow, charged throw, charged spell |
| `channel` | Active while held, up to a maximum; costs per period | Healing beam, a long cast |
| `toggle` | On until pressed again, disabled or out of resources; costs per period | Aura, shield, night vision |
| `passive` | Always on while granted ([Granting Abilities](#granting-abilities)) | Equipment bonuses, set bonuses, a trait |
| `use_item` | `press`, and also consumes or charges the item that grants it | Drinking a potion, eating, reading a scroll |

- **Toggles in groups:** an ability can list exclusive groups. Turning on one ability in a group turns off the others (only one stance, only one aura).
- **Toggles and control effects:** each toggle says which control statuses turn it off (a stun drops most toggles; a passive trait drops for nothing).

## Timeline

All times are whole command frames. Data files may give seconds (`0.25`), which the loader rounds to the nearest frame once, at load, so the simulation only ever sees frames.

| Phase | Meaning |
| --- | --- |
| **windup** | From activation until the payload goes. Interruptible if the ability says so: damage, a control status or moving can cancel it, and say whether the cost is refunded. |
| **active** | The payload's window. A swing's arc sweeps during it; a hold ability repeats in it. |
| **recovery** | After the payload, before another ability can start. Also what spell cards call *cast delay*. |
| **cooldown** | From a chosen point (end of active by default) until this ability can start again. Other abilities aren't blocked by it. |
| **charges** | Optional. Uses available before a recharge or reload; a gun's magazine, a wand's spare casts. Recharge is one charge per period, or all at once by a reload ability. |

- **State stores end frames,** per [Command Frames](../Simulation/Command%20Frames.md#determinism): the active ability's phase and the frame the phase started, and each cooldown's end frame. A rollback restores them like anything else.
- **One ability runs at a time per entity** by default. Abilities that can run alongside others (a toggle, a passive, a dash that cancels a swing's recovery) say so with `concurrent` or `cancels: [...]`.
- **Input buffering:** a press during another ability's recovery is kept for a few frames (data, default 6) and starts when recovery ends, so chained attacks feel responsive.
- **Movement during phases:** each phase can set a movement scale (slower while winding up a heavy swing) or root the user. Movement abilities override movement for their active phase (`forced_move` in [Effect types](#effect-types-in-the-base-game)).

## Costs

| Cost type | Takes from | Prediction |
| --- | --- | --- |
| `pool` | A pool stat on the user: mana, health, or a modded stamina or spell slots | Predicted |
| `item_charge` | The charge on the item that grants the ability (the multitool's charge, a gun's ammo counter) | Predicted |
| `item` | Items from the user's inventory, through `Storage` transactions ([Inventories](../Types%20of%20Things/Inventories.md)) | Server only: the client shows the use, the server takes the items |
| `self` | The item that grants the ability (a thrown potion, a consumed scroll) | Server only, like `item` |
| `fluid` | An amount of one fluid, such as 50 ml of Fire essence, or of any fluid in a tag. Taken first from the granting item's own store, if it has one, then from containers in the inventory (essence jars, portable tanks); a machine takes from its tanks | The item's own store is predicted, like `item_charge`; containers are server only, like `item` |

- **Each kind of magic has its own limit** (a proposal; see [Open Questions](#open-questions)):
  - **Spells a player casts themself** (from scrolls, gear, a modded class) cost `mana`, a regenerating pool.
  - **Wands** are limited by their cooldown once built, not by a per-cast cost ([Wands and Spell Cards](#wands-and-spell-cards)).
  - **Machines** (turrets, [Spell Engines](Magic%20Branch.md#spell-engines), wards) pay essence from their tanks through `fluid` costs, so automated magic runs on pipe logistics.
- **The cost belongs to the spell, not the caster.** A spell that spends essence when a machine runs it spends the same essence when a player casts it, so the player needs that essence on hand, in containers they carry. Casting a machine's spell by hand never skips its cost.
- **Essence is a fluid, not a stat.** There are many essences ([Magic Branch](Magic%20Branch.md#essences)), and players hold fluids only in containers ([Inventories](../Types%20of%20Things/Inventories.md)). A `fluid` cost names the essence it burns; a spell that needs two essences has two costs.
- **When it's paid:** at activation (default), when the payload goes, or each period for toggles and channels.
- **Can't pay:** the ability doesn't start, or a toggle turns off. Never a partial effect.
- **Health as a cost** is a `pool` cost on health. It can't take the user below 1 unless the ability says so.

## Deliveries

A delivery takes a payload from the user (or from where another delivery landed) to the things it affects. Deliveries nest: each can name a `then` delivery that starts where it ends, so a thrown potion is a projectile *then* a sphere, and a cluster spell is a projectile *then* several projectiles.

| Delivery | Shape and behavior | Clock |
| --- | --- | --- |
| `self` | The user only | User's |
| `shape` | An instant shape at a point: sphere, cone, box, cylinder, ring (inner and outer radius) | User's |
| `sweep` | A shape that moves through the active phase, such as an arc around the user. Each thing is hit at most once per use | User's |
| `ray` | Hitscan along the look, up to a range; stops at the first block, or pierces a number of entities | User's |
| `projectile` | A world thing: linear, ballistic (gravity) or homing; speed, size, lifetime, pierce count, bounce. Runs its payload on impact or at end of life | World frames |
| `zone` | A world thing that stays: a shape that applies its payload every period for a lifetime, and optionally follows its owner. Fire on the ground, a poison cloud, a ward | World frames, or world ticks for long-lived ones |
| `attached` | A shape fixed to the user during a forced move, such as a dash that hits what it passes through | User's |

- **Clocks follow [Command Frames](../Simulation/Command%20Frames.md#clocks):** what the user does runs in command frames; what they leave in the world (projectiles, zones) is a world thing that runs in world frames, so it hangs when the world is frozen.
- **Shapes and sizes are fixed point:** lengths in 1/65536 m, angles in 16-bit binary angles, as everywhere in the simulation.
- **Origin and aim:** a delivery starts from the user's eyes, feet, hand or a named attachment point, aimed by the look or at a target entity or block. A `then` delivery starts at the impact point and can aim along the surface normal or the incoming direction.
- **Line of sight:** shapes and rays check blocks between the origin and each target. Blocks are checked as they are now, per [Lag Compensation](../Simulation/Command%20Frames.md#lag-compensation).
- **Max targets:** any area delivery can cap how many it affects, nearest first, ties broken by entity id.
- **Hits on blocks:** deliveries report the blocks they touch as well as entities, so a fireball can ignite where it lands and a dig spell can break what its ray reaches.

## Targets and Filters

A target is an **entity**, a **block position**, or a plain **position**. A filter says which ones a payload affects.

- **Relationships:** `self`, `ally`, `foe`, `neutral`, `any`, `owner`, `my_summons`. Who is an ally or a foe comes from teams, parties and server rules, never from the ability.
- **States:** alive, dead (for a revive), on the ground, in the air.
- **Kinds:** players, creatures, machines, blocks with a tag, items on the ground.
- **Expressions:** anything else, through `requires` ([Expressions](#expressions)).
- **Per effect, not only per delivery:** each effect can say whom it lands on: the target, the user, or the user's summons. One swing can damage the foe and heal the user.

**Machines are targets.** A repair beam, an overcharge spell or a wrench ability can target a machine entity or block, which is how abilities touch the factory.

## Resolution

Resolution decides, per target, whether the payload lands and how well. It is a registry, so the base game and an RPG mod can resolve hits differently without changing any delivery or effect.

| Resolution | Rule | Used for |
| --- | --- | --- |
| `always` | Always hits | Buffs, heals, utility spells, thrown potions |
| `attack_roll` | A d20 roll plus the user's attack bonus against the target's armor class; a natural 20 is a critical, a natural 1 always misses | 5e-style weapon attacks and spell attacks |
| `saving_throw` | The *target* rolls a d20 plus a save bonus against the user's DC; success can halve or cancel each effect | Area spells, poisons, control effects |
| `chance` | A flat percentage, after the user's accuracy and the target's evasion | Simple mods, proc effects |

- **Advantage and disadvantage** are modifiers on a roll: roll twice and keep the higher or lower. Several sources don't stack, as in 5e.
- **Each effect says what it does on a miss or a successful save:** nothing (default), half (damage on a save), or something else entirely.
- **The rolls are deterministic:** each roll seeds a `SplittableRandom` from the user, the frame, and a salt from the ability use, the target's id and the roll's index ([Randomness](#randomness)).
- **The base game rolls.** Weapons use `attack_roll` and area spells `saving_throw`, with dice for damage. The [Averages](#averages) game rule replaces every roll with its expected result, for players or PvP servers who don't want luck.

## Effects

An effect is applied to one target by one resolved hit.

| Field | Meaning |
| --- | --- |
| `type` | The effect type, from the registry |
| `on` | `target` (default), `user`, `user_summons` |
| `amount` | A number or an expression (damage dice, a heal, a modifier's size) |
| `duration` | Frames, or `instant`, or `while_active` (lasts as long as the toggle or passive that applies it) |
| `delay`, `period` | Wait before the first application; repeat every period for the duration (damage over time, regeneration) |
| `chance` | Chance to apply at all, after resolution |
| `requires` | An expression the target must pass |
| `stacking` | How it combines with the same effect already there ([Stacking](#stacking)) |
| `cancel_on` | Events that end it early: damaged, healed, moved, attacked, hit |
| `scale_with` | Which of the user's outgoing scales and the target's resistances apply |

### Effect types in the base game

| Effect type | Does |
| --- | --- |
| `damage` | Takes health, with a damage type ([Damage](#damage)) |
| `heal` | Restores a pool (health by default), up to its maximum |
| `modify` | Adds a modifier to a stat for a duration ([Modifiers](#modifiers)). This is every buff and debuff. |
| `status` | Applies a status with a magnitude ([Status Effects](#status-effects)) |
| `impulse` | Knockback, knockup, pull: a velocity change, scaled by the target's resistance to it |
| `forced_move` | Moves the target along a path: dash, leap, teleport, pull to a point (`forced_move` in [Effect types](#effect-types-in-the-base-game)) |
| `spawn` | Creates a world thing: a summon, a turret, a decoy |
| `grant_ability`, `revoke_ability` | Gives or takes an ability, for its duration |
| `block` | Edits blocks: break with an action and tier, place, ignite, freeze, transform. Uses the same action and tier rules as [Tools](../Types%20of%20Things/Tools.md#actions-and-tiers) |
| `cleanse` | Removes effects by tag: cure poison, dispel buffs |
| `trigger` | Starts another ability from this point, as this user (chains, combos, on-hit procs) |
| `cosmetic` | Presentation only: particles, sound, a floater. Never simulated ([Presentation](#presentation)) |

Mods add effect types with code ([What Mods Can Add](#what-mods-can-add)).

# Users

The **user** of an ability is whatever entity runs it. Every kind of user runs the same definitions through the same systems. Only what drives the ability and which clock it runs on differ:

| User | Driven by | Clock | Predicted |
| --- | --- | --- | --- |
| Player | Inputs: ability buttons and the look ([Inputs](#inputs)) | Command frames | By that player's own client |
| Creature, NPC, enemy | AI, which picks an ability and an aim each frame | World frames | No; drawn interpolated |
| Machine (turret, [Spell Engine](Magic%20Branch.md#spell-engines), ward) | Its own logic and the [machine network](../Simulation/Factory%20Network.md): a signal, a timer, a target in range | World ticks | No |

- **One way in:** input and AI both produce the same *intent*: start this granted ability, aimed here, holding or released. The ability system reads intents, so it never knows whether a person or an AI is behind one.
- **Same requirements, same costs:** a creature needs line of sight and pays its cooldowns like a player. A machine pays costs from its own buffers: charge from the power network through `item_charge`, essence from its tanks through `fluid`.
- **Creatures get abilities the same ways** ([Granting Abilities](#granting-abilities)): from their kind, from what they hold or wear, from effects. A creature that picks up a sword can swing it.
- **Stats on any user:** creatures and machines have the same stat component as players. A machine has only the stats it needs, such as `health` if it can be damaged at all ([Game Rules](#game-rules)).
- **AI chooses, abilities decide:** how an AI picks between its abilities is the AI's concern, not this note's. Abilities expose what an AI needs to choose: tags, range, cost, cooldown state, and the expected damage from [Combat Numbers](#combat-numbers).

# Stats

A **stat** is any number an entity has that effects can change. Stats are a registry, so a mod adds `myrpg:sanity` as easily as the base game adds health.

| Field | Meaning |
| --- | --- |
| `kind` | `value` (a plain number: speed, armor class), `pool` (a current amount with a maximum: health, mana) or `flag` (a count read as on or off: can fly, is invisible) |
| `base` | The default, a number or an expression of other stats |
| `min`, `max` | Clamps on the final value |
| `display` | Name, icon, format, and whether it's shown on the character screen |

- **Values are fixed point,** in whole units for counts (health points, armor class) and 1/65536 for fractions (a speed multiplier). The stat declares which.
- **Derived stats** have a `base` expression, such as armor class `10 + dex_mod + armor_bonus`. They are recomputed when a stat they read changes, never stored. The loader rejects cycles.
- **Stats live on entities** as one simulated component: the base values that aren't derived, plus the list of active modifiers. Final values are computed from them, so a rollback restores everything by restoring that component.

## Stats the base game registers

| Stat                                                                                            | Kind  | Notes                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `health`                                                                                        | pool  | Survival only; creative and spectator take no damage ([Command Frames](../Simulation/Command%20Frames.md#movement)). 30 for a player ([Combat Numbers](#combat-numbers))                        |
| `move_speed`, `jump_height`, `fly_speed`, `swim_speed`                                          | value | Multipliers on [Movement](../Simulation/Command%20Frames.md#movement)'s numbers                                                                                            |
| `mining_speed`, `reach`                                                                         | value | Kept apart from combat stats, per [Tools](../Types%20of%20Things/Tools.md#principles) principle 7                                                                          |
| `armor_class`                                                                                   | value | Derived from worn armor and dexterity ([Armor](#armor))                                                                                                                    |
| `resist.<damage type>`                                                                          | value | One per registered damage type ([Damage](#damage))                                                                                                                         |
| `regeneration`                                                                                  | value | Health per period                                                                                                                                                          |
| `mana`                                                                                          | pool  | 20 for a player. Pays for spells a player casts themself ([Costs](#costs)); wands don't use it                                                                             |
| `mana_regeneration`                                                                             | value | Mana per period                                                                                                                                                            |
| `ability_scores`: `strength`, `dexterity`, `constitution`, `intelligence`, `wisdom`, `charisma` | value | See below                                                                                                                                                                  |

## 5e-Style Stats

The base game registers the six ability scores and their modifiers so RPG mods share them instead of each adding their own. The base game uses some of them, lightly.

- **Every score starts at 10,** so every modifier (`floor((score - 10) / 2)`) starts at 0. Base-game formulas read the modifiers where they fit, so when anything raises a score, the base game responds sensibly without the mod touching base formulas.
- **Read by the base game:**
  - **Constitution:** `health` ([Base Numbers](#base-numbers)).
  - **Dexterity:** armor class, up to the armor's cap ([Armor](#armor)), and dexterity saves.
  - **Strength:** melee attack and damage, and wearing heavy armor without slowing.
  - **Charisma:** conversations with NPCs, if the base game has them.
  - **Intelligence and wisdom:** no planned use yet. They're registered anyway, for mods and for later base-game uses such as a casting score.
- **Proficiency** is a registered value stat, +2 in the base game, where every player is proficient with every base-game weapon. A mod with classes or levels can raise it or narrow who is proficient. Attack rolls and saving throws add it when the user is proficient, which is a tag on the user (`proficient:#lotomation:martial_weapons`, `proficient:save.dexterity`).
- **Saves and DCs:** `save.<score>` is derived as the score's modifier plus proficiency when proficient. An ability's DC defaults to `8 + proficiency + <casting score modifier>`, and the ability can override it.
- **Bounded accuracy** follows from the small modifiers: a +3 sword against a +0 one shifts hits by 15%, never more.
- **Damage dice** are written as expressions: `1d8 + str_mod`. Dice roll from the seeded generator ([Randomness](#randomness)). The [Averages](#averages) rule makes them their average.
- **Conditions** are statuses ([Status Effects](#status-effects)), named as in 5e where one fits.
- **RPG mods go further:** classes, levels, feats and point-buy can live entirely in a mod's own data and code, since the stats, rolls and conditions are already shared.

## Modifiers

A modifier is a change to one stat from one source.

| Operation | Applies | Example |
| --- | --- | --- |
| `add` | Adds to the base | +2 armor class from a shield |
| `add_percent` | Adds to a summed percentage, applied once | +10% and +15% move speed make +25% |
| `multiply` | Multiplies the result, each separately | x0.5 damage taken while warded |
| `set_min`, `set_max` | Clamps the result | A slow that caps speed at 2 m/s |
| `override` | Replaces the result; the highest priority wins | A shapeshift's fixed armor class |

- **Fixed order:** `(base + sum of add) * (1 + sum of add_percent) * product of multiply`, then the clamps, then overrides. Within each step, modifiers are applied in a stable order: source entity id, then ability id, then the frame applied. Rounding is explicit and toward negative infinity, as in the rest of the simulation.
- **Sources** are recorded with each modifier (the ability, item, status or zone that applied it), for stacking, cleansing and the tooltip that says why a stat is what it is.

## Ability Facets

An ability's own numbers are stats too: `range`, `radius`, `arc`, `windup`, `recovery`, `cooldown`, `cost`, `charges`, `amount` (outgoing magnitude), `accuracy`. Each ability reads them through the user's modifiers, filtered by tag:

- A ring of `+20% range` on `#lotomation:spell` abilities.
- A haste potion's `-25% cooldown` on every ability.
- A module that adds `+1 charges` to `#lotomation:gun` abilities.

This one mechanism covers enchantments, [modules and infusions](../Types%20of%20Things/Tools.md#upgrades), gun attachments and spell foci. Each facet has a floor (cooldown can't go below a frame, range below zero) and an ability can mark facets it ignores, so a range buff can't stretch a melee swing.

## Stacking

When an effect lands on a target that already has the same effect, its `stacking` decides what happens:

| Rule | Result |
| --- | --- |
| `stack` | Both apply |
| `stack_to` | Both apply, up to a count; beyond that, ignore the new one (or refresh, with `refresh_at_cap`) |
| `ignore` | Keep the old one |
| `replace` | The new one replaces the old |
| `refresh` | Keep the old one's magnitude, take the new one's end frame |
| `extend` | Add the new duration to the old one's end frame, up to a cap |
| `strongest` | Keep whichever has the larger magnitude; with `suppress`, keep both but only the strongest applies, so a weaker one takes over when the stronger one ends |

- **"Same effect"** means the same stacking key: the ability and effect index by default, or a key the data names, so two different poisons can share one key and not stack with each other.
- **Per source or shared:** each user's copy stacks separately (two players' bleeds both tick) or all users share one (only one "marked" debuff, whoever applied it).

# Status Effects

A **status** is a registered named condition with a **magnitude**. Like stats, statuses are a registry.

- **Magnitude against protection:** a status is in force while its total magnitude is above the target's protection against it. A magnitude-2 stun on a target with protection 1 stuns it; protection 2 doesn't. Protection is a stat (`protect.<status>`), raised by gear, abilities and statuses of its own. This lets a boss shrug off one stun but not three, without special code.
- **Resistance shortens duration:** `resist.<status>` scales the duration of new applications.
- **What a status does** is data: which inputs it blocks (move, look, act, abilities with a tag), which toggles it drops, the modifiers it applies while in force, and the events that end it early.
- **Statuses run on the clock of the entity they're on:** a player's in command frames, so a burning player keeps burning in a frozen world; a world thing's in world frames, so a frozen monster's poison waits with it ([Frozen](../Simulation/Command%20Frames.md#frozen)).

## Statuses the base game registers

Names follow 5e conditions where one fits, so RPG mods line up with them.

| Status | Effect while in force | Ends early on |
| --- | --- | --- |
| `stunned` | No abilities; toggles drop; slow movement | |
| `paralyzed` | No movement, no abilities; toggles drop | |
| `asleep` | As `paralyzed` | Damage, impulse, being healed |
| `restrained` | No movement; abilities still work | |
| `slowed` | A movement-speed modifier by magnitude | |
| `frightened` | Can't use `harmful` abilities on the source; can't move toward it | Taking damage from the source |
| `charmed` | Treats the source as an ally; may attack its own allies (AI) | Taking damage from the charmer |
| `taunted` | Must target the source with targeted abilities (AI) | |
| `prone` | Slow movement; standing up takes a short ability | Standing up |
| `blinded` | Can't target beyond touch range; vision dims | |
| `invisible` | Can't be targeted by others beyond a short range; AI ignores it | Using a `harmful` ability |
| `burning`, `poisoned`, `bleeding` | Damage over time; `poisoned` also gives disadvantage | Cleanse, water for `burning` |
| `flying` | A flag that allows flight movement | |
| `phased` | Can't affect or be affected by others | |

- **Impulses are not statuses.** Knockback and knockup are velocity changes ([Effect types](#effect-types-in-the-base-game)). Landing from a strong one can apply `prone`, as the effect says.
- **Effects on players and in PvP** may be weaker or shorter than on creatures, by a server rule on statuses tagged `#lotomation:control`.

# Damage

Damage types are a registry, as [Tools](../Types%20of%20Things/Tools.md#damage-types-follow-the-eras-hazards) decides, with the same table: slashing, piercing, blunt, heat, cold, shock, corrosive, radiation and null. Each names the material property that resists it, which is how armor made of a material gets its resistances.

- **Tags group damage types:** `#lotomation:physical` (slashing, piercing, blunt), `#lotomation:elemental`, `#lotomation:hazard`. A resistance or vulnerability can name a tag, so a "physical resistance" ring covers a modded `myguns:ballistic` that is tagged physical, with no change to the ring.
- **The base rule is 5e's:** resistance halves, vulnerability doubles, immunity zeroes. Resistance and vulnerability from several sources don't stack with themselves, and one of each cancels out. This is the `damage_rule` the base game sets.
- **A mod can change the rule** to percentage resistances (`resist.heat` 35%) by registering another `damage_rule` and setting it in a pack. Both rules read the same `resist.<type>` stats, so content written for one works under the other.
- **Order for one hit:** amount (dice or fixed), times the user's outgoing scale for the type, then the target's damage rule, then absorb pools (shields), then health. Each step rounds down, and nothing goes below 0. There is no flat per-hit reduction in the base rule: armor protects by changing stats ([Armor](#armor)). A mod's damage rule can add one.
- **The world uses the same damage:** lava is heat, an acid spill corrosive, a reactor radiation, all through the same rule, so a heat suit protects in a fight and in a hot depth band alike ([Tools](../Types%20of%20Things/Tools.md#armor-is-also-protection-from-the-world)).

# Equipment

**Equipment is the main source of stats, modifiers and abilities.** Equipping an item grants what it says while it's worn.

- **Slots are a registry.** The base game registers a few (head, body, legs, feet, hands, main hand, off hand) and mods add more (rings, amulets, back, a second weapon set). Which inventory screen shows them is [Inventories](../Types%20of%20Things/Inventories.md#open-questions)'s question.
- **An equipped item grants:**
  - **Passive modifiers:** armor class from a plate, `resist.heat` from a heat-resistant lining.
  - **Abilities:** the swing a sword gives, the shot a gun gives, the spell sequence a wand gives.
  - **Proficiency requirements:** an item can require a proficiency tag for its full effect, as in 5e. Without it, a weapon still works, with no proficiency bonus.
- **Stats come from materials:** per [Tools](../Types%20of%20Things/Tools.md#properties), a weapon or armor part's numbers are derived from its material's properties (hardness, toughness, weight, conductivity), so modded materials get sensible equipment for free. The derivation writes into the item's components, and the equipped item's modifiers read them.
- **Items in hand count as equipped** in the main or off hand, so holding a sword is what grants its swing. The hotbar selects what's in the main hand.
- **Set bonuses** are passive abilities granted while a count of items with a tag is equipped.
- **Nothing breaks.** Equipment never breaks, per the [Design Pillars](../Design%20Pillars.md). Charge and wear slow it down, never remove it.

## Armor

**Armor protects by changing stats, as in 5e.** It makes hits miss more often (armor class) and makes the hits that land hurt less only through resistances. There is no separate damage-reduction number.

- **Armor class** is derived: `armor_base + min(dex_mod, armor_dex_cap) + bonuses`. `armor_base` and `armor_dex_cap` are stats of their own, 10 and no cap when unarmored. Body armor sets them with an `override` modifier, so the best body armor worn is the one that counts, and shields, rings and spells add `bonuses` on top.
- **Categories come from the body piece's weight**, which comes from its material ([Tools](../Types%20of%20Things/Tools.md#properties)). The material's toughness picks the value within the category's range:

| Category | `armor_base` | `armor_dex_cap` | Trade-off |
| --- | --- | --- | --- |
| Unarmored | 10 | none | |
| Light | 11–12 | none | |
| Medium | 13–15 | +2 | |
| Heavy | 16–18 | +0 | `move_speed` −10% unless strength is 13 or more, so heavy armor slows a base-game player whose strength is the default 10 |
| Shield (off hand) | +2 bonus | | Takes the off hand |

- **Other pieces** (head, hands, legs, feet) add at most +1 each, and +2 in total from all of them, so a full set never beats the categories by much.
- **Linings give resistances:** each gives `resist` against one damage type or tag, which halves that damage under the base rule. A heat-suit lining resists heat; a lead lining resists radiation. This is where most of the world-hazard protection comes from ([Damage](#damage)).
- **Statuses read the same stats:** protection against a status (`protect.<status>`) is a stat too, so a helmet can carry `protect.stunned +1`.

## Granting Abilities

Abilities reach an entity from:

| Source | Example | Lasts |
| --- | --- | --- |
| An equipped or held item | A sword's swing, a wand's spells, a gun's shot and reload | While equipped |
| A consumable item | Drinking a potion, throwing a bottle | One use (`use_item` or `self` cost) |
| The entity's kind | A creature's bite, a player's unarmed punch | Always |
| An effect | `grant_ability` from a potion or an aura | The effect's duration |
| Progression | Mods' classes and levels; possibly badges or Mastery perks | Permanent, saved |

The hotbar and ability buttons point at granted abilities the way the hotbar points at inventory entries ([Inventories](../Types%20of%20Things/Inventories.md)): they don't own them.

# Combat Numbers

Starting points to tune by feel. **What matters is the ratios between them, not their size:** how many hits a fight takes, and how much one piece of gear changes that. The sizes are kept small, near a 5e character of levels 3 to 5, so the d20 math, the halving rule and bounded accuracy all work as they do there.

## Targets

| Ratio | Target |
| --- | --- |
| Hits to defeat an ordinary creature | 2–3 landed hits |
| Hits a player takes from an even foe before going down | 8–9 landed hits, about 15–20 s of being attacked by one foe |
| Chance to hit an even foe | 60–70% |
| Chance an even foe hits a player in medium armor | 45–55% |
| Change from one piece of gear | At most 10–15% to a player's damage per second or effective health |

## Base Numbers

| Number | Value |
| --- | --- |
| Player `health` | 30, plus `con_mod` x 4 (so 30 in the base game) |
| Player `mana` | 20 |
| Mana regeneration | 1 a second, after 3 s without spending mana |
| Spell costs | A single-target spell about 2–3 mana, a 3d6 area spell about 5, so a full pool is about four area spells, then a wait |
| Player attack bonus | +2 proficiency + the weapon's ability modifier (+0 by default) + the weapon's bonus |
| Swing rate | About one attack a second for a one-handed weapon: windup, active and recovery add up to 0.8–1.2 s |
| Weapon damage | Dagger 1d4, sword or mace 1d8, spear 1d6 with reach, two-handed 2d6 or 1d12 (slower), bow 1d8 |
| Ordinary creature | 8–15 health, armor class 11–13, +3 to hit, 1d6 damage |
| Tough creature | 30–60 health, armor class 14–16, +5 to hit, 2d6 damage |
| Boss | 150+ health, armor class 16–18, several abilities |
| Area spell | 3d6 in a 4 m sphere, saving throw for half (a dexterity save against DC 10 in the base game: 8 + 2 proficiency) |
| Healing potion | 2d4 + 2 |
| Burning | 1 heat a second for 4 s, refreshed by more fire, ended by water |
| Falling | 1d6 blunt for every 3 m past the first 4 m |
| Lava | 2d6 heat a second while in it, then `burning` |
| Regeneration | 1 health every 2 s, after 6 s without taking damage |

With these, a player with a sword (+2 against armor class 12, 55% to hit, 4.5 average) defeats an ordinary creature (12 health) in about five swings, five seconds. An ordinary creature (+3 against a player's 14 in medium armor, 50% to hit, 3.5 average) takes about 17 swings to defeat a player at 30 health.

## Effective Health and Damage

Every stat change can be measured with two numbers:

- **Effective health** = `health / (hit chance against you x damage taken per hit)`
- **Damage per second** = `hit chance x average damage x attacks a second`

The budget in [Targets](#targets) is a limit on how far one item moves either of them. Some consequences:

- **+1 armor class or +1 to hit is 5% of hit chance,** worth more the closer the chance is to the 5% floor. Against a foe who hits 50% of the time, +1 armor class is about 11% more effective health. That's why total armor class stays near 20 at most in the base game.
- **Resistance doubles effective health against one type,** far more than any other single change. So resistances come from linings and specialized gear for one type or tag, never "resist everything".
- **Percentages multiply, flat bonuses add.** +1 damage is 22% on a 1d8 weapon and 10% on a 3d6 area spell. The base game uses flat bonuses for weapons and dice for spells, so neither gets out of hand.

## Progression

- **Base health doesn't grow with eras.** There are no levels in the base game, and gear doesn't grow with factory output ([Tools](../Types%20of%20Things/Tools.md#weapons-are-separate-items)). A mod with levels adds health per level, as 5e does.
- **Gear grows in small steps:** across all the eras, weapons and armor gain at most +3 to hit, damage or armor class, like 5e's +1, +2 and +3 items, and a die step or two (1d8 to 1d10).
- **New eras bring new damage types and resistances** more than bigger numbers. A late weapon is better because it deals a type the foe doesn't resist, not because its numbers are ten times larger.
- **With the averages rule** ([Averages](#averages)), every hit deals its expected damage, so the targets above hold without retuning.

## Stored and Shown

Health, mana and damage are stored in fixed point, with `Fixed.ONE` as one point, so regeneration of a point every 2 s or damage over time at 62.5 frames a second doesn't round away. The interface shows whole points, rounded down, and never shows a living entity at 0.

# Tags and Categories

Every ability, effect, status and damage type can carry tags, read by filters, modifiers, server rules and the UI.

| Tag | Meaning |
| --- | --- |
| `#lotomation:harmful` | Can hurt or hinder others. Read by [Game Rules](#game-rules): friendly fire, PvP, protected areas and world edits |
| `#lotomation:utility` | Peaceful use: dig, place, move, light. Never blocked by PvP rules |
| `#lotomation:melee`, `ranged`, `spell`, `gun`, `thrown`, `movement` | Kinds, for facet modifiers and proficiencies |
| `#lotomation:control` | Statuses that take control away, for diminishing PvP rules |
| `#lotomation:world_edit` | Changes blocks; checked against claims, protected areas and, when also harmful, [Harmful World Edits](#harmful-world-edits) |

This is how [Tools](../Types%20of%20Things/Tools.md#wands-bridge-tools-and-combat)' "spell cards have categories" works: a card's category becomes its ability's tags.

# Game Rules

World settings an operator can change, read by resolution and by the apply-effects step. Abilities never check them themselves.

## Friendly Fire

`friendly_fire`, **off by default.**

- **Off:** `harmful` effects don't land on the user's allies: teammates, party members, their summons and pets. Area spells and sweeps pass over them as if they weren't there. Beneficial effects (heals, buffs) land on allies either way.
- **On:** `harmful` effects land on anyone the delivery reaches, as in 5e.
- **The user itself** is never hit by its own `harmful` area effects unless the ability says so (`hits_user: true`, for a blast that pushes the user too). This doesn't depend on the rule.
- **Creatures** follow their faction, not this rule: a creature's area attack doesn't hurt its own kind unless its ability says so, and a `charmed` creature's allies change with the charm.
- **PvP** is a separate rule: whether `harmful` abilities may affect other players at all, who aren't allies.

## Averages

`use_averages` is off by default. When on, nothing is left to luck:

- **An attack roll always lands,** for its average damage times the hit chance it would have had, criticals included. A sword with 55% to hit and 4.5 average deals about 2.5 a swing.
- **A saving throw** deals the average damage, scaled between the full and the on-save amount by the chance to save.
- **All-or-nothing effects** (a stun on a failed save, a status on a hit) land when their chance is at least 50%.
- **Damage over time matches rolling,** so the [Combat Numbers](#combat-numbers) targets hold either way. Only the spread goes away.
- **PvP servers** are the expected users, as [Tools](../Types%20of%20Things/Tools.md#randomness) suggests.

## Harmful World Edits

`harmful_world_edits` decides what `harmful` abilities may do to blocks: the block damage of a blast, a fireball's ignite, a corrosive spill.

| Level | Harmful abilities can |
| --- | --- |
| `none` | Edit no blocks. Explosions and fire hurt entities only |
| `blocks` (**default**) | Break and ignite ordinary blocks: terrain and building blocks. Not machines, not anything that holds items or fluids (chests, tanks, pipes with contents), and not blocks tagged `#lotomation:protected_from_harm` |
| `all` | Edit any block |

- **What counts as important is decided by the block, not the ability.** A block with a machine or an inventory component is protected under `blocks` automatically, so a mod's machines and storage are covered without tagging them. Other blocks opt in with the tag, which mods can add to their own important blocks.
- **Utility edits aren't affected:** a dig spell or a placing wand is the player's own building, governed by the same permissions as breaking and placing by hand, whatever this rule says.
- **Claims and protected areas apply on top:** a claim that forbids edits forbids harmful ones at every level. On servers, a permission plugin that protects owned areas is what stops a player blasting someone else's machines under `all`.
- **Creatures and machines** follow the same rule, so a creature's blast obeys `blocks` like a player's.
- **Blocks a harmful ability breaks drop their items** as if broken by hand, so the rule never destroys a player's stuff, only moves it ([Design Pillars](../Design%20Pillars.md)). This includes machines under `all`: a machine a blast breaks drops itself and its contents as items, and the fluid in its tanks is lost, the same as breaking it by hand ([Inventories](../Types%20of%20Things/Inventories.md)).

## Fire

An ability's `block` ignite only places fire, and `harmful_world_edits` decides whether it may. From then on the fire is world simulation, not part of the ability: whether it spreads, and whether burning destroys the blocks it's on, are separate game rules of the world's own, the same for fire from an ability, lava or lightning.


# Wands and Spell Cards

Noita-style wands ([Spell Engines](Magic%20Branch.md#spell-engines)) fit the system directly: **spell cards compile into an ability.**

| Card kind | Becomes |
| --- | --- |
| Projectile cards (bolt, orb, beam) | Deliveries (`projectile`, `ray`) |
| Effect cards (Heat, Freeze, Compress, Grow, Transmute, Push) | Effects (`damage` heat, `status` slowed and `block` freeze, `impulse`, `block` transform) |
| Multicast | Several deliveries in the same frame |
| Repeat | The same delivery several times over the active phase |
| Spread | Angle offsets on the delivery's aim |
| Delay | A `delay` in frames before the delivery starts |
| Trigger | The next card becomes the `then` of the one before it |

- **Compiled when the wand is edited,** on the server, and stored in the wand's components. Casting runs the compiled ability like any other, so wands cost nothing extra to simulate or predict.
- **No cost per cast:** once built, a wand is limited by its cooldown, not by a resource. Cooldowns are fully predicted, so a wand needs no inventory reads while casting. If wands turn out too cheap to use, cards can add `fluid` or `mana` costs.
- **Cooldown comes from the cards,** so a bigger combo recharges more slowly. Cast delay is the recovery phase. Card weights and the rest of the numbers belong to the wand design.
- **The caps are the frame's:** capacity, from the frame material's essence capacity ([Tools](../Types%20of%20Things/Tools.md#properties)), limits the cards it holds. Combat cards are capped harder than utility cards, so clever combos can be broken for digging and not for fighting ([Tools](../Types%20of%20Things/Tools.md#wands-bridge-tools-and-combat)).
- **Wands don't wear,** unlike other tools.
- **Essence is spent making them:** frames and cards are crafted from essence, so the factory pays for magic up front rather than per cast.
- **Spell Engine machines** run the same compiled ability with the machine as the user, on world ticks.

# Examples

| Ability | Put together as |
| --- | --- |
| Sword swing | `press`; windup, active, recovery; `sweep` with an arc in front, hit once each; `attack_roll`; `damage` slashing `1d8 + str_mod` |
| Thrown potion | `press`, `self` cost; `projectile` ballistic, then `shape` sphere 3 m; `always`; the potion's effects on everything in it |
| Drinking a potion | `use_item`; `self`; the potion's effects, such as `modify` mining speed +50% for 3 minutes |
| Fireball | `press`, `pool` cost of 5 `mana`; `projectile` linear, then `shape` sphere 4 m; `saving_throw` dexterity, half on success; `damage` heat `3d6`, `block` ignite on the sphere's surface |
| Dash attack | `press`, cooldown; `forced_move` 6 m over 8 frames, with `attached` box; hit once each; `damage` blunt and `impulse` |
| Fire turret | A machine user; `fluid` cost of Fire essence from its tanks; `projectile` at the nearest foe in range; `damage` heat |
| Rifle | `hold` at a fire rate, `charges` as the magazine, a reload ability; `ray` 80 m; `attack_roll`; `damage` piercing |
| Heat aura | `toggle`, `pool` cost of `mana` each period; `zone` sphere that follows the user; foes in it get `damage` heat each period |
| Plate armor | Not an ability: equipment with passive modifiers to armor class and resistances |

The thrown potion as a data file, `data/abilities/throw_potion.kvt`:

```
{
  activation: "press",
  tags: [T; "lotomation:thrown"],
  costs: [N; {type: "self", count: 1}],
  timeline: {windup: 0.2, recovery: 0.3},
  deliveries: [N; {
    type: "projectile",
    phase: "windup_end",
    motion: "ballistic",
    speed: 14.0,
    lifetime: 5.0,
    then: {
      type: "shape",
      shape: {kind: "sphere", radius: 3.0},
      affects: "any",
      effects: "item.potion_effects"
    }
  }]
}
```

`effects: "item.potion_effects"` reads the effect list from the potion item being thrown, so one ability serves every potion. A potion's own data (`data/items/swiftness_potion.kvt`) holds its effects and grants both `lotomation:drink_potion` and `lotomation:throw_potion`.

The dash attack, `data/abilities/dash_strike.kvt`:

```
{
  activation: "press",
  tags: [T; "lotomation:movement", "lotomation:melee", "lotomation:harmful"],
  timeline: {windup: 0.05, active: 0.13, recovery: 0.2},
  cooldown: 4.0,
  deliveries: [N; {
    type: "forced_move",
    phase: "active",
    path: {kind: "line", length: 6.0, follow_look: false},
    stop_at_blocks: true,
    attached: {
      shape: {kind: "box", size: [D; 1.2, 2.0, 1.2]},
      hit_once: true,
      affects: "foe",
      resolve: "attack_roll",
      effects: [N;
        {type: "damage", damage_type: "lotomation:blunt", amount: "1d6 + str_mod"},
        {type: "impulse", direction: "away", amount: 6.0}
      ]
    }
  }]
}
```

Plain numbers are seconds and meters in files, converted once at load. The engine only sees frames and fixed point.

# Simulation

## Components

All simulated, all immutable records, per [Command Frames](../Simulation/Command%20Frames.md#simulated-state):

| Component | Holds |
| --- | --- |
| `Abilities` | Granted abilities with their sources, cooldown end frames, charges, toggles that are on |
| `AbilityUse` | The running ability: id, phase, the frame it started, charge level, the targets already hit, the buffered press |
| `Stats` | Base values that aren't derived, pool currents |
| `Modifiers` | Active modifiers with source, end frame and stacking key |
| `Statuses` | Active statuses with magnitude, source and end frame |
| `Projectile`, `Zone` | On world things: owner, the ability and delivery they belong to, motion, end frame, things already hit |

Definitions are not state: an ability's data is in a frozen registry, and components refer to it by numeric id. A reload that changes an ability takes effect at the next use ([Reloading](../User%20Data/Mods.md#reloading)).

## Order Within a Frame

This extends [Order Within a Frame](../Simulation/Command%20Frames.md#order-within-a-frame):

1. **Abilities** (player systems, after input): start, advance phases, gather what deliveries in the user's clock hit, resolve hits, and **emit effects as commands**. Nothing is changed yet.
2. **Movement**, which reads forced moves and movement scales from step 1.
3. **Apply effects**, in a stable order (target id, then source id, then effect index): stacking, modifiers, statuses, damage, then spawns and block edits. Two effects in the same frame always apply the same way whatever order the systems found them in.
4. **World frames:** projectiles and zones move and hit, and the same resolve-then-apply happens inside each world frame. Statuses and modifiers on world things tick.
5. **Expiry:** effects whose end frame has passed are removed, on each entity's own clock.

Because effects are commands applied in one place, a mod's effect type can't change state in the middle of another system's step.

## Randomness

Every roll uses a `SplittableRandom` seeded from the user's entity, the frame, and a salt made from the ability use, the target's id and the roll's index in that hit. The same hit rolls the same on the client and the server, and the result doesn't depend on which target was processed first. There is no shared generator to roll back.

## Expressions

Requirements, amounts, durations, formulas for derived stats and filters are written as small expressions in strings: `1d8 + str_mod`, `user.health < user.health.max / 2`, `target.has_tag("lotomation:undead")`.

- **Integer and fixed point only,** with dice, comparisons, `min`, `max`, `floor` and lookups of stats, tags, item components and the ability's own facets.
- **No loops, no assignment, no side effects,** so an expression is data, not a script: it can't run forever or change anything, and a `server` mod can send expressions to clients through the rule sync ([Sides](../User%20Data/Mods.md#sides)). Anything that needs a script is an effect type in code.
- **Mods register functions** (`myrpg:spell_slots_left()`), which are code and follow the code rules below.
- **Parsed and checked at load,** into a tree the step evaluates. A function or stat the registries don't know is a load error for that ability, reported and skipped, not a crash.

# Prediction and Authority

Per [Command Frames](../Simulation/Command%20Frames.md#client-prediction), the client predicts its own player and replays on a mispredict. For abilities:

| What | Client |
| --- | --- |
| The user's own `AbilityUse`, cooldowns, charges, toggles, pool costs | **Predicted**, rolled back with the player |
| The user's own forced moves | **Predicted**, they're movement |
| Effects on the user from their own abilities (a self-buff, a self-heal) | **Predicted** |
| The user's own direct block edits (a dig spell) | **Predicted** through the block log, as [Blocks in Frames](../Simulation/Command%20Frames.md#blocks-in-frames) allows; what follows from them isn't |
| Hits on others: damage, statuses, impulses | **Shown, not simulated:** the client draws hit feedback at once as a local effect, and the server's result arrives with that entity's state |
| Projectiles and zones the user creates | **Shown, not simulated:** a local stand-in appears at once and hands over to the server's world thing when it arrives |
| Item costs, spawns, granting abilities, kills, loot | **Server only** |

- **Effect types declare their prediction class:** `predicted`, `shown`, or `server`. A modded effect type defaults to `server`, so a careless mod is slower to show, never out of sync.
- **Lag compensation:** a user-clock delivery (sweep, ray, shape) checks targets as the user saw them, rewound up to the cap; a projectile hits what is there in the world frame it reaches it. **Resolution uses the target as it is now:** positions are rewound to see whether it hit, but armor class, resistances, protection and dodges come from the current server frame. A dodge or shield already active on the server beats a rewound hit. This answers the open question in [Lag Compensation](../Simulation/Command%20Frames.md#lag-compensation).
- **Trust:** the client sends ability buttons, which ability slot is selected, and the look. Never targets, hits or amounts.

## Inputs

[Inputs](../Simulation/Command%20Frames.md#inputs) gain ability buttons: **use** (primary), **alternate use** (secondary), and a few ability keys (four to start), plus the selected hotbar slot. Hold and release come from the bitmask's runs, so `hold`, `charge` and `channel` need nothing extra. A press is "this button down this frame and not the last", which replays exactly.

## Presentation

Sounds, particles, camera shake, damage floaters and animations are **local**, never simulated. Replaying frames after a mispredict would play them twice, so each one is keyed by `(user, ability use, frame, effect index)` and plays once per key. A mispredicted swing that the server never confirms fades its effects instead of cutting them.

Looks for abilities (`looks/abilities/<id>.kvt`) are client-only, like block looks: animation, particles, sounds, icon, colors. Resource packs can restyle any ability without touching its rules.

# What Mods Can Add

Every one of these is a registry, with handles removed when a plugin unloads ([Mods](../User%20Data/Mods.md#load-phases)):

| Registry | Data or code | Side |
| --- | --- | --- |
| Abilities (`data/abilities/`) | Data | Rules: a `server` mod can add abilities made of existing parts, synced to clients |
| Stats, statuses, damage types, equipment slots, tags | Data | Rules |
| Damage rules, resolutions | Code | `both` if predicted, else `server` |
| Effect types, delivery types, activation types, cost types, target filters | Code | `both` for `predicted` and `shown` classes, `server` for `server` ones |
| Expression functions | Code | Same as the effects that use them |
| Ability looks (`looks/abilities/`) | Data | Client |

- **Code rules:** a mod's effect or delivery type is a pure step like any system: it reads state and returns commands, uses the seeded generator and fixed point, and holds no state outside components. A guard test can check mod jars for `float` and `double` in their simulation classes the same way it checks the engine's.
- **Data rules:** an ability built from existing parts is just a file, so most modded weapons and spells need no code at all.

# Changes This Needs Elsewhere

- **[Command Frames](../Simulation/Command%20Frames.md):** ability buttons in the input; the ability and apply-effects systems in the frame order; resolution against the target's current state in Lag Compensation.
- **[Tools](../Types%20of%20Things/Tools.md):** the Strike and Cast actions are abilities granted by the held item; damage types move into the registry described here; link this note from Combat and from What Mods Can Add.
- **[Inventories](../Types%20of%20Things/Inventories.md):** equipment slots, and how the hotbar selects abilities as well as items.
- **[Magic Branch](Magic%20Branch.md):** spell cards compile to abilities; potions define their effects as effect lists.
- **[Mechanics](Mechanics.md):** combat existing or not stops being a question for the system, only for content.
- **Factory-Core:** the registries, including stats and damage types (there is no separate attributes plugin), the components, the expression parser, and the ability, effect and expiry systems.

# Steps

1. **Stats, modifiers and health** on players, with `damage` and `heal`, so survival can take damage from the world (falling, lava).
2. **The ability system with `self`, `shape` and `sweep`,** predicted for the user: an unarmed punch and a sword swing.
3. **Statuses and stacking,** with `burning` and `slowed`.
4. **Projectiles and zones** as world things, once world frames exist: a thrown potion and a fireball.
5. **Equipment slots and granted abilities.**
6. **Forced movement:** the dash.
7. **Spell card compilation** for wands.
8. **Resolutions** with rolls, and the 5e stats read by base formulas.

# Open Questions

- **Tuning the combat numbers:** the starting values in [Combat Numbers](#combat-numbers) need playtesting, especially the swing rate and how long a player survives.
- **What raises the 5e stats in the base game:** whether equipment and infusions raise scores a point or two, or only mods do.
- **Costs of magic:** whether to keep the split in [Costs](#costs) (mana for a player's own spells, cooldown for wands, essence for machines and for machine spells a player casts), or have more player spells spend essence. Mana is simpler and familiar; essence per cast ties combat to the factory more directly. Either way, mana potions brewed from essence and infusions that raise `mana` can connect the two.
- **Predicting the user's own projectiles** fully instead of a local stand-in, if the hand-over looks bad at high round trips.
- **Which abilities machines may run:** whether a Spell Engine or turret can run any ability, or only ones tagged for machines.
