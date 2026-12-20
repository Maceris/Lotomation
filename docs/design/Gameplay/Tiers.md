---
status: idea
---

# Tiers

A brainstorm of the game's overall progression: the two main tracks and how they join, the side branches, and how it all is revealed to the player. Nothing here is decided.

The tracks and branches each have their own doc: [Tech Branch](Tech%20Branch.md) (T1 to T11), [Magic Branch](Magic%20Branch.md) (M1 to M11 and the magic system), and [Side Branches](Side%20Branches.md). Naming brainstorms are in [Name Ideas](Name%20Ideas.md).

The target scale is **GregTech: New Horizons**: functionally infinite for a sane player, with real, meaningful progress the whole way. GTNH's best quality is that each tier brings **a new problem to solve**, not just bigger numbers. Its worst is that the numbers eventually get large for the sake of being large. We want the first part without the second.

Related: [Quests](Quests.md) (the sketched Stone, Bronze, and Iron Age tabs), [Types of Things Summary](../Types%20of%20Things/Types%20of%20Things%20Summary.md) (the 7-step tier sketch), [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) (no ores, bulk matter, depth bands), [Mechanics](Mechanics.md) (rewards and meta systems), [Design Pillars](../Design%20Pillars.md), [Story](../Story.md).

---

# Lessons from Prior Art

What the prior art docs and the packs in [Prior Art Summary](../Prior%20Art/Prior%20Art%20Summary.md) say about progression.

| Source | What works | What to avoid |
|---|---|---|
| **GregTech: New Horizons** | Every tier introduces a new mechanic: steam, electricity, coil heat in the blast furnace, cleanrooms, research for the assembly line, fusion. The tier name is the voltage, so the player always knows where they stand. Higher-tier machines run old recipes faster (overclocking), so old content gets faster instead of obsolete. Quest book tabs per tier. | Thousands of hours. Late-game numbers in the billions. Machines explode when over-voltaged. Much of the length comes from long, repetitive processing lines, not new ideas. |
| **Nomifactory / GTCEu packs** | A shorter, streamlined GregTech. A dedicated "processing lines" quest tab that shows whole chains visually. | Still leans on long chains in places. |
| **Satisfactory** | Tiers are unlocked by delivering parts to the **Space Elevator**, which is a big, visible goal in the world. A side tree (the MAM) for optional research. Alternate recipes found while exploring. | Late tiers are mostly "the same, but more". |
| **Factorio: Space Age** | Each planet is a **different rule set** (lava, scrap recycling, spoilage, freezing). Science packs make each tier's ingredients concrete. Infinite research at the end. | Planets mean multiple worlds simulated at once, which [Ideas](Ideas.md) rejects. |
| **Dyson Sphere Program** | The end goal is a **megastructure you can see in the sky**, built over a long time. | Progress pushes you outward across planets. |
| **Galacticraft / Abyssalcraft** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Planets and dimensions look cool. | "Same grind 4 times": build part, go to place, get resource, repeat. |
| **Botania / Blood Magic / Astral Sorcery** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Magic is cool. | Random progression gates from a mod that doesn't integrate with the rest. Manual, obfuscated, tedious. |
| **Applied Energistics 2 / Ender IO** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Convenience. | Once unlocked, they trivialize logistics, which is the point of this game. |
| **Twilight Forest** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Adventuring. | Forced linearity. |
| **Tinkers' Construct** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Customization. | Most materials feel the same, so the player uses the best one and ignores the rest. |
| **Industrial Craft 2** (from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)) | Varied machines, good chains. | Explosions on over-voltage. Breaks "don't destroy the player's stuff". |

## Principles that come out of this

