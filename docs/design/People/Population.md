---
status: idea
---

# Population

Who lives in the world, how they come to exist, and how they are tied to each other. Part of [People](People.md). Places come from [Settlements](Settlements.md); what people do all day is in [Daily Life](Daily%20Life.md).

**Core rule: people are generated like terrain.** A person is a pure function of the seed, the settlement and the household they belong to, so nobody has to be stored until something about them changes. This is the same rule as chunks ([What Is Saved](../User%20Data/Save%20File%20Format.md#what-is-saved)): only changed people are saved, and everyone else is generated again on demand.

# Goals

- **Millions of possible people, thousands of real ones.** The world is effectively infinite, so the population must cost nothing until someone looks.
- **Order does not matter.** Visiting town A then city B gives the same people as visiting B then A. A cousin named in A is waiting in B whether B was generated first, last or never.
- **No omniscient registry.** No system ever lists everyone; questions are always about one settlement, one household or one person.
- **Changes stick.** Whoever the player met, helped, robbed or killed stays that way.

# Levels of Detail

Dwarf Fortress splits people into historical figures (tracked forever) and ordinary units (made up when a site loads). This design uses the same idea, but every level is generated from the same seed, so a person can move up a level without changing who they are.

| Level | What exists | When it is made | Stored? |
| --- | --- | --- | --- |
| **0. Count** | A number per settlement or district: "about 340 people" | From the settlement plan, at no cost | No |
| **1. Sketch** | Id, name, family, apparent age, sex, household, job, social class, two or three traits | When anything asks about the household: a census of the district, a tie from another town, a quest | No: generated again |
| **2. Person** | Everything else: personality facets, desires, schedule, appearance, inventory, stat block, resolved relationships | When the player is near, talks about them, or a system needs the details | No: generated again |
| **3. Changed** | Level 2 plus saved overrides: met the player, reaction, memories, moved, died, quest roles | The first time something changes them | Yes, as overrides |

A level-3 record holds only what differs from the generated person, plus its id, so a worldgen or content update that changes, say, how names are picked changes the people nobody has met yet and leaves the rest alone, as with chunks.

# Ids

- **A person's id is a hash:** `hash(seed, site, household, index)`, 64 bits. It is the same in every session without being stored, so a saved override, a memory or a quest can name a person who was never saved.
- **People who arrive later** (moved in, created by a runtime event) get an id from the event that made them: `hash(seed, event id, index)`. They always have a level-3 record, since nothing could generate them again.

# Households

The household is the unit generation works in, as Shadows of Doubt works in apartments.

- **A dwelling has a household.** Each plot a settlement plan zones as a dwelling has one household, rolled from the plot's seed: a single hermit, a couple, an old widower and his grown daughter, three siblings sharing a house, lodgers above a shop. Everyone is an adult ([Adults Only](#adults-only)).
- **The building fits the household,** not the other way round: the plot's building is picked when the plot expands, and it must have beds for everyone. The household exists before the building does, so a census can be taken of a district nobody has walked into.
- **Workplaces have rosters.** A smithy plot has a smith and maybe an apprentice; a guard post has a shift list. Roster slots are filled by hash from households in the same or a neighboring district, so a job always has a home, a home usually has a job, and nobody walks across a city to work, which would take longer than the working day ([Getting to Work](Settlements.md#getting-to-work)).
- **Family is made whole.** Spouses, parents and their grown sons and daughters in one household are generated together, with apparent ages and family names that agree. Grown sons and daughters who left home are the first kind of tie between settlements (below).

# Adults Only

- **There are no children.** Child NPCs would have to be either oddly unkillable, which players notice and mock, or mortal, which risks ratings and backlash in a game with combat and bandits. Leaving them out costs little: households are couples, siblings, parents with grown sons and daughters, and people living alone, about 2.2 adults on average.
- **Nobody ages.** A person's apparent age (young adult to elderly) is rolled once and sets their look and voice, and never changes. Nobody dies of old age.
- **Settlements are refilled by newcomers.** People die only by violence, disaster or the player. When a settlement is short of people, the settlement day ([The Settlement Day](Daily%20Life.md#the-settlement-day)) brings in adults who moved there, and they stay as they are from then on. A town wiped out fills back up slowly, with strangers.
- **Family history is told, not lived:** people talk about the parents they lost or the son who went to the city, and those are history accounts and ties, not people who grow up.

# Relationships

Every relationship has two ends, and both ends must agree without either one reading the other's generated data. So relationships are always generated by **the group they belong to**, never by one of the people in them.

| Kind | Made by | Examples |
| --- | --- | --- |
| Family | The household | Spouses, parents and grown sons and daughters, siblings at home |
| Local | A group inside a settlement: a workplace roster, a street, a congregation | Friends, rivals, coworkers, lovers, a feud between neighbors |
| **Between settlements** | A pair of sites | A cousin in the city, a brother who moved away, a trading partner, a debt, an old grudge |
| Runtime | An event | Married, befriended the player, swore revenge |

## Ties Between Settlements

This is how the cousin in an unbuilt city works without remembering anything.

1. **Sites are known before they are built.** Settlement sites come from a coarse grid ([Networks](../World%20Generation/Features%20and%20Structures.md#networks)), so any settlement can list the sites within its tie radius ([How Many Ties](#how-many-ties)), with their kind and size, without generating them.
2. **A pair of sites owns its ties.** `hash(seed, siteA, siteB)` (with the two ids sorted) gives how many ties the pair has, weighted by their sizes, distance and whether a road joins them, and a seed for each tie.
3. **Each tie knows what it is:** its kind (kin, friend, business, grudge) and the identity of each end that matters to the other: "a cousin named Marta Vell, a weaver". The tie seed decides the name, so both towns agree on it.
4. **Each settlement places its own end.** When A's census runs, it takes each tie it is part of and assigns its end to a household by `hash(tie, A)`. B does the same, independently, whenever it is first looked at. The tie's identity overrides the generated values for that person's name, job and family name.

So the person in A can say "my cousin Marta, the weaver in Highbridge" while Highbridge is still a coarse site, and when the player gets there, Marta exists, works as a weaver, and knows her cousin. Nothing was stored for any of it.

**Limits:** a settlement checks only the sites within the tie radius, so tie counts stay bounded, and the radius comes from the pair, not from either end, so both ends agree on whether a tie exists.

### How Many Ties

The numbers come from how pre-industrial people actually lived and from common advice for running towns in tabletop games:

- **Most moves and marriages were short.** Historians of medieval England find most migration was local, with migrants usually settling about ten miles (16 km) from where they came from ([a study of migrating serfs in Essex, *Continuity and Change*](https://www.cambridge.org/core/journals/continuity-and-change/article/servile-migration-and-seigniorial-reaction-in-england-the-serfs-of-great-waltham-and-high-easter-essex-c-13361361/FEE7266397005ACF06410A59D9CB33AD)), and studies of English parish registers find most marriages within the same parish, or within a few miles, well into the 19th century. Towns and cities drew people from farther, since that is where people moved for work.
- **People know about 150 others,** of whom a handful are close (Dunbar's layers of about 5, 15, 50 and 150). Almost all of them live in the same place.
- **Game masters keep connections few and meaningful:** a few well-connected people per town beat many shallow ones, and the people who matter are tied to a place and a problem ("the small world principle"). Ties exist so that questioning people turns something up, not so that everyone is related.

So:

| | Value |
| --- | --- |
| **Ties per adult** | Most have none outside their settlement. About one in three has someone elsewhere, and a few have two. Asking a random villager "any family in other towns?" gets a yes about a third of the time |
| **Notables** | Every notable person (a leader, a guild master, a priest, an innkeeper) has at least one tie out, since they are the ones players question |
| **Radius** | 10 km for villages and smaller, 25 km when one end is a town, 60 km when one end is a city, so a city, with others 15 to 30 km away in `normal` ([Spacing](Settlements.md#spacing)), is tied to its whole hinterland and to the cities around it. The real 16 km of most moves fits inside these. A pair's radius is the larger end's |
| **Who gets the ties** | A pair's expected count is like a gravity model: larger for bigger places, smaller with distance, larger when a road joins them. So a village's ties go mostly to its nearest town and the next one or two villages, and a city's ties are spread over its whole hinterland |
| **Kinds** | About half kin (a brother, a cousin, a grown daughter who married away), a fifth friends, a fifth business (a supplier, a debt, a partner), a tenth grudges |

For a village of 300 that is about 100 ties out, mostly to two or three places; for a city of 30,000, about 10,000, spread over hundreds. A settlement's tie list (each tie's seed and kind, a few dozen bytes) is worked out once and cached with its plan, and each tie is given to a district by `hash(tie, site)`, so a district's census places only its own ties. Each pair's count is drawn from `hash(seed, siteA, siteB)` around its expected value, so the averages hold without either end counting the other's ties. These are starting values, to be tuned in play.

## Promises: Facts Decided at Runtime

Some facts can't come from hashes because they come from play: an NPC whose house the player burned moves to her sister's in another town; a quest needs a fence in a town nobody has visited; a rumor names a culprit. These are **promises**, what the original pitch called remembering the cousin until the city exists.

- **A promise is a saved record** on the target settlement: "a person with these traits lives here" or "this person (id) now lives here", with what has been said about them.
- **A settlement applies its promises** every time its census runs, after its generated ties, so generated and promised people never compete for the same household.
- **Promises can name settlements that aren't sites yet**, such as "a fishing village to the east" told in a story, by giving a direction and a range instead of a site id: the first suitable site in that area takes the promise when it is generated. If none ever generates, nobody finds out; the speaker was simply wrong, which fits people who aren't omniscient anyway.
- **They are kept small.** A promise is a few hundred bytes, and they are only made by events the player caused, so they grow with play, not with the world's size.

# History

Dwarf Fortress simulates centuries before play. That is not needed here, and it would break lazy generation: a simulated history must run over the whole map at once.

- **Light history instead:** each settlement rolls a founding date, a founder family, and a few notable past events (a flood, a war with a neighbor, a famous duel, a fire) from its seed. Events between two settlements come from their pair, like ties.
- **Explained backwards:** as Caves of Qud does, an event can be picked first and its cause made up from what exists now (the town has a ruined mill, so there was a fire), which needs no simulation at all. Qud generates *accounts* of history, not a process.
- **A little shared state** runs through a settlement's events: its founder family, a rival, what it reveres. Each event may cite it, and when nothing fits, the event adds it (a rival town is named) and the next event can cite that. This is what makes separate events read as one story.
- **Causes are written back.** Whatever an event made up becomes part of the settlement's generated state, so a person asked about it later gives the same answer, and other systems (ties, factions, dislikes) can use it.
- **Many accounts, few places.** History can mention lost villages, battles and heirlooms freely; only some become real places or real items. A named heirloom that does become real is placed as loot where its story left it, so a tale told in a tavern can lead to a ruin with the thing in it.
- **History is just facts** in [Knowledge and News](Knowledge%20and%20News.md), so people talk about it the same way they talk about current events.
- **The world's present is the only thing simulated,** and only lazily (see [Daily Life](Daily%20Life.md#the-settlement-day)).

# Personality and Desires

A person needs enough personality to be told apart and to drive dialog, not a psychology simulation.

- **A few traits from a short list** (honest, greedy, gossip, brave, pious, curious, grumpy, ambitious), two or three each, rolled from the person's seed and weighted by job and class. Dwarf Fortress uses about fifty facets and values; a small list is enough for dialog banks to react to.
- **Desires:** one to three wants, such as a thing (a better tool, a rare dye), a person (a match, revenge on a rival), a place (to see the city, to move away) or an outcome (the bandits gone, the bridge rebuilt). Desires are the main source of generated quests ([Trade and Quests](Trade%20and%20Quests.md)) and answer "what do you want most?" in conversation.
- **Social class** follows Arcanum's idea: one class per person (noble, priest, mage, artisan, merchant, guard, townsfolk, villager, beggar, thief, bandit), which picks the voice of their generated lines.

# Stat Blocks

NPCs use the 5e-style stats the base game already registers ([5e-Style Stats](../Gameplay/Abilities.md#5e-style-stats)).

- **A role picks a stat block:** commoner, guard, veteran, bandit, bandit captain, mage, priest, scout. Scores, health, armor class and abilities are data, drawn within the role's ranges by the person's seed.
- **Bounded numbers** keep NPCs in the same range as creatures in [Combat Numbers](../Gameplay/Abilities.md#combat-numbers).
- **The 5e System Reference Document** is published under CC-BY 4.0, so its stat blocks can be borrowed with credit if wanted; writing our own in the same style avoids even that.

# What Is Saved

## The Case to Plan For

A 10-player server whose players like talking to people, with big cities spanning many chunks and small villages they visit now and then. Over a long world, say 500 hours of play each, with each player changing 20 people an hour (meeting them is a change), and plenty of overlap between players: tens of thousands of changed people, a few in each village and thousands in the busiest city.

| Record | Typical size | Count in that case | Total |
| --- | --- | --- | --- |
| Person overrides (moved, hurt, dead, quest roles, desires met) | 100 to 300 bytes | 20,000 to 60,000 | A few MB |
| Per-player part of a person (met, reaction, up to ten memories) | 50 to 150 bytes per player who met them | 2 or 3 players each on average | A few MB |
| People who arrived at runtime (whole records) | About 1 KB | Hundreds to a few thousand | A few MB |
| Settlement state (last day caught up, stock, budget, events, faction relations) | 1 to 10 KB | Every settlement anyone looked at | A few MB |

That is tens of megabytes at most, a few after compression: small beside the terrain. The problem is not size but **what has to be loaded at once and rewritten after each change**. One KVT per settlement would make a busy city's file a megabyte rewritten on every save, and the whole of it loaded for one conversation.

## People Store

A fourth set of region files beside `regions/`, `entities/` and `factory/` ([Save File Format](../User%20Data/Save%20File%20Format.md#what-is-saved)), `people/`, in the same container: 4 KiB sectors, a location table, Zstandard records, one record per key, written only when changed.

- **The key is a district,** not a chunk. Each settlement's plan already splits it into districts ([Settlements](Settlements.md#what-a-settlement-plan-adds)); a lone place or small village is one district, a large village a few, a town a few to a dozen, and a city of 30,000 about a hundred of a few hundred people each. A district's record is filed under the chunk at its center, the way the factory store files each structure under its origin cell: a storage key only.
- **A district record** holds the changed people whose home is in it (each with their per-player parts, by account id), the people who arrived there at runtime, and the promises made to it ([Promises](#promises-facts-decided-at-runtime)).
- **Each settlement has one summary record** besides its districts: the last day caught up, stock and budget, factions and their relations, recent events. Most systems that look at a settlement from afar (the settlement day, news spread, orders, ties) need only the summary, so catching up a city nobody is in loads no people.
- **Loading:** a district loads when a player comes within its settlement's radius, or when a system asks about one of its people (a conversation about a tie, a quest, a newspaper naming them). It stays while players are near, and unloads, written if changed, after a while without use. In the case above that is a few districts per player at a time, each well under 100 KB.
- **Saving** follows chunks: changed records are written at autosave and on shutdown, under the same crash rules ([Crash Safety](../User%20Data/Save%20File%20Format.md#crash-safety)), each with a format version and upgraded on load.

## Moving and Finding People

- **A person is filed under their current home.** When they move, their record goes to the new district, and the old district keeps a forwarding entry (id to the new district), a few bytes.
- **References carry the place:** a quest, a memory or another person names someone by id and home district. If the record isn't there, the forwarding entry says where it went. No global index of all people is kept, which matches the [Goals](#goals).

## What Lives Elsewhere

| Data | Where | Why |
| --- | --- | --- |
| A player's standing, journal and errands | `players/<account-id>.kvt`, under `mods` | It belongs to the player and is loaded with them |
| Facts still spreading | A small store loaded whole when the world starts, like the factory store | Spread is asked about from anywhere; live facts are few |
| Old facts | Filed by the region they happened in, loaded with nearby districts | Only nearby people still talk about them; most get pruned |
| Promises with only a direction and range | A small list loaded whole | They wait for a site that doesn't exist yet |
| NPC entities near players | `entities/`, as any entity | An entity holds only the person's id and live state (position, health, what it is doing) |

Despawning an entity never loses a person: who they are lives in the person record, and the entity is rebuilt from it.

# Costs

- **Code:** medium. Hash-driven generation is the same technique as features and structures; the tricky parts are ties and promises, which are small but easy to get subtly wrong, so they need tests that generate settlements in different orders and compare.
- **Runtime:** small. A level-1 sketch is under 100 bytes and microseconds to make; a settlement's census is cached like a structure layout. A district's census is a few tens of kilobytes; a whole city of 30,000 would be a few megabytes, but only the districts someone looks at are built.
- **Content:** names (per culture: given names, family names, nicknames), trait and desire lists, household templates, role stat blocks. A few days of data work.

# Open Questions

- **The tie numbers in play:** [How Many Ties](#how-many-ties) gives starting values; whether a third of people having family elsewhere feels right or crowded needs testing.
- **District size in cities:** a few hundred people per district keeps records small; whether city plans already split that finely is for the Networks work.
