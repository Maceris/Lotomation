---
status: idea
---

# Mechanics

A brainstorm of gameplay mechanics to layer on top of the core factory loop: quests and unlocks, collections, mastery, cosmetics, and an optional casino. Nothing in the game costs real money, ever, and nothing is timed by the real-world clock: world time (days, celestial cycles, a town's weekly budget) is part of the simulation, not a schedule for the player.

The aims are **engagement, variety and interconnection**: every mechanic here should feed the factory, the two tracks or the settlements, and take something from them in return. The casino keeps the parody of predatory games (gacha, loot boxes, slot machines) as an optional toy, with **production goals for the factory** as its punchline.

Nothing here is decided. Each entry says what it is, where it comes from, how it could hook into the core gameplay, and what it connects to. Research on quests, completion and mastery in RuneScape and Melvor Idle is in [RuneScape and Melvor Idle](../Prior%20Art/RuneScape%20and%20Melvor%20Idle.md).

---
# Lore Hooks

## Nothing from home

The Sling could only reconstruct **organic matter**, and it was destroyed after sending the players. Nothing else comes from home until the Meridian Gate is complete ([Tiers](Tiers.md#the-meridian-gate)). So everything the player owns is found, grown, tamed, made, or traded for on this world:

- Pets are local animals, tamed and bred. Outfits are made from local fibers, leather and dyes.
- Random rewards come from the world, the factory and its people (fishing, digging, ruins, quest pools, the casino), never from home.
- There is no shop from home and nobody off-world to sell to. The factory's wealth is what it makes; the only money is what the planet's people use ([Currencies](#currencies)).
- It feeds the **biology branch** from [Ideas](Ideas.md) and [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestion 5: living things are the player's first and most flexible material.

## People are the customers

In worlds with people ([People](../People/People.md)), the settlements are the only customers the factory has: they post orders, ask for help, and change visibly with what the player builds for them ([Trade and Quests](../People/Trade%20and%20Quests.md)). That makes them the natural home for the repeatable "what should I produce?" goals other factory games put on a board. Worlds without people get the same goals from the quest book ([Repeatable Quests](#repeatable-quests)).

---

# Currencies

Each currency has **one purpose**, is earned and spent inside one system, and never converts into another. Anything the factory can make is an **item**, not a currency.

| Currency | Purpose | Earned from | Spent on | Form |
| --- | --- | --- | --- | --- |
| **Gold** (gp) | Trade with people | Selling to merchants, settlement orders, errands, services for people | Goods, services, lodging, training, followers, fines | Per player, not an item ([Gold](../People/Trade%20and%20Quests.md#gold)) |
| **Tokens** | Playing the casino | Minted by the factory; casino payouts; recycling duplicate prizes | Slots, pachinko, pulls, the prize counter | An item: pipeable, storable, fed to machines |

Not currencies, but tracked like them:

- **Standing** with each faction ([Factions](../People/Factions%20and%20Hostility.md#factions)): earned by helping people, lost by crimes. It is never spent; it sets prices, opens services and quests, and gates [settlement task lists](#settlement-task-lists). Paying a fine restores some of it, which is a penalty, not a trade.
- **Mastery points** ([Mastery](#mastery)): a count that raises a branch's rank. Never spent, so a rank can't be lost.
- **Quest and collection progress**: counts and percentages, never spent.

## Rules

- **One purpose each.** A new mechanic plugs into an existing currency, an item, or a count. It gets its own currency only if none of those fits and its purpose is something the player can't already buy.
- **No exchanges.** Gold never buys tokens and tokens never buy gold. The factory can't make gold, so automation can't make trade pointless.
- **No odd bundles or stranded change.** Prices and payouts come in amounts that divide evenly into each other: prize counter prices are multiples of the smallest payout, and no bundle leaves a remainder that buys nothing.
- **No parallel copies for higher tiers.** Later tiers raise prices and requirements, not the number of currencies (the Melvor Idle "Abyssal Pieces" lesson).

## Gold

The settlements' money, counted in gold pieces (gp): everything in [Gold](../People/Trade%20and%20Quests.md#gold). Earned only from people and bounded by their budgets and saturation, so a player's gold grows with how many places they trade with and how well they get on with them, not with the size of their factory. In worlds without people it doesn't appear.

- **Name**: *gold* and *gp* in the interface, in every world. Cultures can still call it their own thing in dialog ("crowns", "shells").
- **Not the metal**: gold pieces are money, not an item. Gold the metal ([Materials](../Types%20of%20Things/Materials.md)) can't be minted into gp, and gp can't be melted down.

## Tokens

The casino's only currency, and a physical item.

- **Minted**: a mint machine in the [Casino](Side%20Branches.md#casino) branch stamps tokens from a production chain that grows with the branch, so making more tokens is a factory goal. Small amounts also come from [reward pools](#quest-reward-pools) and lucky finds.
- **Spent**: everything in the casino takes tokens: [Slot Machine](#slot-machine), pachinko, the [Auto-Puller](#auto-puller), [Mystery Boxes](#mystery-boxes), and the prize counter.
- **Returned**: [Duplicate Recycling](#duplicate-recycling) turns duplicates back into tokens at a fixed rate below their price, so it's a sink with a deterministic way to a chosen prize.
- **Parody**: the token is the joke on premium currencies. It's real, physical, and the player's own factory prints it.

---

# Quests and Unlocks

The [Quests](Quests.md) format and the quest book tabs in [Tiers](Tiers.md#how-its-revealed-to-the-player) carry progression. The lesson from RuneScape is that the best quest rewards are **unlocks**: things that change how the player plays from then on, not items that are used up.

## Unlock rewards

- **What**: Quest rewards that open something: a recipe or alternate recipe, a machine variant, a route or shortcut, a person's service (a teacher, a ferry), a settlement district, a ritual pattern, a hidden quest line.
- **Fit**: Every quest leaves a mark on the game. Under [Nothing Only From People](../People/Trade%20and%20Quests.md#nothing-only-from-people), an unlock from an errand is an alternative or a shortcut, never the only way.
- **Connects to**: [Quests](Quests.md) (the `Recipe` and `Command` reward types already exist), [Quest Reward Pools](#quest-reward-pools).

## Requirements across systems

- **What**: Quests and errands can require things from any system: a tier on either track, a branch's [mastery](#mastery) rank, standing with a faction, a finished collection page, an earlier quest.
- **Fit**: Progress in one system opens content in another, and the list of locked quests shows what to aim for. A magic quest that asks for an Electric Age motor, or a town's quest that needs Biology rank 2, pulls the player across the map of branches.
- **Rule**: requirements and rewards are always shown before a quest is taken. No hidden walls (hidden *quests* are fine; [Tiers](Tiers.md#revealing-without-spoiling)).

## Errands and orders

What replaces a board of random production contracts. In worlds with people, repeatable production goals come from people:

- **Orders**: a settlement's standing requests ("500 bricks a week to Highbridge"), delivered to a depot and paid in gold, standing, and goods that are far or slow to get ([The Factory as a Supplier](../People/Trade%20and%20Quests.md#the-factory-as-a-supplier)).
- **Errands**: quests from a person's desire or problem, many of which the factory can solve: make a pump, light a street, build a bridge ([Generated Quests](../People/Trade%20and%20Quests.md#generated-quests)).
- **Fit**: Production goals with a face and a place. Delivery is logistics, and a rail line to ten towns beats one big depot. Orders are the byproduct sink [Tech Branch](Tech%20Branch.md) wants from the Industrial Age on.

## Settlement storylines

- **What**: Short authored quest series tied to one settlement or culture (RuneScape's quest series), each step changing the town for good: the bridge, then the mill, then the rail station; a shrine restored, then its festival held.
- **Fit**: Settlements never grow by themselves ([No Growth](../People/Settlements.md#no-growth)), so the player's work *is* the change. The last steps can open a district, a service or a route.
- **Scale**: a handful per culture, claiming generated people and places by conditions ([Authored Quests](../People/Trade%20and%20Quests.md#authored-quests)).

## Settlement task lists

- **What**: Each settlement or polity has a short tiered list of tasks (RuneScape's Achievement Diaries): supply its orders, build something it needs, connect it by road or rail, finish its errands, learn its history. Each tier gives a **permanent local perk**.
- **Perks**: a better price floor, a bigger depot, the local teacher teaches its specialty ([Character](../People/Settlements.md#character)), free lodging, a ferry or a guide. Conveniences only, under Nothing Only From People.
- **Fit**: A reason to revisit places and to tie the factory to each one, and something to show for it. Tasks ask for several systems at once, not chores.
- **Connects to**: Standing, [Badges](#badges), [Errands and orders](#errands-and-orders).

## Repeatable quests

- **What**: Repeatable throughput quests in the branch tabs of the quest book ("keep 10 MW running for a day", "ship 2,000 glass to the Gate site"), like GTNH's repeatables. They pay [reward pool](#quest-reward-pools) picks and count toward [mastery](#mastery), never a currency.
- **Fit**: The production-goal loop for worlds without people, and extra goals for those with them.

---

# Random Rewards

## Quest Reward Pools

- **What**: Quests roll their rewards from a weighted pool instead of a fixed list (the [Quests](Quests.md) reward types already include *Choice*, so this is a sibling type, say *Random*).
- **Variants**: "Pick 1 of 3 random rewards", pity so a rare reward is guaranteed after N rolls.
- **Fit**: Main quests keep fixed rewards so progression is never gated by luck. Side quests, errands and repeatables use pools.
- **Connects to**: [Errands and orders](#errands-and-orders), [Repeatable quests](#repeatable-quests), [Quests](Quests.md).

## Mystery Boxes

- **What**: Loot boxes, in tiers (wooden, iron, gold, crystal), bought with tokens or found. Opened by hand with full fanfare, or by machine.
- **Automation**: An **Unboxer** machine takes boxes in and spits contents out into a pipe. Now sorting loot is a logistics job.
- **Connects to**: [Auto-Puller](#auto-puller), [Duplicate Recycling](#duplicate-recycling).

## Auto-Puller

- **What**: A machine that consumes tokens and pulls on a banner, continuously. Output goes into a pipe.
- **Fit**: The punchline of the casino: a gacha game where the gacha is automated, fed by tokens the factory mints. It forces sorting (filter splitters by rarity), storage, and recycling.
- **Tiers**: Faster pulls, multi-pull (10x with a guaranteed 4-star), "pity-aware" pulling that stops when the featured item drops.
- **Connects to**: [Transport](../Types%20of%20Things/Transport.md) splitters, [Duplicate Recycling](#duplicate-recycling).

## Duplicate Recycling

- **What**: Duplicates go back into tokens at a fixed rate below their price. The prize counter sells specific prizes for tokens, so a player who wants one thing can work toward it.
- **Fit**: A recycling chain, which matches the closed-loop idea in [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestion 7, without a second currency.
- **Connects to**: [Tokens](#tokens), [Machine Gems](#machine-gems), [Collectible Cards](#collectible-cards).

## Slot Machine

- **What**: A literal slot machine block. Insert tokens, pull the lever, win prizes.
- **Prizes**: Tokens, boxes, cosmetics, rare materials, joke prizes (a single dirt block with a legendary beam).
- **Automation**: A **Lever Puller** module, or the slot machine accepts pipe input and outputs winnings. Factorio-style wires ([Types of Things Summary](../Types%20of%20Things/Types%20of%20Things%20Summary.md)) can read the result and react.
- **Variants**: Themed slots per tech age, progressive jackpots that grow as the factory runs, a "near miss" mode as a joke.
- **Connects to**: [Casino District](#casino-district).

## Sieving as a Loot Table

- **What**: [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) already suggests separating materials out of bulk matter with drop tables (Ex Nihilo sieves). Lean into the presentation: rare fractions get the gacha treatment, with a sparkle and a sound.
- **Fit**: Puts variable rewards into the core resource loop, at no cost to the design.

## Lucky Finds in the World

- **What**: Worldgen places rare things to find while exploring: buried ruins, fossilized organics, glowing geodes, relics.
- **Fit**: A reason to explore the cubic-chunk world downward. Never required, so it doesn't push outward sprawl.
- **Connects to**: [Relic Collections](#relic-collections), [Badges](#badges) (exploration and history), [Treasure Hunts](#treasure-hunts).

## Fishing

- **What**: A classic random-loot minigame. Fish, junk, treasure, and the occasional absurd item. Later, automated fishing nets.
- **Fit**: Organic outputs for the biology branch (fish oil, bone meal, scales). Relaxing downtime.
- **Connects to**: [Collection Book](#collection-book), [Pets](#pets).

---

# Collections

## Collection Book

- **What**: One book that tracks everything collectible: materials discovered, reference samples for the Sieve ([Exploration](Side%20Branches.md#exploration)), recipes made, creatures met, cards, pets, outfits, fish, relics, badges, settlements visited. One percentage per page and one for the whole book (Melvor Idle's Completion Log).
- **Set bonuses**: Completing a page gives a cosmetic, a title, or a small QoL perk (never something mandatory).
- **Capstone**: 100% gives a visible reward worth showing off (a cape, a statue for the Trophy Room). Content added later raises the bar, and the reward stays until the player catches up.
- **Scope**: Nothing that can be missed. Everything in the book can be had in every world, at any time; pages for people appear only in worlds with them.
- **Fit**: Turns the huge item counts of a GregTech-style game into a collection to complete.

## Collectible Cards

- **What**: A trading card collection that comes in **packs**. Subjects: machines, materials, essences, creatures of this world, a bestiary of swarm types drawn from memories of home, joke cards, foil variants.
- **Fit**: Cards could have a small effect when slotted into a "Card Binder" machine, but the main value is completion.
- **Packs**: Crafted from paper and ink in the factory, won in the casino, or given by quests. A pack machine and a card sorter make it automatable.
- **Stretch**: The cards could make up a playable card game (see the TCG folder), as a minigame inside the game.
- **Connects to**: [Duplicate Recycling](#duplicate-recycling), [Trophy Room](#trophy-room).

## Relic Collections

- **What**: Sets of relics and fossils found in ruins and deep bands. Studying a finished set (RuneScape's Archaeology collections) unlocks a **relic power**: a small, lasting effect such as a faster pickaxe swing, a wider light, or a ritual pattern. Only a few are active at once, chosen at a shrine or a study desk.
- **Fit**: Exploration pays off in something the player uses, and the cap makes a choice. Magic's Lore and Gnosis essences could speed the study.
- **Connects to**: [Lucky Finds](#lucky-finds-in-the-world), [Exploration](Side%20Branches.md#exploration), [Abilities](Abilities.md#granting-abilities).

## Badges

Taken from City of Heroes, whose badge categories map onto a factory game well:

| CoH category | Lotomation version |
|---|---|
| Exploration | Reach depth bands, biomes, special worldgen structures |
| History | Uncover this planet's history: ruins, ley sites, settlements' pasts |
| Accomplishment | Finish quest series, settlement storylines and task lists |
| Achievement | Milestones: first steel, first 1,000 circuits, first megawatt |
| Accolade | Rare feats that unlock a small permanent perk |
| Invention | Craft every recipe in a category |
| Defeat | Defeat each kind of creature (if combat is on) |
| Consignment | Sell things to settlements' merchants ([Trade and Quests](../People/Trade%20and%20Quests.md#trade)) |
| Day Job | Log out next to certain machines and get a small bonus on return |

- **Fit**: Badges are counters, so they are easy to make and easy to add hundreds of. Titles are the reward, given directly.
- **Connects to**: [Titles](#titles), [Collection Book](#collection-book).

## Trophy Room

- **What**: Display cases, card frames, pet beds, mannequins for outfits, a mounted-fish wall, relic plinths. Put your collection on display.
- **Fit**: Gives decorating (a design pillar) a reason and a reward. A "museum score" could count toward badges, and in worlds with people a fine museum is news.

---

# Cosmetics

## Pets

- **What**: Companion animals that follow the player, live in the base, or sit on machines.
- **Lore**: Organic, so they are tamed and bred through the biology branch.
- **Variants**: Vanity pets (purely cosmetic), and "buff" pets (City of Heroes) that give a tiny bonus, like a cat that naps on a furnace for +2% speed.
- **Fit**: A big pool for taming, breeding and the casino. Breeding pets for traits uses the same genetics system the biology branch would need anyway.
- **Connects to**: [Pet Arena](#pet-arena), the biology branch.

## Outfits

- **What**: Clothing and armor appearances, dyes, hats, capes. Made from this world's cloth, leather and dyes, or bought from a settlement's tailor.
- **Fit**: Multiplayer identity. Craftable from factory textiles, so it's not only a reward.

## Machine Skins

- **What**: Skins for machines, pipes, and power poles. A "Legendary Gilded Macerator" with particle effects and a unique crunch sound. Animated pipes. Themed sets (steampunk, chrome, organic, rune-carved).
- **Sources**: Crafted in the Construction branch, branch [mastery](#mastery) ranks, the casino, collection pages.
- **Fit**: Probably the best cosmetic for this game, since players look at their machines far more than at themselves. Ties directly to decorating.

## Titles

- **What**: Text titles shown with the player's name. "the Pipe Whisperer", "Certified Gambling Addict", "Friend of Highbridge".
- **Fit**: Cheap to make, great badge, mastery and storyline rewards.

## Emotes, Name Plates, Effects

- Emotes for multiplayer, colored name plates, footstep trails, a confetti burst when a production goal is met.

---

# Progression Layers

## Mastery

From Melvor Idle 2's Mastery Guilds, Albion Online's Destiny Board and RuneScape skills.

- **What**: Each [side branch](Side%20Branches.md) (and each track) has a **task list** of factory feats: "run 10 macerators at once", "keep a line fed for an hour with no stall", "power a tech line from Lightning essence". Each task is worth a few points; points raise the branch's **rank**, and each rank gives a small bonus inside the branch (faster machines, less waste), plus titles and skins.
- **Twist**: Tasks are about the **factory**, not the player's clicks. Automation is the way to level, the opposite of a RuneScape grind.
- **Readable**: Every task is listed with its points from the start, so the next goal is always visible. No pools, tokens or checkpoints to learn (Melvor Idle 1's lesson), and nothing is spent, so a rank can't be lost.
- **Interconnection**: Some tasks need two branches or both tracks at once, and count for each. Ranks are also [requirements](#requirements-across-systems) for quests, errands and settlement task lists.
- **Co-op**: Ranks are per team, like quest progress ([Players and Teams](../User%20Data/Save%20File%20Format.md#players-and-teams)), so dividing branches between players still works.
- **Connects to**: [Badges](#badges), [Titles](#titles), [Specialization](Side%20Branches.md#specialization-mastery).

## Machine Gems

A Diablo Immortal "Legendary Gems" parody, from the casino.

- **What**: Gems with star ratings socket into machines for bonuses (speed, output, byproduct chance, power efficiency). Gems rank up by feeding them duplicates.
- **Parody**: Rank 10 of a 5-star gem needs an absurd number of duplicates. In Diablo Immortal that's thousands of dollars. Here it's a long-running production line.
- **Fit**: Per-machine upgrades fit the "grow output per block, not per area" goal in [Resource Gathering](../Prior%20Art/Resource%20Gathering.md) suggestion 6.
- **Risk**: Must not become mandatory for balance. Bonuses stay modest, or gems are optional overclocking on top of normal upgrades.
- **Connects to**: [Duplicate Recycling](#duplicate-recycling), [Enhancement Upgrades](#enhancement-upgrades).

## Quality Rolls

- **What**: Crafted items and machines roll a quality tier (common, uncommon, rare, epic, legendary), like Factorio: Space Age's quality system. Higher quality means better stats.
- **Fit**: Real precedent in a factory game. It turns into a sorting and recycling problem: filter legendaries out, recycle the rest for another roll.
- **Connects to**: [Transport](../Types%20of%20Things/Transport.md) filter splitters, [Duplicate Recycling](#duplicate-recycling).

## Random Affixes / Modules

- **What**: Machine upgrade modules roll random affixes (City of Heroes invention enhancements, Diablo affixes). Set bonuses when a line of machines all carry pieces of the same set.
- **Fit**: "Set bonus for a production line" rewards building neat, uniform lines.
- **Connects to**: Machine upgrade slots in [Machines](../Types%20of%20Things/Machines.md).

## Enhancement Upgrades

- **What**: Upgrade an item from +1 to +15 with rising failure chances, the Korean MMO classic.
- **Defang**: Failure never breaks or downgrades the item (pillar: don't destroy the player's stuff). It only consumes the materials. A "Protection Scroll" that protects against nothing, because nothing can be lost, as a joke.
- **Fit**: A sink for surplus production, with automation (an "Enhancement Station" that keeps trying until +N).

## Infinite Research

- **What**: Factorio-style repeating research (+X% productivity per level, rising costs), paid in items.
- **Fit**: The healthy version of the infinite treadmill. Opt-in, after the story.

---

# Activities

## Casino District

- **What**: A buildable district: slot machines, pachinko, a roulette wheel, a card table, a prize counter. All powered and fed by the factory, all played with tokens.
- **Fit**: Decorating with a purpose. Players can design an over-the-top Las Vegas wing of the base, powered by their own machines.
- **Connects to**: [Slot Machine](#slot-machine), [Trophy Room](#trophy-room).

## Treasure Hunts

- **What**: RuneScape clue scrolls: a chain of riddles and coordinates through the world, ending in a reward box. In worlds with people, a clue can point at a person who knows the next step ([Who Knows What](../People/Knowledge%20and%20News.md#who-knows-what)).
- **Fit**: Exploration with a reward, and a natural user of cubic-chunk depth ("dig to Y=-300 under the twin peaks").

## Pet Arena

- **What**: Pets battle in an arena (City of Heroes Gladiator, Pokémon). Win cosmetics and badges.
- **Fit**: Gives the pet collection something to do. Breeding for stats becomes a reason to run the biology branch.

---

# Not in the Game

Left out on purpose, so they aren't proposed again:

| Idea | Why not |
| --- | --- |
| A shop run by the swarm ("the nanomachines run the shop") | Nothing comes from home, and the story doesn't need the casino to be the enemy. The casino is a toy the player builds. |
| A factory currency (Credits) | Nobody off-world buys from the factory, and a currency the factory can earn without limit would make every price meaningless. Its jobs go to settlements (orders), items and counts. |
| Several fake currencies with exchange rates and bundles | Confusing, and each one needs its own shop. Each currency serves one purpose. |
| Event tokens, badge points, Dust | Their jobs are covered: events are gone, badges reward directly, duplicates recycle into tokens. |
| Login calendars and daily rewards | Playing by appointment, even defanged. |
| Seasonal events and season tracks (battle passes) | Fear of missing out, and battle passes are the most criticized pattern in the research. Nothing in the game can be missed. |
| A Contract Board of random production orders | Replaced by orders and errands from people, and repeatable quests in the quest book. |
| Procedurally generated derelict dungeons | A dungeon crawler beside the factory game; exploration stays in the open world (lucky finds, ruins, treasure hunts). |

---

# How It All Fits Together

## The main loop

```mermaid
flowchart LR
    Factory[Factory production] -->|orders, building for towns| People[Settlements]
    People -->|gold, standing, rare goods| Trade[Trade with people]
    People -->|errands, storylines, task lists| Unlocks[Unlocks: recipes, routes, services, perks]
    Factory -->|repeatables, tiers| Quests[Quest book]
    Quests --> Unlocks
    Quests -->|reward pools| Items[Rare items, cosmetics]
    Factory -->|feats| Mastery[Branch mastery ranks]
    Mastery -->|small bonuses| Factory
    Mastery -->|requirements| Quests
    Unlocks --> Factory
    Factory -->|mint| Tokens[Tokens]
    Tokens --> Pulls[Slots, pachinko, pulls, boxes]
    Pulls -->|Auto-Puller, Unboxer| Pipes[Pipes and sorting]
    Pipes --> Keep[Keepers]
    Pipes -->|duplicates| Tokens
    Keep --> Items
    World[Exploring: finds, relics, fishing] --> Items
    Items --> Collection[Collection Book, badges]
    Items --> Decor[Decorating, Trophy Room]
    Collection -->|titles, small perks, relic powers| Factory
```

## Key connections

- **People give production a purpose.** Orders, errands, storylines and task lists turn factory output into changes in the world and unlocks for the player, where a contract board would only pay money.
- **Unlocks, not currency, are the main reward.** Quests, task lists, relic sets and mastery ranks all open something; very little is paid out as money.
- **Requirements cross systems.** A quest can ask for a mastery rank, standing or a finished collection page, so every system advances the others.
- **Random rewards produce items, and items go into pipes.** Every random mechanic becomes a logistics problem once automated (sorting by rarity, recycling duplicates, storing collections).
- **Cosmetics feed decorating, and decorating feeds collection.** Skins, pets, relics and trophies give the build-and-decorate pillar a reward stream and something to show off.
- **Collection feeds back into small perks.** Badges, sets and mastery give modest bonuses, which make the factory slightly better.
- **Biology connects lore to rewards.** Arriving with nothing but a body, taming pets, breeding, fishing, and glow mushrooms all share one system.

## Mechanics that reinforce the core

These work directly with logistics and optimization:

- [Errands and orders](#errands-and-orders), [Settlement task lists](#settlement-task-lists) and [Repeatable quests](#repeatable-quests) (what to produce, and where to deliver it)
- [Auto-Puller](#auto-puller) and [Mystery Boxes](#mystery-boxes) (sorting and recycling)
- [Quality Rolls](#quality-rolls) (filtering)
- [Machine Gems](#machine-gems) and [Mastery](#mastery) (per-machine density)

## Mechanics that add variety

Breaks from building, so they should stay optional:

- [Fishing](#fishing), [Pet Arena](#pet-arena), [Treasure Hunts](#treasure-hunts), [Casino District](#casino-district), card game minigame

## Pure flavor and parody

Cheap to add and mostly jokes:

- The prize counter's Golden Toilet, Refer a Robot, newspapers reporting casino winners

---

# Open Questions

- **Late-game settlements**: what keeps orders and errands worth doing once the factory can make everything? Melvor Idle's Township was nerfed into irrelevance once. Candidates: unlocks (routes, services, districts), storylines, and hiring people to work in the factory as a late logistics layer (the Settlers idea in [Post-Game](Tiers.md#post-game-functionally-infinite)).
- Should random rewards ever give **functional** power (gems, affixes, quality), or only cosmetics and convenience? Functional is more engaging but risks balance, and [Tools](../Types%20of%20Things/Tools.md) wants no randomness in upgrades.
- Where do tokens come from before the mint? Reward pools and lucky finds only, or a hand-press in Arrival?
- How do task lists and mastery work in single-player vs multiplayer: per team (as proposed) or per player?
