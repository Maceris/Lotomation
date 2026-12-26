---
status: idea
---

# People

A plan for populating Lotomation's world with human NPCs: settlements from cities to hunting cabins, people with homes, jobs, routines, families and grudges, who talk, trade, give errands, remember the player and know some things about the world but not everything. This note is the overview: what it would take, what it costs, and in what order. The details are in the notes beside it:

| Note | Covers |
| --- | --- |
| [Settlements](Settlements.md) | Kinds of places, what a settlement plan adds for people, navigation, players changing settlements |
| [Population](Population.md) | Levels of detail, households, relationships, ties between settlements, promises, what is saved |
| [Daily Life](Daily%20Life.md) | Routines, simulation levels, the settlement day, jobs, desires, AI |
| [Conversation](Conversation.md) | Dialog files, generators, the greeting, reaction, checks, barks, authoring |
| [Knowledge and News](Knowledge%20and%20News.md) | Facts, how news spreads, rumors, memory of the player, newspapers |
| [Factions and Hostility](Factions%20and%20Hostility.md) | Factions, the hostility rule, crime and witnesses, death |
| [Trade and Quests](Trade%20and%20Quests.md) | Trade, settlements as factory customers, errands |
| [NPC Games](../Prior%20Art/NPC%20Games.md) | Research: Dwarf Fortress, Arcanum, Shadows of Doubt, Baldur's Gate 3, Neverwinter Nights, Caves of Qud and others |