1. **Every era introduces a new mechanic.** If an era only adds bigger numbers, merge it into the previous one.
2. **Old content gets faster, not obsolete.** Higher-grade machines run old recipes at a speed bonus. Old chains get shortcuts (one advanced machine replacing a five-step chain) once the player has done them the long way.
3. **Player effort per era stays roughly flat; the numbers grow because the machines do.** A late-era capstone might need 100x the raw material of an early one, but the factory is 100x faster by then.
4. **Two tracks, with branches between them.** Technology and magic run in parallel as the two main tracks. The other branches grow off them, between them, and back into them, and can be explored in any order, so the player always has a choice (avoids forced linearity).
5. **Every branch integrates, and is eventually required.** Branches are exposed early and feel optional, but something late in each one becomes part of the new mechanic a later era introduces, the way Factorio needs every science pack. No Botania-style island that only gates itself.
6. **Logistics never gets trivialized.** Late-game logistics tech makes logistics *bigger and more interesting* (trains, drones, wireless with limits), never "one block that does everything".
7. **No punishment by destruction.** Over-voltage refuses to run, overheating throttles. Nothing explodes on its own.
8. **Grow down, not out.** Depth is a natural progression axis that keeps the factory compact ([Resource Gathering](../Prior%20Art/Resource%20Gathering.md)).
9. **Each material should matter.** A material earns its place by having a distinct job (heat resistance, conductivity, purity), not by being the next stat bump.
10. **Combat is optional.** Only combat-related things are gated behind combat, and anything that helps combat (like Wrath essence) also has a peaceful use.

---

# Axes of Progression

An era is defined by which axes it advances. Naming the axes up front helps make sure each era brings something new.

| Axis                   | What advances                                                                   | Example gates                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Power grade**        | Max power a machine can draw, like GregTech voltage. Each grade is 4x the last. | Wire and cable tiers, transformers, grade-specific circuits.                                     |
| **Heat**               | Max temperature a process can reach.                                            | Furnace types, coil materials, insulation.                                                       |
| **Pressure / vacuum**  | Pressurized and vacuum processes.                                               | Steam pressure, vacuum chambers, high-pressure reactors.                                         |
| **Purity / precision** | How clean and exact a process is.                                               | Cleanrooms, lithography, isotope separation.                                                     |
| **Depth**              | How deep bores and shafts reach, and so which material fractions are available. | Drill heads, heat and pressure resistance at depth.                                              |
| **Separation**         | Which fractions can be pulled out of bulk matter.                               | Crushers, sifters, washers, centrifuges, electromagnetic and chemical separation, then isotopes. |
| **Chemistry**          | Fluids, gases, reactions.                                                       | Distillation, electrolysis, catalysts.                                                           |
| **Information**        | Computation and data as a resource.                                             | Circuits, research data, programmable logic.                                                     |
| **Biology**            | Living things as machines.                                                      | Cultures, genetics, bioleaching.                                                                 |
| **Logistics**          | How far and how much can move.                                                  | Pipe speed, trains, drones.                                                                      |
| **Scale**              | Machine size and parallelism.                                                   | Multiblocks, parallel processing, megastructures.                                                |

---

# The Progression

After Arrival, progression splits into two tracks of 11 tiers each, **technology** and **magic**. The player advances both, in any order and at any pace. Both have to be finished to enter the 3 **combined** tiers, which need tech and magic together. A proposal, nothing decided.

**Each magic tier mirrors the tech tier in the same row**: it brings the same *kind* of new problem, solved the magic way. Stone Age and Folk Magic are both "doing it by hand"; the Heat Age and Infusion both add a stat that gates recipes. That keeps the two tracks feeling like two halves of one game, and it means each row can share an era name.

