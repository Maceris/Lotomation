---
status: idea
---

# Knowledge and News

What people know about the world, the player and each other, how news travels, and the newspapers. Part of [People](People.md).

**Core rule: nobody is omniscient, and knowledge is mostly computed, not stored.** A fact starts somewhere and spreads outward over days along roads and through newspapers. Whether a person knows it is worked out when asked, from how far it has spread, who they are and a hash, so a city of 30,000 doesn't keep 30,000 copies of every rumor.

# Facts

A **fact** is one thing that is true (or believed) about the world.

| Field | Meaning |
| --- | --- |
| `id` | From what made it: `hash(site, day, event)` for generated ones, a saved id for runtime ones |
| `kind` | Registered kinds: crime, death, arrival, marriage, raid, deed, discovery, disaster, construction, trade, history, quest |
| `subjects` | Who and what it is about: people (by id), the player, a settlement, a faction, a place |
| `where`, `when` | The place and day it happened |
| `weight` | How notable it is, which sets how far and fast it spreads |
| `truth` | True, or a distortion of another fact, for rumors |

Facts come from:

- **History,** rolled from settlement seeds ([History](Population.md#history)): never stored.
- **The settlement day** ([The Settlement Day](Daily%20Life.md#the-settlement-day)): stored only if someone was changed by it.
- **The player:** killing a bandit leader, saving someone, a crime that was seen, finishing a quest, building something visible from a town (a tower on the skyline, a smoking factory, a bridge over the river), a huge explosion. Stored.
- **The player's progress:** breaking into a new tier ([Tiers](../Gameplay/Tiers.md)) is a notable deed, weighted by how far into the game it is, and happens where the player's works are. It is how the factory gets into the news: told plainly near home ("the engineer up the valley has a steam engine running"), and as a rumor farther off ("strange lights in the hills"). Ordinary building isn't news; only what is visible from a town is, as above.
- **Quests and scripts,** which can declare facts.

# Who Knows What

Three ways to know a fact:

1. **Being there.** People who witnessed it, are its subjects, or were told by the player directly. Stored on the person, in a short list.
2. **Word of mouth.** Computed: see below.
3. **Their job.** Innkeepers and merchants hear more, priests know history, guards know crimes, couriers know the roads, scholars know old things. A job widens what reaches someone.

## Spread

A fact's **reach** at a settlement is a number from 0 to 1 that grows with time:

- It starts at 1 where the fact happened and grows outward along the road graph ([Networks](../World%20Generation/Features%20and%20Structures.md#networks)) at a speed set by its weight and the roads: a few kilometers a day for gossip, much faster where a newspaper prints it.
- It fades with distance and with time: a village fire is talked about next door for a week and never reaches the city; a dragon slain is known across the region in a month and remembered for years.
- **A person knows the fact** if `reach(fact, settlement, day) > hash(person, fact)`, moved by their traits (a gossip knows more, a recluse less) and their job. Because the hash is fixed, the same people know it every time anyone asks, and more of them as it spreads.

This needs nothing stored per person, and nothing is computed until someone is asked. Dwarf Fortress spreads rumors between individuals; doing it per settlement is what keeps it lazy.

## The Post

News also travels between towns and cities by a network that is part of the world, not something the player builds: couriers, mail coaches, messenger birds, or a culture's magic (sending stones, a speaking flame), by culture data ([Cultures](Settlements.md#cultures)).

- **Towns and cities have a post;** villages don't. The posts are linked along the road graph, the cities to each other and each town to its nearest city.
- **A fact that reaches a post** jumps along the links at the post's speed, much faster than gossip, and starts spreading by word of mouth again from each post it reaches. So big news reaches every city in a region in a day or two, and their villages some days later.
- **Weight still decides:** the post carries what its town talks about, so a village fire stays local, while a raid, a slain dragon or the player's new tier travels.
- **Newspapers ride it:** a city's paper is carried along its post's links ([Newspapers](#newspapers)).
- **It is lazy like the rest:** reach along the post is the same kind of function as reach along roads, with fewer, faster edges.

## Rumors

- **Facts distort as they spread.** Each hop along the road graph may turn a fact into a rumor: the place drifts, the number of bandits grows, the culprit becomes someone else. The distortion comes from `hash(fact, hop)`, so everyone in one town hears the same wrong version.
- **People pass on what they know, not what is true.** Directions from a rumor can be wrong; a quest can start from a false lead.
- **The player can tell people things,** true or false, which puts the fact in that person's own list and makes it spread from there.

## What People Know About Places

- **Their own settlement:** everything public.
- **Tied and nearby settlements:** name, direction, rough distance, what they are known for.
- **Farther away:** vaguely: "somewhere north, past the mountains". Directions and map marks ([Generators](Conversation.md#generators)) use this, so a hunter marks a ruin exactly while a baker only points.
- **Places nobody knows** stay unknown; the player finds them first and can become the source of that knowledge.

# Memory of the Player

Each person who has met a player keeps, per player:

- Whether and when they met, and how often.
- Their reaction ([Reaction](Conversation.md#reaction)).
- A few notable memories: what the player did to or for them, gifts, promises, insults, crimes they saw. Old minor ones fade; the list stays short (under ten).

That is all stored, as part of the person's overrides ([What Is Saved](Population.md#what-is-saved)). Everything else a person "knows" about the player comes through facts, so someone in a distant town may know the player's reputation without ever having met them, as in Arcanum.

# What the Player Knows

Caves of Qud makes knowledge a thing the player collects and trades: places, histories, gossip and recipes are *secrets* kept in a journal, and telling the right person a secret earns their faction's favor. The same works here, on top of facts.

- **The player learns facts** from conversations, newspapers, notice boards, books and ruins, and by being there. Each one goes in a **Journal** in the quest book ([In the Quest Book](Trade%20and%20Quests.md#in-the-quest-book)), sorted by kind: places, people, history, news and rumors, and the player's own deeds.
- **Factions care about some facts:** each has a list of what it talks about and what it wants to hear (a town wants news of its rival and of itself most; a guild wants to know about new ore finds). Telling a person a fact their faction wants, that it doesn't know yet, raises standing once per fact per faction. That makes exploring and listening useful in itself.
- **The same lists filter spread:** a fact moves faster through settlements whose factions care about it ([Spread](#spread)).
- **People sell what they know:** `@rumor` with a price, or a guide marking a ruin for coin. Since facts can be found other ways (being there, the papers), buying one is convenience, as with goods.
- **The player's deeds** each get a plain line for the journal and a formal one for the world: headlines, a town's mural or a song about the player. Qud does this with murals; here newspapers are the first use.
- **Per player:** each player has their own journal and what they have told whom. Whether a team shares one is open; standing is per player with a share for teammates ([Factions](Factions%20and%20Hostility.md#factions)), which suggests each keeps their own.

# Newspapers

Arcanum's newspapers reported the player's deeds alongside world events, a little while after they happened, and players loved seeing their actions in print. Here:

- **Towns and cities with a printer** publish an issue every day or two: one to two hours of play on the proposed 60-minute day ([Day Length](Settlements.md#day-length)).
- **An issue is built from facts** that have reached that town since the last one, the highest weight first, with headline and article templates by fact kind and the paper's tone (a city broadsheet, a village pamphlet, a guild's sheet).
- **It is an item:** bought from a seller or a stand, read in a window, kept. Old issues are a record of the player's story.
- **Printing speeds spread:** a fact printed in a city reaches the towns its paper is carried to, along the post ([The Post](#the-post)), much faster than gossip.
- **Players must notice them.** Arcanum's newspapers were among its least noticed features, so the same facts also show up where players already look: greetings and barks, the notice board, a newsboy calling the headline as the player passes.
- **Notice boards** in every town hold bounties, jobs and lost-and-found, made from the same facts and from quests ([Trade and Quests](Trade%20and%20Quests.md)).

# Costs

- **Code:** medium. Facts, reach, distortion, the per-person check, memories, newspapers and notice boards. Reach needs care so it stays a cheap function and doesn't turn into a simulation of every road.
- **Content:** medium. Templates per fact kind for dialog, headlines and articles, and the rules for what the player's deeds are worth.
- **Runtime:** small. A few thousand stored facts in a long game, kept down by pruning ([Pruning](#pruning)); reach is a short calculation.

# Pruning

Stored facts don't last forever.

- **Old, low-weight facts are pruned** from the save once their reach has faded everywhere: a stolen chicken from a year ago is gone.
- **Kept regardless:** facts a person still remembers ([Memory of the Player](#memory-of-the-player)), facts an open quest or the journal refers to, and high-weight ones (the player's tiers, a slain dragon), which stay as history.
- **Generated facts** (history, the settlement day) are never stored to begin with, so pruning is only about what the player and runtime events made.

# Open Questions

- **Other milestones as news:** besides tiers, whether big single works (the first railway into a town, a dam) get their own facts, and how notable each is.
- **How fast the post is** per culture, and whether a war or a cut road slows it.