This answers the open question in [Story](../Story.md#a-native-civilization), "is the planet already inhabited?", with a way to do it, if the answer is yes.

# Is It Reasonable?

Yes, if it is built in steps that each stand on their own, and if it is accepted that writing (dialog banks) and building templates are as big a cost as the code.

**What makes it fit:** the engine's rules already point this way.

- **World generation is pure and lazy.** Sites, roads and cities are planned on coarse grids and expand only where chunks need them ([Features and Structures](../World%20Generation/Features%20and%20Structures.md)). People can be generated the same way: from the seed, per settlement and household, saved only once changed. A cousin in a city that was never generated can be known by name, because the pair of towns, not either town, owns the tie ([Ties Between Settlements](Population.md#ties-between-settlements)).
- **Results must not depend on what is loaded** ([Gameplay](../World%20Generation/Cubic%20Chunk%20Generation.md#gameplay-server)). Routines as a function of the clock follow the same rule, and avoid the classic failure of people found in the wrong place when the player arrives.
- **Abilities already planned for NPCs:** one intent path for players and AI, 5e ability scores with charisma set aside for conversations, side-effect-free expressions that make good dialog conditions ([Abilities](../Gameplay/Abilities.md)).
- **Characters, fake players and the command-frame simulation** already draw and move many characters; NPCs are a new driver for the same entities.

**What makes it hard:**

- **Navigation in a world players dig up.** Voxel games' NPCs are known for getting stuck. Paths follow the blocks across the loaded area ([Navigation](../Simulation/Navigation.md)), so a door walled off or a street dug out is just a new route, or none.
- **Content volume.** Arcanum's reactivity came from banks of lines by social class and reaction, and Baldur's Gate 3 shows how far hand-writing scales. A first version can be small, but a thin one feels hollow, which [Story](../Story.md#a-native-civilization) already warned about.
- **It is a second game.** The factory is the game ([Design Pillars](../Design%20Pillars.md)); people must feed into it (customers, suppliers, knowledge of ruins and magic) or they compete with it for attention and development time.

# How It Fits Together

| Layer | Pure, from the seed | Saved when changed | Simulated |
| --- | --- | --- | --- |
| Places | Sites, plans, districts, plots, anchors, cultures | Chunks players changed | No |
| People | Households, sketches, persons, ties, history | Overrides, promises, newcomers | No |
| Time | Schedules: where everyone should be now | Timed exceptions | Daily steps per settlement, caught up when looked at |
| Near players | (nothing) | Entities in `entities/` | Active AI within a budget |
| Knowledge | Generated facts, how far each has spread | Facts from play, memories of the player | No: reach is computed |
| Dialog | Files, banks, generators | Flags, quest states, reaction | No |

The rule throughout: **generate everything that can be generated, save only what play changed, and simulate only near players.** It is the same rule as chunks, applied to people.

# Features

| Feature | In short | Note |
| --- | --- | --- |
| Settlements | Cities, towns, villages, hamlets, lone places, camps, with anchors for beds and workstations | [Settlements](Settlements.md) |
| People with levels of detail | Counts, sketches, persons, changed people; ids from hashes | [Population](Population.md#levels-of-detail) |
| Families and local ties | Made by households and workplaces so both ends agree | [Population](Population.md#relationships) |
| Ties between towns | Owned by the pair of sites, known before either is built | [Population](Population.md#ties-between-settlements) |
| Promises | Runtime facts about places not yet generated | [Population](Population.md#promises-facts-decided-at-runtime) |
| Routines | Day blocks from job, traits and culture; position from the clock | [Daily Life](Daily%20Life.md#routines) |
| Simulation levels | Active, scheduled, abstract | [Daily Life](Daily%20Life.md#simulation-levels) |
| The settlement day | Newcomers, deaths, moves, raids, caught up on demand | [Daily Life](Daily%20Life.md#the-settlement-day) |
| Jobs and desires | What people do and want; desires make quests | [Daily Life](Daily%20Life.md#jobs) |
| Dialog files | Arcanum-style lines with conditions, checks and actions | [Conversation](Conversation.md#lines) |
| Generated dialog | `@greeting`, `@barter`, `@rumor`, `@quest` and more, from banks | [Conversation](Conversation.md#generators) |
| The greeting | Ordered tests: the most remarkable thing about the player opens the talk | [Conversation](Conversation.md#the-greeting) |
| Reaction | -100 to 100 per person per player, seven bands | [Conversation](Conversation.md#reaction) |
| Checks | Visible d20 rolls against a DC, seeded | [Conversation](Conversation.md#checks) |
| Barks | Lines floated over heads | [Conversation](Conversation.md#barks) |
| Facts and spread | News moves along roads, and between towns and cities by the post; who knows is computed | [Knowledge and News](Knowledge%20and%20News.md) |
| Rumors | Facts that distort as they travel | [Knowledge and News](Knowledge%20and%20News.md#rumors) |
| Newspapers and notice boards | Arcanum-style papers from the facts that reached a town | [Knowledge and News](Knowledge%20and%20News.md#newspapers) |
| Factions and standing | Settlements, polities, guilds, families, outlaws | [Factions and Hostility](Factions%20and%20Hostility.md#factions) |
| Hostility rule | Peaceful, provoked (default), hostile | [Factions and Hostility](Factions%20and%20Hostility.md#hostility) |
| Crime | Only through witnesses | [Factions and Hostility](Factions%20and%20Hostility.md#crime) |
| Trade | Barter, prices from need and reaction, stock by the day, saturation, the settlements' gold | [Trade and Quests](Trade%20and%20Quests.md#trade) |
| Settlements as customers | Orders, delivery depots, building for towns | [Trade and Quests](Trade%20and%20Quests.md#the-factory-as-a-supplier) |
| Errands | Arcanum's quest states; templates filled from people, ties and facts | [Trade and Quests](Trade%20and%20Quests.md#quests) |
| Followers | Hire or recruit; keep close, spread out, wait, leave | [Daily Life](Daily%20Life.md#ai) |

# World Options

People are optional, like combat. A world's settings decide:

| Setting | Values | Default |
| --- | --- | --- |
| `settlements` | `none`, `sparse`, `normal`, `dense` ([Spacing](Settlements.md#spacing)) | `normal` |
| `npc_hostility` | `peaceful`, `provoked`, `hostile` | `provoked` |
| `settlement_protection` | `none`, `reactive`, `protected` | `reactive` |

`settlements: none` keeps the premise of being alone on the planet. [Story](../Story.md#a-native-civilization)'s middle grounds map onto these: "few and far" is `sparse`, with no cities at all, or `normal`, whose cities are hours apart on foot, and "met late" could hold settlements back until the Veil reaches them, by making them appear only past a distance or a tier.

# Shared With Text Commands

A text-command interface is planned separately: the player types what they want ("open that chest", "light the scraps with the torch", "Bob, bring me 20 copper ingots"), a parser turns it into an intent, and data rules keyed on tags, materials and states decide what happens. To make sense of a command it has to ask the world much of what people need to ask to notice and react to a player, so both should sit on **one layer of world queries** in Factory, settled before either is built.

| Query | For text commands | For people |
| --- | --- | --- |
| **Perception:** can this actor see, hear or smell that, by distance, line of sight, light, and what sight, sound and smell pass through | What the player can refer to | Who witnesses a crime ([Crime](Factions%20and%20Hostility.md#crime)), whether a guard hears a smash around the corner, what a greeting or bark can comment on. A dark alley hides a theft the same way it hides a noun |
| **Who an event reaches** | The scope for reactions | The witness list, for crimes and for barks |
| **Ownership** | "his sword", "Gorm's mug" | Theft and vandalism; settlement plots already know whose each block is ([When Players Change a Settlement](Settlements.md#when-players-change-a-settlement)) |
| **Effective tags, materials and states** | Adjectives ("the lit lamp"), whether an action makes sense | Greeting tests (soot, heavy armor, a drawn weapon), what someone dislikes, barks about something burning |
| **What is held and worn** | "my", "take all" | What the player wears and carries ([The Greeting](Conversation.md#the-greeting)) |
| **Value** | Trade | A merchant noticing a fine sword, a bandit picking a target |
| **Knowledge:** what an actor knows, and whose name they know | Hiding unknown things; naming someone only once their name is learned | The reverse: a person calls the player "stranger" until introduced. Talking about absent things ("ask the bartender about the stolen ring") is the **Ask about** menu ([What the Player Says](Conversation.md#what-the-player-says)), filled from the Journal |
| **Salience:** last mentioned, touched or moved | Pronouns, breaking ties | What a bark is about: the thing the player just picked up, broke or put down |
| **Known places and descriptions** ("the nearest furnace", a landmark) | Places to go, things to find | Directions and map marks ([What People Know About Places](Knowledge%20and%20News.md#what-people-know-about-places)), from the same registry of named places |
| **Out of place:** a thing that doesn't belong where it is | Layers of an `examine` description | A bark or a greeting about it |

## What Else Is Shared

- **One stream of action events.** Every action a player takes, clicked or typed, emits a structured event: the action, who and what it involved, what happened, where and when, with a loudness and a manner. Each reaches the active people who can perceive it, who may bark, react or become witnesses, and a notable one becomes a fact ([Facts](Knowledge%20and%20News.md#facts)).
- **Barks and reactions are rules in the same engine.** A rule matches an event by action, by the tags, material or owner of what was acted on, and by the speaker's traits and job, and the most specific rule wins: "Hey! That's mine!" for breaking something the speaker owns, a smith's own line over a townsperson's, a townsperson's over the default. Writers add jokes keyed on pairs of tags as data.
- **Manner feeds noticing.** Smashing is loud and reaches farther; sneaking is a Stealth check against each person's passive Perception, deciding who becomes a witness.
- **One intent format.** The social intents (ask about, tell about, give, show, insult, persuade, intimidate, each with its 5e skill) are the conversation's intents, so picking from a menu and typing build the same thing. Orders to people ("orc, take the axe", "Bob, wait here") are the follower commands ([AI](Daily%20Life.md#ai)), and the person's own rules decide whether to obey.
- **One message format,** with the same register, forms and agreement ([Forms and Agreement](Conversation.md#forms-and-agreement)).

## Where They Differ

- **The parser runs on the client,** against the player's own view (the crosshair is "that"), and sends the server an intent. The server checks it, then drives the player's character through it with ordinary inputs, the way it drives a [bot](../Simulation/Command%20Frames.md#fake-players), until it is done or the player presses a key to take back control. People's perception runs only on the server and must be deterministic. So the layer is one interface with a server implementation that the check, the driving and people all use.
- **A player's command is always obeyed if it can be; a person's may be refused.** Both then run through the same planner (walk, chop, collect) and the same navigation, so a job a player can give their own character is one a follower can do.
- **The player's knowledge is stored, people's is mostly computed** ([Who Knows What](Knowledge%20and%20News.md#who-knows-what)). One query answers both: from the Journal for a player, from a person's short stored list plus how far a fact has spread for a person.
- **Cost:** people's perception runs only for the active people ([Simulation Levels](Daily%20Life.md#simulation-levels)), and only when an event happens near them. Nothing polls every person against every thing.

# Where the Code Lives

Following [The Base Game](../User%20Data/Mods.md#the-base-game): the mechanisms (population generation, schedules, the dialog engine, facts, factions, trade) are engine, in Factory-Core and Factory-Server or a plugin of their own beside them, with no names, lines or buildings. Cultures, banks, dialog files, templates, stat blocks and quest templates are content in the Lotomation plugin's data, so a mod can add a culture or replace the people entirely.

# Costs

Rough sizes, in full-time weeks for one developer, to compare parts against each other rather than to schedule by. They assume the worldgen Networks and city work in [Features and Structures](../World%20Generation/Features%20and%20Structures.md#order-of-work) is done separately, since it is planned anyway.

| Part | Code | Content | Runtime | Risk |
| --- | --- | --- | --- | --- |
| NPC entity, appearance from generated designs, AI driver on intents | 2 to 3 | Generated clothing and looks per culture | Bounded by the active budget | Low |
| Navigation: block paths across the loaded area, broken routes | 3 to 5 | Doors and anchors in templates | Moderate; cached per chunk | **High** |
| Animation set: sit, sleep, work loops, eat, gesture, cower, combat | 1 to 2 (code) | **Large**: many clips | Skinning cost per active person | Medium |
| Population: levels, ids, households, overrides, ties, promises | 3 to 5 | Names, traits, desires, households | Small | Medium (order-independence bugs) |
| Settlement hooks: anchors, census, cultures | 2 to 4 | **Large**: building templates with anchors | As structures | Medium |
| Routines, simulation levels, spawning, the settlement day | 3 to 5 | Schedules per job and culture | Small, with staggering | Medium |
| Dialog engine, panel, expressions, actions, checks, barks | 3 to 4 | Authored dialog per job and culture | Small | Low |
| Generators, banks, the greeting | 2 to 3 | **Largest**: thousands of bank lines | Small | Low code, high content |
| Dialog editing on the graph editor: many-link inputs, pins per node, values on pins, condition and action nodes, text panel, outline, checker, preview | 7 to 10 | | | Low |
| Facts, spread, rumors, memory, newspapers, notice boards | 3 to 4 | Templates per fact kind, headlines | Small | Medium |
| Factions, hostility, crime, guards, NPC combat AI | 3 to 5 | Stat blocks, crime lines | Moderate in fights | Medium |
| Trade, stock, prices, saturation | 2 to 3 | Item values, settlement needs | Small | Low |
| Errands: states, templates, roles | 2 to 4 | Quest templates and their banks | Small | Medium |
| Orders, delivery depots, building for settlements | 2 to 4 | Orders per settlement kind | Small | **High** (balance) |
| **Total** | **about 40 to 62** | **Comparable to the code** | | |

**Memory and CPU:** a sketch is under 100 bytes and a district's census a few tens of kilobytes, made only when someone looks there; a city of 30,000 is about a hundred districts, rarely more than a few of them made at once. Changed people are hundreds of bytes to a few kilobytes each and grow only with play. The real runtime cost is the active budget (say 64 to 128 people with AI, pathing and skinned drawing), which the fake-player crowd test can measure before any of this is built.

# Steps

Each step is playable on its own and a reasonable place to stop. Each one's checks run headless with the `-Dikala.test.script` hook, like the rest of the game.

1. **Lone people.** One hermit, trader or hunter in a cabin template: entity, generated look, stand-and-idle AI, conversation engine with authored lines and a few generators (`@greeting` with reaction and first meeting only, `@barter`, `@bye`), trade. Tests whether talking to people feels right in Lotomation at all, for the smallest cost. Matches the "few and far" option in [Story](../Story.md#a-native-civilization).
2. **Hamlets and villages.** Population levels and households, anchors, day and night routines with the scheduled level and spawning, navigation, saved overrides, the full greeting, barks, followers.
3. **Knowledge.** Facts, spread, `@ask`, `@directions` and `@mark`, rumors, memory of the player. Villagers point the way to ruins and know who the player is.
4. **Towns and roads** (with Networks). Ties between settlements, promises, factions and standing, notice boards, errands, newspapers in towns with printers, orders and delivery depots.
5. **Cities and conflict.** Cities expanding in levels, the settlement day, bandit camps, crime and witnesses, guards, NPC combat.

Steps 1 and 2 cost roughly a third of the total and answer most of the question of whether people belong in Lotomation.

# Decided

- **Nothing is only available from people.** Vendors sell convenience at a price; every item they offer exists somewhere in the world, and intangible rewards must also come from another mechanic ([Nothing Only From People](Trade%20and%20Quests.md#nothing-only-from-people)).
- **Errands go in the quest book,** in their own tab ([In the Quest Book](Trade%20and%20Quests.md#in-the-quest-book)).
- **The player picks short intents,** in nested menus (Ask about… → a topic, with Never mind), and the person's answer carries the voice ([What the Player Says](Conversation.md#what-the-player-says)).
- **No female-variant lines:** each language picks its forms by rules from speaker, listener, register and grammar ([Forms and Agreement](Conversation.md#forms-and-agreement)).
- **Errands are shared by a party** of teammates: shared progress, and a reward for each member ([States](Trade%20and%20Quests.md#states)).
- **Settlements use gold (gp),** earned only from people; the factory has no money and nothing converts to gold, so automation can't make trade pointless ([Gold](Trade%20and%20Quests.md#gold)).
- **Standing is per player,** and teammates' standing moves by a discounted share of each change ([Factions](Factions%20and%20Hostility.md#factions)).
- **Industry isn't a crime:** individuals may mind a works near them, factions don't ([Industry](Factions%20and%20Hostility.md#industry)).
- **No prisons:** the punishment is hostility, fear and refusal to talk or trade; fines raise standing back to where it recovers on its own ([Crime](Factions%20and%20Hostility.md#crime)).
- **The factory makes the news through progress:** breaking into a new tier is a notable fact; ordinary building isn't ([Facts](Knowledge%20and%20News.md#facts)).
- **Old, low-weight facts are pruned** once they have faded everywhere ([Pruning](Knowledge%20and%20News.md#pruning)).
- **Adults only, and nobody ages.** No children; apparent age is fixed; settlements refill with adult newcomers ([Adults Only](Population.md#adults-only)).
- **Ties are few, as in life:** about one adult in three has someone elsewhere, mostly in the nearest town or villages, and every notable has at least one ([How Many Ties](Population.md#how-many-ties)).
- **Settlement spacing is set by travel on foot:** `none`, `sparse` (no cities, towns 15 to 30 km apart, villages 4 to 8 km), `normal` (villages 2 to 4 km, towns 5 to 10, cities 15 to 30, so a town is about 20 minutes' run and a city about an hour) and `dense` (villages and towns about twice as close, cities 10 to 20 km). Villages hold 100 to 500 people, towns 1,000 to 3,000 and cities 10,000 to 30,000, across up to 1.5, 2 and 6 km with their fields and outskirts. Rare underground and floating-island settlements stand apart from the road network. Settlements never grow on their own ([Spacing](Settlements.md#spacing)).
- **People are saved per district** in a `people/` region store, with a summary record per settlement ([What Is Saved](Population.md#what-is-saved)).
- **News between towns and cities travels by the post,** a network that is part of the world, not built by the player ([The Post](Knowledge%20and%20News.md#the-post)).
- **`settlements` defaults to `normal`:** people are part of a normal world; `none` and `sparse` stay as options ([World Options](#world-options)).
- **Settlements are entirely data:** settlement kinds, plans, buildings and their parts, which rooms hold what, furniture and the loot tables of containers are all worldgen data; code only registers the types they combine ([Cultures](Settlements.md#cultures)).
- **Important people aren't protected:** their errands can be botched or turned in to someone else, and leaders are replaced ([Death](Factions%20and%20Hostility.md#death)).

# Decisions Needed

- **Is the planet inhabited?** ([Story](../Story.md#open-questions)). This plan assumes yes, as a world option.
- **Day length:** a 60-minute cycle with 45 minutes of daylight is proposed ([Day Length](Settlements.md#day-length)); it is a decision for the whole game.
- **Top speed:** how fast players, vehicles and falls can go, from how fast chunks stream ([Settlements](Settlements.md#open-questions)).
- **Engine plugin or Factory-Core:** whether the people mechanisms are their own plugin.