| #  | Era             | Tech tier                                      | Magic tier                                          | Shared concept                          | Power                      | Tech capstone (Meridian Gate)       | Magic capstone (Veil)  |
| -- | --------------- | ---------------------------------------------- | --------------------------------------------------- | --------------------------------------- | -------------------------- | ----------------------------------- | ---------------------- |
| 0  | **Arrival**     |                                                |                                                     | Wake up with nothing but organic matter | None                       | (none, tutorial)                    | (none, tutorial)       |
| 1  | **Hearth**      | [Stone Age](Tech%20Branch.md#tech-tiers)       | [Folk Magic](Magic%20Branch.md#magic-tiers)         | Doing it by hand                        | Muscle                     | Survey beacon (marks the Gate site) | Hearth charm           |
| 2  | **Crucible**    | [Bronze Age](Tech%20Branch.md#tech-tiers)      | [Essence Extraction](Magic%20Branch.md#magic-tiers) | First separation, hand-fed machines     | Burning fuel               | Gate foundation                     | Boundary stones        |
| 3  | **Clockwork**   | [Steam Age](Tech%20Branch.md#tech-tiers)       | [Runecraft](Magic%20Branch.md#magic-tiers)          | Full automation, fluids                 | **Drip** (G0)              | Coolant loop                        | Ward circle            |
| 4  | **Galvanic**    | [Electric Age](Tech%20Branch.md#tech-tiers)    | [Magitech](Magic%20Branch.md#magic-tiers)           | A network of a new kind of energy       | **Trickle** (G1)           | Power trunk                         | Veil engine            |
| 5  | **Alembic**     | [Industrial Age](Tech%20Branch.md#tech-tiers)  | [Alchemy](Magic%20Branch.md#magic-tiers)            | Bulk reactions, byproducts              | **Stream** (G2)            | Ring segments                       | Haze font              |
| 6  | **Athanor**     | [Heat Age](Tech%20Branch.md#tech-tiers)        | [Infusion](Magic%20Branch.md#magic-tiers)           | A stat that gates recipes               | **Current** (G3)           | Field coils                         | Tempered pylons        |
| 7  | **Prism**       | [Precision Age](Tech%20Branch.md#tech-tiers)   | [Warding](Magic%20Branch.md#magic-tiers)            | Clean, sealed rooms                     | **Rapids** (G4)            | The Sieve, first stage              | Mirage                 |
| 8  | **Nexus**       | [Atomic Age](Tech%20Branch.md#tech-tiers)      | [Geomancy](Magic%20Branch.md#magic-tiers)           | Placement puzzles around a core         | **Surge** (G5)             | Gate reactor                        | Ley anchors            |
| 9  | **Oracle**      | [Information Age](Tech%20Branch.md#tech-tiers) | [Spellcraft](Magic%20Branch.md#magic-tiers)         | Information as a resource               | **Torrent** (G6)           | Pattern buffer                      | Watchers               |
| 10 | **Zenith**      | [Orbital Age](Tech%20Branch.md#tech-tiers)     | [Celestial](Magic%20Branch.md#magic-tiers)          | Leaving the ground                      | **Cascade** (G7)           | Relay constellation                 | Sky Veil               |
| 11 | **Sunforge**    | [Fusion Age](Tech%20Branch.md#tech-tiers)      | [Summoning](Magic%20Branch.md#magic-tiers)          | Containing something enormous           | **Flood** (G8)             | Ignition core                       | The Warden             |
| C1 | **Paradox**     | Exotic Age                                     | Eldritch                                            | Matter and magic that shouldn't exist   | **Deluge** (G9)            | The Sieve, final stage              | The Veil's edge        |
| C2 | **Magnum Opus** | Transmutation Age                              | The Great Work                                      | Making anything                         | **Tempest** (G10)          | Reconstruction chamber              | The living Veil        |
| C3 | **Exodus**      | Crossing                                       | Crossing                                            | Open the way home                       | **Maelstrom** (G11)        | **First crossing** (story ending)   | The Veil closes behind |
| ∞  | **Horizon**     | Post-game                                      | Planar                                              | Beyond the story                        | **Cataclysm** (G12) and up |                                     |                        |

The Era column is the name shared by both tracks in a row; each track keeps its own tier name for its tab. See [Name Ideas](Name%20Ideas.md#current-pick).

Each tier ends with a **capstone**: tech tiers build the **Meridian Gate**, the device that opens a Threshold between worlds and brings the people of home across, and magic tiers grow the **Veil**, the ward that hides and protects the planet ([Story](../Story.md)). See [The Meridian Gate and the Veil](#the-meridian-gate-and-the-veil).

## Arrival

- Introduces the [Story](../Story.md) premise: the player is reconstructed from organic matter only, so they arrive with nothing.
- Very short. The first few quests from [Quests](Quests.md) (Welcome, Gather Wood).
- The players arrive knowing the plan: build a way for everyone else to follow, and keep this world hidden while you do. The quest book's first page says so.

## Combined tiers

The combined tiers need both tracks finished, and each needs tech and magic together. They introduce no new essences; they use all 44.

### C1. Paradox: Exotic Age and Eldritch

- **Containment** as a mechanic: exotic matter must stay in powered containment while it moves. Losing power means losing the matter in transit (but never the machines).
- Antimatter as the ultimate power storage.
- The first combined tier: the Exotic Age and Eldritch magic together ([Magic Branch](Magic%20Branch.md)). Exotic matter and Null compounds can both be "wrong" in a fun way.
- Both capstones turn against the swarm. The Sieve's final stage takes apart anything not on its known-clean list down to the atom, using the reference library Exploration gathers ([Story](../Story.md#what-are-they-building)); nothing of the swarm is ever on this world to study. The **Veil's edge** destroys any swarm probe that touches the Veil. Neither is ever aimed by the player, so neither needs combat to exist.

### C2. Magnum Opus: Transmutation Age and the Great Work

- [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestion 8: elements from power and base matter, UU-Matter style.
- Makes every material available anywhere, so endgame scarcity is about **energy and logistics**, not geography.
- Has to come late, or it trivializes everything before it (the ProjectE problem from [Modded Minecraft](../Prior%20Art/Modded%20Minecraft.md)).

The **Philosopher's Stone** is made in Magnum Opus as magic's half of transmutation: tech supplies the energy, magic the Stone, and Computation the matter patterns. After the Crossing, the Stone could be a reusable catalyst for the post-game: the key that opens pocket planes, or the start of a second Great Work.

Transmutation also gives the Meridian Gate its **reconstruction chamber**: it can rebuild inorganic matter at this end from a pattern, so the people who cross can bring their belongings, not just their bodies. On the magic side, the Stone makes the Veil **living**: it sustains itself from the planet's own aura instead of the player's essence.

### C3. Exodus: Crossing

- Final assembly. Every earlier capstone on both tracks gets upgraded and brought online together.
- The first crossing is a big set-piece event, and the end of the story: a **soft ending**, like launching the rocket in Factorio, building the Stargate in GregTech, or beating the Ender Dragon in Minecraft. The Meridian Gate opens a Threshold, the Sieve holds, the people of home step through, and the Veil closes behind them. The game is "finished", but the world is still there.
- The player keeps their world. The crossing is a celebration, not a reset, and it opens a new avenue to progress in (see [Post-Game: Functionally Infinite](#post-game-functionally-infinite)).

---

# Side Branches

**Technology** ([Tech Branch](Tech%20Branch.md)) and **magic** ([Magic Branch](Magic%20Branch.md)) are the two main tracks. They run in parallel after Arrival and join in the combined tiers. Magic offers an alternate route through many tech gates, and each track also needs the other at points.

The other branches grow off one track, sit between the two, or feed back into them. Each unlocks at a tier on one or both tracks and grows with later tiers.

Branches are **exposed early and required later** (principle 5): each feels optional when it appears, but something late in it becomes part of the new mechanic a later tier introduces. Casino and Combat stay optional.

Each branch is described in detail in [Side Branches](Side%20Branches.md). In short, where each is exposed and where it becomes required:

| Branch                                          | Exposed from                  | Required by       | Because...                                                                                |
| ----------------------------------------------- | ----------------------------- | ----------------- | ----------------------------------------------------------------------------------------- |
| [Construction](Side%20Branches.md#construction) | Arrival                       | Prism (T7, M7)    | Cleanrooms and warded rooms are both buildings: sealed walls, airlocks, ward stones       |
| [Metallurgy](Side%20Branches.md#metallurgy)     | Crucible (T2, M2)             | Athanor (T6, M6)  | Coil alloys for heat, and Forge-tempered metal for infusion                               |
| [Chemistry](Side%20Branches.md#chemistry)       | Alembic (T5, M5)              | Nexus (T8)        | Solvents for isotope separation; alchemy is the same skill on the magic side              |
| [Electronics](Side%20Branches.md#electronics)   | Galvanic (T4, M4)             | Oracle (T9, M9)   | Processors for the advanced assembler, and Glimmersteel boards for Spell Engines            |
| [Logistics](Side%20Branches.md#logistics)       | Clockwork (T3, M3)            | Zenith (T10, M10) | Launch logistics: rates for the relay constellation, and essence flow for sky rituals (Motion) |
| [Power](Side%20Branches.md#power)               | Clockwork (T3), Galvanic (M4) | Sunforge (T11)    | Startup power for a fusion reactor; magic's Steam and Lightning generators can supply it  |
| [Exploration](Side%20Branches.md#exploration)   | Arrival                       | Paradox (C1)      | The reference library: clean samples of this world's life and matter, so the Sieve's final stage knows what belongs |
| [Computation](Side%20Branches.md#computation)   | Oracle (T9, M9)               | Magnum Opus (C2)  | Matter patterns: transmutation needs the data recipe of every element it makes            |
| [Biology](Side%20Branches.md#biology)           | Crucible (T2), Alembic (M5)   | Exodus (C3)       | Arrival systems: food, shelter and medicine for everyone who crosses, grown parts (Vitality) |
| [Casino](Side%20Branches.md#casino)             | Arrival                       | never             | Optional                                                                                  |
| [Combat](Side%20Branches.md#combat)             | Arrival                       | never             | Optional                                                                                  |

---

# The Meridian Gate and the Veil

Satisfactory's Space Elevator and DSP's Dyson sphere show that a big, visible goal in the world is a great progress bar. The Space Elevator adds a second lesson: **each delivery unlocks something**. Lotomation has two such goals, one per track, from [Story](../Story.md):

- **The Meridian Gate** (technology) brings the people of home across. It grows on the ground, at one site.
- **The Veil** (magic) hides and protects the planet. It grows outward from the base and ends up in the sky.

Both follow the same rules:

- Capstones need a **mix of everything from that era**, like Factorio science packs, so they check that the player actually automated the era's new mechanic.
- Every capstone **changes something** the player can see or use, not just a bar: the site grows and comes alive, or the world looks different.
- Decorating both is part of the [Mechanics](Mechanics.md) cosmetics layer: the Meridian Gate's plaza and arch, the Veil's colors in the sky.

## The Meridian Gate

The site is marked in the Stone Age (the survey beacon) and the complex grows there for the rest of the game. The ring is the comically expensive centerpiece; most capstones are the infrastructure around it. **Nothing crosses until the Meridian Gate is complete**: no supplies, no people, no test crossings. Each capstone changes the site and what the player can do there instead.

| Tier | Capstone | What it is | What changes |
| --- | --- | --- | --- |
| T1 | Survey beacon | Marks the site | The Meridian Gate tab opens in the quest book |
| T2 | Gate foundation | The plaza and footings the ring will stand on | The site is visible from far away; a place to build the rest |
| T3 | Coolant loop | The pumps and pipes that will carry the ring's heat away | Steam and fluids run through the site; the first part that moves on its own |
| T4 | Power trunk | The feed that will one day open the ring | The site lights up at night; the trunk can lend spare power to the base |
| T5 | Ring segments | The ring itself, cast and assembled in bulk | The ring stands, dark and empty |
| T6 | Field coils | Line the ring; they take the heat of opening | The ring hums when powered |
| T7 | The Sieve, first stage | A cleanroom filter that lets organic matter through and nothing else | Passes test samples spiked with the player's own marker particles, every one clean |
| T8 | Gate reactor | Steady power at the scale the ring needs | The ring can stay charged |
| T9 | Pattern buffer | Holds a pattern safely while the Sieve works on it | The buffer and the Sieve run end to end on recorded patterns of local life |
| T10 | Relay constellation | Satellites that aim the link across the sky | The constellation locks onto home's marker; a line of light in the night sky |
| T11 | Ignition core | Fusion-fed; ignites a Threshold in the ring for the first time | The ring opens on home for a moment, with nothing crossing |
| C1 | The Sieve, final stage | Takes apart anything not on its known-clean list, down to the atom | Tells real life from exotic-matter forgeries that imitate it, built in containment |
| C2 | Reconstruction chamber | Rebuilds inorganic matter from a pattern | People will arrive with their belongings, not just their bodies |
| C3 | First crossing | Everything online at once | Everyone crosses |

## The Veil

The Veil starts over the first campfire and grows outward with every magic tier: the base, the region, the planet, the sky. Each capstone is a ward the player builds and places, and each one changes how the world looks.

| Tier | Capstone | What it does | What the player sees |
| --- | --- | --- | --- |
| M1 | Hearth charm | Hides the camp's smoke and light | A shimmer over the camp at night |
| M2 | Boundary stones | Hide the Gate site | Standing stones that glow faintly |
| M3 | Ward circle | A rune ring that runs on its own | Runes in the ground around the base |
| M4 | Veil engine | Powers the Veil from essence or the grid, out to the region | Humming pylons |
| M5 | Haze font | Distills a haze that hides the region from above | A faint haze over the valley, thicker from outside |
| M6 | Tempered pylons | The Veil holds against probing (infusion strength) | Pylons ringed with tempered metal |
| M7 | Mirage | From outside, the region looks like empty wilderness (Distortion, Umbral) | Distant views waver at the Veil's edge |
| M8 | Ley anchors | Ties the Veil into the ley lines: planetary scope | Light running along ley lines |
| M9 | Watchers | Gnosis eyes in the Veil that notice probes | Watching lights in the sky; warnings as lore |
| M10 | Sky Veil | Lifts the Veil into the sky and hides the planet from far away | An aurora over the whole world |
| M11 | The Warden | A great spirit, bound to keep the Veil | A shape moving through the aurora |
| C1 | The Veil's edge | Destroys any swarm probe that touches it | Flashes in the aurora when something tries |
| C2 | The living Veil | The Stone lets the Veil sustain itself from the planet's aura | The aurora takes the planet's own colors |
| C3 | The Veil closes behind | Seals the link behind the crossing | The aurora folds shut over the Meridian Gate |

## How the two fit together

Tech widens the link; magic decides how loud it can be. A proposal: the **Veil's strength caps how much the link may carry**. A wider link without a stronger Veil would be seen, so the Meridian Gate refuses to open past what the Veil covers, and says why. That keeps the two tracks needing each other the whole way, not just at the combined tiers. Like every gate in the game, it refuses rather than punishes: nothing attacks the base because the Veil is weak. The cost is freedom of order: a player who rushes one track ends up waiting on the other, so the cap should leave a tier or two of slack.

---

# How Big Is "Big"

GTNH-like length, but with meaningful numbers. Rough targets to calibrate against, not commitments:

| Range | Tiers (both tracks) | Rough hours (a player who knows what they're doing) | Capstone raw material, rough order |
|---|---|---|---|
| Early | Arrival to 3 | 10 to 30 | Thousands of units |
| Mid | 4 to 7 | 50 to 200 | Tens to hundreds of thousands |
| Late | 8 to 11 | 200 to 600 | Millions |
| End | C1 to C3 | 600 to 1,000+ | Tens of millions, mostly in power |
| Post-game | Infinite | Open ended | Grows, but always with a new goal attached |

For reference, [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) puts a Satisfactory endgame at around 550k raw units and GTNH's Stargate in the billions.

## Keeping numbers meaningful

- **Numbers grow because machines do.** The throughput the player can reach per era should grow about as fast as capstone costs, so effort per era stays flat.
- **Compression**: late eras can compress early materials (blocks of plates, bulk packaging) so a million copper doesn't mean a million anything in an inventory.
- **Parallel processing**: late multiblocks run many recipes at once (like GregTech parallels), so the player builds smarter, not wider.
- **Shortcuts replace chains.** Once a player has built a long early chain, a later era offers a one-machine shortcut for it. Long chains get *replaced* as the game goes on, not stacked endlessly.
- **New problems, not more of the same.** A new era should be identifiable by the new mechanic it introduces. If a planned era only means "bigger numbers", merge it.

---

# Post-Game: Functionally Infinite

After the first crossing, the game keeps going for anyone who wants it, without becoming numbers for their own sake. Each option attaches large numbers to a visible, novel goal.

**No prestige resets.** The game is far too long for Cookie Clicker-style restarts, as funny as that would be. The endgame is infinite by adding new frontiers to the same world, not by starting over. More endgame ideas are still needed.

- **Infinite depth**: cubic chunks make the world vertically unbounded. Deeper bands get richer and stranger forever, with diminishing returns. A frontier that never runs out and never pushes the factory outward.
- **Megaprojects**: projects that change the world or sky, like DSP's Dyson sphere: a Dyson swarm, terraforming a biome, a space elevator. Each is long and visible.
- **Going back**: with the Sieve proven, turn the link around. Clean the home world one region at a time, the same Sieve at a far larger scale.
- **Settlers**: the people who crossed need towns, and they can take over jobs in the factory, as a late logistics layer.
- **Infinite research**: Factorio-style repeating levels with rising costs. Opt-in.
- **Grades beyond 11**: GregTech-style tiers past the story, each still introducing one new mechanic (or capped where ideas run out).
- **Nanite tech**: reverse-engineer the enemy. Self-replicating machines as a late logistics and construction mechanic (ties to Refer a Robot in [Mechanics](Mechanics.md)).
- **Pocket planes** (the Planar magic tier): small worlds with different **rules**, entered from the main world, like Factorio's planets but one at a time, so no multi-world simulation (rejected in [Ideas](Ideas.md)). A lava plane, an ice plane, a plane of scrap, a plane with no surface. Each is a new set of problems, and nothing is reset.
- **Factory puzzles and challenges** from [Mechanics](Mechanics.md).

---

# How It's Revealed to the Player

The quest book, modeled on a Minecraft modpack quest book like GTNH's ([Quests](Quests.md) already defines the quest format and tabs).

## Tab structure

- **Tracks**: one tab per tier on each track (Stone Age, Folk Magic, Bronze Age, Essence Extraction...), grouped under the shared era names, plus Arrival and the combined tiers. A tier's tab appears when its first quest becomes available.
- **Branches**: one tab per branch (Power, Logistics, Biology...). A branch tab appears when its first quest unlocks.
- **Errands**: quests given by people, in worlds that have them ([In the Quest Book](../People/Trade%20and%20Quests.md#in-the-quest-book)). Appears with the first errand.
- **Journal**: places, people, history and news the player has learned, in worlds with people ([What the Player Knows](../People/Knowledge%20and%20News.md#what-the-player-knows)).
- **Reference tabs**:
  - **Tips** for non-obvious mechanics.
  - **Processing Lines**, like Nomifactory CEu: whole chains drawn as diagrams, unlocked as the player reaches them.
  - **Meridian Gate and Veil**: which capstones are done, which are next, and what each next one will let cross or change.
  - **Collections**: the [Mechanics](Mechanics.md) Collection Book.

## Revealing without spoiling

- **Silhouettes**: the next era's tab shows up as a locked silhouette with a name and one teaser line, so the player sees there's more ahead (endowed progress, used kindly).
- **Hidden quests**: some branch quests stay hidden until discovered, so exploration finds things.
- **Era briefings**: each tier's tab opens with a tagline under its name and a short page of plain information: what the tier introduces and its general goals, with simple checkmark quests to read through. No messages or contact from home; nothing reaches the players until the first crossing ([Story](../Story.md)).
- **Era capstone ceremony**: installing a capstone plays a short set-piece (the ring lighting up, or the Veil spreading across the sky) and unlocks the next tier.
- **Recipe browser**: undiscovered items can show as "???" by default, with a setting to show everything for players who want to plan ahead.

## Quest types to add

[Quests](Quests.md) already lists Break Block, Checkbox, Crafting, Interact, Location, and Retrieval. Some additions would help a factory game:

- **Throughput**: produce N items per minute for a sustained time. Checks automation, not hand-crafting.
- **Power**: generate or store a given amount.
- **Delivery**: deliver items to the Meridian Gate or a Veil site (the capstone quests).
- **Build**: construct a multiblock or a cleanroom.
- **Discover**: reach a depth band or find a structure.

---

# Era and Branch Map

Two charts: where everything unlocks, and where each branch becomes required.

## Unlocks

```mermaid
flowchart TB
    Arrival[0 Arrival]
    PG[Post-game]

    subgraph Technology
        T1[T1 Stone Age] --> T2[T2 Bronze Age] --> T3[T3 Steam Age] --> T4[T4 Electric Age] --> T5[T5 Industrial Age] --> T6[T6 Heat Age]
        T6 --> T7[T7 Precision Age] --> T8[T8 Atomic Age] --> T9[T9 Information Age] --> T10[T10 Orbital Age] --> T11[T11 Fusion Age]
    end
    subgraph Magic
        M1[M1 Folk Magic] --> M2[M2 Extraction] --> M3[M3 Runecraft] --> M4[M4 Magitech] --> M5[M5 Alchemy] --> M6[M6 Infusion]
        M6 --> M7[M7 Warding] --> M8[M8 Geomancy] --> M9[M9 Spellcraft] --> M10[M10 Celestial] --> M11[M11 Summoning]
    end
    subgraph Combined
        C1[C1 Paradox] --> C2[C2 Magnum Opus] --> C3[C3 Exodus]
    end

    Arrival --> T1
    Arrival --> M1
    T11 --> C1
    M11 --> C1
    C3 --> PG

    Arrival -.-> Construction
    Arrival -.-> Exploration
    Arrival -.-> Casino
    Arrival -.-> Combat
    T2 -.-> Metallurgy
    M2 -.-> Metallurgy
    T2 -.-> Biology
    M5 -.-> Biology
    T3 -.-> Power
    M4 -.-> Power
    T3 -.-> Logistics
    M3 -.-> Logistics
    T5 -.-> Chemistry
    M5 -.-> Chemistry
    T4 -.-> Electronics
    M4 -.-> Electronics
    T9 -.-> Computation
    M9 -.-> Computation

    classDef optional stroke-dasharray: 5 5,color:#777
    class Casino,Combat optional
```

After Arrival, technology and magic run as two tracks of 11 tiers, which join for the 3 combined tiers. Dotted lines show where a branch is first exposed; most are exposed by a tier on each track. Branches keep growing in every tier after that. Dashed boxes (Casino, Combat) are the branches that stay optional.

## Requirements

```mermaid
flowchart TB
    subgraph Technology
        T6[T6 Heat Age] --> T7[T7 Precision Age] --> T8[T8 Atomic Age] --> T9[T9 Information Age] --> T10[T10 Orbital Age] --> T11[T11 Fusion Age]
    end
    subgraph Magic
        M6[M6 Infusion] --> M7[M7 Warding] --> M8[M8 Geomancy] --> M9[M9 Spellcraft] --> M10[M10 Celestial] --> M11[M11 Summoning]
    end
    subgraph Combined
        C1[C1 Paradox] --> C2[C2 Magnum Opus] --> C3[C3 Exodus]
    end
    T11 --> C1
    M11 --> C1

    Metallurgy["Metallurgy<br>(from Crucible)"] ==>|coil alloys| T6
    Metallurgy ==>|tempered metal| M6
    Construction["Construction<br>(from Arrival)"] ==>|cleanroom walls| T7
    Construction ==>|ward stones| M7
    Chemistry["Chemistry<br>(from Alembic)"] ==>|isotope solvents| T8
    Electronics["Electronics<br>(from Galvanic)"] ==>|processors| T9
    Electronics ==>|Glimmersteel boards| M9
    Logistics["Logistics<br>(from Clockwork)"] ==>|launch logistics| T10
    Logistics ==>|essence flow| M10
    Power["Power<br>(from Clockwork, Galvanic)"] ==>|fusion startup| T11
    Exploration["Exploration<br>(from Arrival)"] ==>|reference library| C1
    Computation["Computation<br>(from Oracle)"] ==>|matter patterns| C2
    Biology["Biology<br>(from Crucible, Alembic)"] ==>|arrival systems| C3
```

Each thick arrow shows the tier where a branch becomes **required**, and what that tier needs from it, from [Side Branches](#side-branches). Tiers before 6 need nothing from the branches. Casino and Combat never become required.

---

# Open Questions

- **The Veil's cap on the link**: whether the Veil's strength should limit what the Meridian Gate can carry ([How the two fit together](#how-the-two-fit-together)), and how much slack to leave.
- **A native civilization**: whether the planet is already inhabited, which changes who the Veil protects and where magic is learned. See [Story](../Story.md#a-native-civilization).
- **Power grade names**: flow names are the current pick (see [Power Grades](Tech%20Branch.md#power-grades)). Celestial names might suit magic grades better.
- **Which late piece of each branch is required**: the table in [Side Branches](#side-branches) is a first sketch.
- **Endgame**: more ideas are needed for after the Crossing.
