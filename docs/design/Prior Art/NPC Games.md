---
status: reference
---

# NPC Games

How six games (and a few others) handle people: generation, relationships, routines, knowledge, dialog and hostility. Research for [People](../People/People.md). Mechanisms are worth borrowing; content isn't.

Some wikis refused automated reading when this was gathered (the Dwarf Fortress and Arcanum wikis), so a few points come from general knowledge of the games and are marked *(unverified)*. Check those before relying on a detail.

# Dwarf Fortress

- **Two kinds of people.** World generation makes *historical figures* with fixed relationships, who persist and turn up in play as migrants, visitors and raiders. Most of a site's population is just counts per race, made into units only when the player's map loads the site; a unit becomes a historical figure when it does something history has to record *(partly unverified)*. Anyone met who wasn't already a figure knows almost nothing about the world.
- **History is simulated** after terrain: civilizations found sites, trade and fight until a chosen year. Every event, from world generation or from play, goes into the same event records, so Legends mode lists the player's deeds alongside the world's.
- **Offloaded sites** keep only abstract state: counts, figures present, structures and owners. Armies travel the world map and their battles are resolved abstractly unless the player is there *(unverified)*. Making world-generation processes run during play was a lot of special work, and some still don't.
- **Knowledge:** each figure keeps a list of places, people and things it has seen or heard of, which is what lets them give directions and form opinions. Rumors start with witnesses and spread through whoever hears them, also off screen. In Adventure mode the player spreads news by talking or boasting.
- **Personality:** about 50 facets, about 30 cultural values, needs with focus levels, and thoughts that become emotions and stress *(unverified numbers)*.
- **Tarn Adams's rules for cheap simulation:** model what the player sees or one layer below; skip, delay or schedule work; flags that tolerate sloppy upkeep; connected-component ids so paths are never searched toward unreachable targets.
- **Pitfalls:** keeping world-generation and play-time logic in step costs a lot; populations of immortals explode over centuries; blank nobodies feel hollow; relations the player can't see are wasted depth; batched world updates cause pauses.

Sources: [Game Developer: optimizing for the Steam release](https://www.gamedeveloper.com/programming/how-tarn-adams-upgraded-and-optimized-dwarf-fortress-for-its-official-steam-release), [Game Developer: the making of Dwarf Fortress](https://www.gamedeveloper.com/design/interview-the-making-of-dwarf-fortress), [Game AI Pro 2, ch. 41](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter41_Simulation_Principles_from_Dwarf_Fortress.pdf), [Rumor](https://www.dwarffortresswiki.org/index.php/Rumor), [Knowledge](https://dwarffortresswiki.org/index.php/Knowledge), [Historical figure](https://dwarffortresswiki.org/index.php/Historical_figure).

# Arcanum

Tim Cain's videos on Arcanum's dialog files, scripting and generated dialog are the main source for [Conversation](../People/Conversation.md). In short:

- **Dialog files were spreadsheets** exported to plain text: a line number separate from the row, male and female text columns for translation, a minimum or maximum intelligence, a test, the line to go to (0 to end, negative to run a script), and a result field of small opcodes run when the line is actually spoken.
- **Generated dialog:** a line could be an opcode (`G:` greeting, `B:` barter, `U:` use skill, `K:` ask, `M:` money, `Q:` quest, `Z:` cast a spell, `X:` mark the map, and others for rumors, training, yes, no and so on) that expanded into a whole subtree from banks written per social class, so a few designers covered a big world.
- **The greeting** ran an ordered list of tests (dead, summoned associates, visible spells, nakedness, barbarian armor, then reaction and first meeting), each skippable or overridable, and was the main source of the game's reactivity.
- **Quests** had states unknown, mentioned, accepted, achieved, completed, completed by another, and a botched flag that can be cleared again.
- **Scripting** (Sock Monkey): every line a condition or an action picked from menus; attachment points (use, pick up, wield, buy) where a script returns "handled" or "do the default".

From other sources:

- **Reaction:** each NPC's reaction to the player starts from appearance, prejudice, alignment and earned reputations, and moves with dialog, gifts and charm. It gates dialog, prices and followers. Players found the formula's special cases confusing and the effect easy to miss.
- **Reputations** are sticky labels earned by deeds, each liked or disliked by certain groups, separate from the drifting alignment.
- **Newspapers** sold in cities print headlines from world events and quest outcomes, with different headlines for different outcomes, a day or more after the event *(timing unverified)*. They are kept as items. They were among the least noticed features, so news has to show up where players already look.

Sources: [Newspapers](https://arcanum.fandom.com/wiki/Newspapers), [Statistics](https://arcanum.fandom.com/wiki/Statistics), [Terra Arcanum character library](https://terra-arcanum.com/library/character.php).

# Shadows of Doubt

- **Everyone has a paper trail:** home, job with shifts at a real address, favorite places, friends, partners, enemies, fingerprints, and *(unverified)* passcodes, address books, call logs and receipts. Any citizen can become a lead.
- **AI:** a precomputed daily routine was replaced with goals driven by needs, because a fixed routine couldn't absorb interruptions. The city simulates a day ahead before play.
- **AI level of detail:** citizens near the player who need attention update often; about 95% are cheap at any moment. A community mod found that about 1,900 far citizens can switch actions on the same frame (shift change) and stall for about 110 ms, and spreads the work under a per-frame budget.
- **Witnesses** remember people they know or who looked out of place, and forget over time.
- **Murders aren't written:** the simulation is tuned so a killer acts, and the clues are what it leaves behind.
- **Pitfalls:** saving every object is painful (save only changes); shift-change spikes; stiff AI up close.

Sources: [DevBlog 15](https://colepowered.itch.io/shadows/devlog/78044/shadows-of-doubt-devblog-15-moving-in-the-citizens), [DevBlog 10](https://colepowered.com/?p=34184), [DevBlog 23](https://colepowered.itch.io/shadows/devlog/189689/shadows-of-doubt-devblog-23-generating-citizens-part-1), [DevBlog 30](https://colepowered.itch.io/shadows/devlog/354045/shadows-of-doubt-devblog-30-the-top-shadows-of-doubt-development-challenges-part-i), [performance mod](https://thunderstore.io/c/shadows-of-doubt/p/Adronyus/SOD_Performance/).

# Baldur's Gate 3

- **Dialog is a node graph** with conditions (flags scoped globally, per character, per dialog, and tags) and effects on each node; roll nodes with a skill, DC and success and failure branches; passive rolls that reveal an extra line; jumps and aliases that reuse lines.
- **Tagged options:** race, class, background and state (a disguise, wild shape, Speak with Animals or with the dead) unlock lines shown with a prefix.
- **Visible d20 rolls** against a shown DC, with bonuses that can be added; failing goes somewhere.
- **Crime through witnesses:** owned items and areas are marked; only witnessed crimes count; some witnesses only dislike you, others fetch guards, who search for a while and give up; caught, you can pay, return items, go to jail, fight, or talk your way out with a check. A status that outlived its witnesses was a known bug.
- **Attitude per trader and per party member** moves prices with persuasion.
- **Pitfalls:** hand-written reactivity costs enormous amounts of writing; per-character attitude confused players; hidden passive rolls are never seen.

Sources: [Dialogue files tutorial](https://wiki.bg3.community/Tutorials/dialogue-files-tutorial), [Dialogue](https://bg3.wiki/wiki/Dialogue), [Crime](https://bg3.wiki/wiki/Crime), [Attitude](https://bg3.wiki/wiki/Attitude), [Trading and item pricing](https://bg3.wiki/wiki/Trading_and_item_pricing).

# Neverwinter Nights

- **The conversation editor:** a tree of NPC entries and player replies, with links to reuse nodes. Each node has a *Text Appears When* condition script and an *Actions Taken* script. Among sibling NPC entries the first whose condition passes is spoken, so they are ordered most specific first with a fallback last. Replies are filtered one by one. Tokens like the player's name, race and class fill authored lines.
- **Reputation** runs 0 to 100 (hostile to 10, friendly from 90), per faction and per person. The standard factions are hostile, commoner, merchant and defender; defenders fight whoever attacks commoners or merchants.
- **Day and night by naming convention:** waypoints tagged `WP_<tag>_NN` (day route), `WN_<tag>_NN` (night route), `POST_<tag>` and `NIGHT_<tag>` (posts). Cheap to author for many NPCs.
- **Areas run AI only when a player is there**, and persistent-world servers spawn people when an area is entered and remove them when it empties.
- **Pitfalls:** heartbeat AI wastes time on servers; low AI in empty areas left people in the wrong place on arrival; faction reputation shared by all players needs a personal layer in multiplayer.

Sources: [Conversation editor](https://nwn.wiki/x/E4aiAw), [Reputation](https://nwn.fandom.com/wiki/Reputation), [walk waypoints](https://forums.beamdog.com/discussion/68710/ai-fix-creatures-wander-during-the-day-and-go-to-nighttime-posting).

# Caves of Qud

Fixed world map with procedural areas, made by a small team that leans on generation for history, villages, factions and knowledge.

- **History as accounts, not a process.** Five past rulers (sultans) each get about a dozen events from a pool (19 event kinds, 10 themes called domains at the time of the paper). Events are picked with no causal logic; the cause is made up afterward from the ruler's state (allies, profession, domains), and if nothing fits, the event adds the state it needs, which later events can cite. A small shared state is what makes the events read as a story. Each event writes one text, a *gospel*, from a JSON replacement grammar with path queries into vocabulary per domain, written to keep one voice.
- **Where history shows up:** shrines, paintings and engravings made when an area is first explored, each showing one gospel; NPCs trading them; the journal sorting collected gospels into a biography. Most generated places never appear; only some become physical sites, and named items from history become real loot where the story left them.
- **Villages:** generated per world, each with two history events, which decide its government (a mayor, a parliament, anarchy), residents, buildings, a skill it teaches, a signature recipe, and (1 in 20 per event) whether it was abandoned, leaving clues. Fixed roles: mayor, warden, merchant, tinker, apothecary, and a quest giver. Each village is its own faction. Dialog tokens like the village's sacred thing let generated villagers talk about their own values. Village details beyond this are in a GDC talk not read here *(partly unverified)*.
- **Factions and reputation:** one number per faction; thresholds decide who attacks on sight, who leaves you alone, and where you are welcome, combined with each creature's *demeanor* (docile, neutral, aggressive). Worn items count (pelts of a faction's kind). Temporary hostility cools down. Notable creatures are liked or hated by factions, each with a generated reason ("sheltered them in a storm"), which sets what helping or killing them does.
- **The water ritual:** with a notable creature, sharing water opens a menu paid in reputation: buy secrets, sell secrets the faction cares about, recruit a follower, learn a skill or recipe. Knowledge, reputation and conversation become one economy. Breaking a bond costs standing with everyone.
- **Secrets and the journal:** locations, histories, gossip, recipes and the player's own chronicle, one journal tab each plus quests. Factions have lists of what they share and what they want to learn, and pay most for gossip about themselves. Each secret can be sold once. The player's deeds get a formal line for village murals.
- **Conversations:** XML nodes with several text variants picked among those whose conditions pass; choices with predicates (has quest, has item, reputation at least, time) and actions (start or finish quest, give or take items, set state). Everything inherits a base conversation with trade and the ritual, and files merge by id. Newer versions register predicates and actions from code.
- **Quests:** fixed ones plus generated village quests from six templates (recover an item, a plot, a shrine, a pilgrimage, find a place near or in a direction from a landmark) that point at lairs and historic sites other systems made. Rewards: village reputation plus a choice of one of three from a pool scaled by tier.
- **Trade:** fresh water is money. Prices come from a social stat plus reputation, both ways. Recipes are consumable data disks sold by tinkers, also found and given as rewards.
- **World:** zones are built on first visit, then saved; a zone left alone is frozen and nothing in it acts; time-based changes are worked out when it thaws.
- **Pitfalls:** frozen and live zones disagreeing causes bugs; prices can be pushed nearly to free and merchants have endless money; six quest templates get repetitive; made-up causes must be written back into state or they contradict themselves; reputation, secrets and the ritual all assume one player.

Sources: [Subverting historical cause and effect (FDG 2017)](https://pcgworkshop.com/archive/grinblat2017subverting.pdf), [GDC: Procedurally Generating History](https://gdcvault.com/play/1025379/Procedurally-Generating-History-in-Caves), [Unity: systems-driven design](https://unity.com/resources/systems-driven-design-in-caves-of-qud), [Water ritual](https://wiki.cavesofqud.com/wiki/Water_ritual), [Reputation](https://wiki.cavesofqud.com/wiki/Reputation), [Villages](https://wiki.cavesofqud.com/wiki/Villages), [Village quest](https://wiki.cavesofqud.com/wiki/Village_quest), [Secrets](https://wiki.cavesofqud.com/wiki/Secrets), [Journal](https://wiki.cavesofqud.com/wiki/Journal), [Modding: Conversations](https://wiki.cavesofqud.com/wiki/Modding:Conversations), [Trading](https://wiki.cavesofqud.com/wiki/Trading), [World generation](https://wiki.cavesofqud.com/wiki/World_generation).

# Others

- **Ultima VII:** each NPC has a list of timed activities by game hour; people of one class share schedules with their own home and workplace. Off-screen people are placed at their scheduled spot when their area loads. [NPC schedules](https://lycaeum.ultimacodex.com/npc-schedules/).
- **Oblivion and Skyrim:** prioritized AI packages with time windows; full AI near the player, coarse processing for persistent people elsewhere, a cap on how many get full AI. Skyrim's Radiant quests fill roles (giver, target, place) from what exists when the quest starts. [Radiant](https://en.uesp.net/wiki/Oblivion:Radiant), [Package](https://cs.uesp.net/wiki/Package).
- **Daggerfall:** prefab town blocks, generic townsfolk who give rumors and directions, guild quests whose people and places are filled from what exists, reputation per social group. [Quests](https://en.uesp.net/wiki/Daggerfall:Quests).
- **Mount & Blade:** parties are tokens on the world map, fights away from the player are auto-resolved, personal relations from -100 to 100. *(unverified)*
- **Kenshi:** full AI only near the player's squads; towns change state when key people die. *(unverified)*
- **Starsector:** fleets are routes that become real fleets only when needed, placed at a plausible point along the route. [API docs](https://www.fractalsoftworks.com/starfarer.api/com/fs/starfarer/api/impl/campaign/fleets/package-summary.html).
- **Ultima Ratio Regum:** nations, religions and their art are generated up front as data; people, interiors and books are made when first seen. *(unverified)*

# Patterns

| Problem | Pattern | Seen in |
| --- | --- | --- |
| Too many people | Counts until loaded; detail when seen; persistent once notable | Dwarf Fortress, Ultima Ratio Regum |
| History | Simulate it (expensive, global) or generate events and explain them backwards (cheap, local) | Dwarf Fortress, Caves of Qud |
| Quests in a generated world | Templates whose roles are filled from what exists at the start | Daggerfall, Skyrim |
| Moving groups off screen | Routes or tokens, placed along the route when needed | Starsector, Mount & Blade |
| Knowledge | Per-person lists; rumors through carriers; memory biased to the familiar and fading | Dwarf Fortress, Shadows of Doubt |
| Knowledge as currency | Typed secrets in a journal; factions pay standing for what they want to hear | Caves of Qud |
| Settlement identity | A few history events decide government, values, specialty, abandonment | Caves of Qud |
| Readable sides | Notables liked or hated by factions, each with a stated reason | Caves of Qud |
| Broadcast news | Dated papers or boards that lag events; the same for every player | Arcanum |
| Dialog | Node tree; condition and action per node; first passing NPC line wins; tokens; tagged variants; roll nodes | Neverwinter Nights, Baldur's Gate 3, Arcanum |
| Generated dialog | Opcodes that expand into subtrees from banks by class | Arcanum |
| Routines off screen | Work out where they should be now when the area loads, never run low AI that drifts | Ultima VII; Neverwinter Nights as the warning |
| Spikes | Stagger schedule changes across frames under a budget | Shadows of Doubt |
| Hostility | Role factions with guards defending civilians; per-player reaction on top of faction standing; crimes only through witnesses | Neverwinter Nights, Baldur's Gate 3, Arcanum |
