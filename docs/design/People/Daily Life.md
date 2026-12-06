---
status: idea
---

# Daily Life

Jobs, homes, routines and desires, and how much of it is simulated at any moment. Part of [People](People.md).

**Core rule: where a person is depends on the time, not on whether anyone was watching.** This is the rule [Cubic Chunk Generation](../World%20Generation/Cubic%20Chunk%20Generation.md#gameplay-server) already sets for solar panels and crops: results must not depend on what happens to be loaded. A person's schedule is a pure function of who they are and the day, so a town the player left at noon and returns to at dusk has everyone where they should be at dusk, without having simulated the afternoon.

# Routines

- **A day is a list of blocks:** sleep at home, eat, work at the workplace, eat, leisure, home, sleep. Each block names a place (an anchor, [Settlements](Settlements.md#what-a-settlement-plan-adds)) and an activity (sleep, work, eat, pray, drink, chat, wander, shop).
- **Made from the person:** the job sets the working hours and place, traits set the leisure (the gossip goes to the tavern, the pious to the shrine, the grumpy home), the culture sets meal times and the market or holy day, and the day number varies it (`hash(person, day)`), so not everyone does the same thing every day.
- **Day length:** a game day is 20 minutes today ([Time](../Simulation/Starting%20a%20Game.md#time)), and a 60-minute day with 45 minutes of daylight is proposed ([Day Length](Settlements.md#day-length)). On that, a working day is about 20 minutes, and people work within about 500 m of home ([Getting to Work](Settlements.md#getting-to-work)). Routines are written in game hours and scale with the clock, as Ultima VII's and Neverwinter Nights' did.
- **Exceptions come first:** an injury, a quest role ("waits at the bridge until the player comes"), a festival, a raid, an argument with the player. These are timed overrides on top of the schedule, saved only while they last.

# Simulation Levels

Shadows of Doubt and the Radiant AI games both run full AI only near the player and something much cheaper elsewhere. Here there are three levels.

| Level | Where | A person is | Cost |
| --- | --- | --- | --- |
| **Active** | Within about 64 to 96 m of a player, in loaded chunks | A real entity: AI chooses goals, walks paths, uses anchors and abilities, talks, reacts to what it sees. Runs in world frames ([Command Frames](../Simulation/Command%20Frames.md#clocks)) | Highest; budgeted |
| **Scheduled** | The rest of a settlement a player is in or near | No entity. Their position is "where the schedule says, now": at an anchor, or part way along the route between two | Nothing until asked |
| **Abstract** | Everywhere else | Not even a position. The settlement as a whole moves on in daily steps | A few operations per settlement per day, only when looked at |

- **Spawning in:** when a player comes near, the scheduled position becomes an entity: in bed, at the anvil, or part way down the street, already walking. Leaving reverses it. A person who was changed while active (hurt, carrying something, angry) keeps those changes in their person record, not in the entity.
- **No popping:** spawn and despawn distances are far enough that it happens out of view, and indoors it happens behind walls. Entering a closed room is the safest moment, which is how Shadows of Doubt hides most of its work.
- **Stagger changes:** schedule blocks start at slightly different minutes per person (`hash(person, day)`), and spawning is spread over frames under a time budget. Shadows of Doubt stalls when a whole city changes shift on one frame.
- **Budget:** a fixed number of active people per server (say 64 to 128), nearest first. Past it, the farthest become scheduled even if near; a crowd in a city plaza is mostly cheap background walkers with simple path following, and only the closest have full AI.

## The Settlement Day

The abstract level is where the world changes while nobody is there.

- **Daily steps, caught up on demand.** A settlement remembers the last day it was brought up to date. When something looks at it, it runs the missing days, each from `hash(site, day)`: newcomers moving in (more when the place is short of people), deaths by violence or disaster, someone moving to a tied settlement, a marriage, a theft, a bandit raid, a merchant caravan arriving, a fire. Long gaps are capped (say 30 days) and summarized, so a town unvisited for a year doesn't run 365 steps.
- **Events are facts.** Each one becomes a fact in [Knowledge and News](Knowledge%20and%20News.md), so people talk about what happened while the player was away.
- **Caves of Qud does the same with zones:** it freezes a zone the player left and works out time-based changes when they return. Its bugs come from frozen and live areas disagreeing, which one clock owned by the server avoids.
- **Only events that change someone are saved,** as overrides on the people involved. Most days in most towns change nobody worth saving.
- **Deterministic but not pure:** the result depends on what the player did before (they killed the bandit chief, so there are no more raids). That is fine, because catching up reads saved state, and saved state is the same whatever was loaded.

# Jobs

A job is a workplace anchor, working hours, an activity loop and what the job knows and sells.

| Job | Does at work | Knows about | Offers |
| --- | --- | --- | --- |
| Farmer | Tends fields, animal pens | Weather, the land nearby | Food |
| Smith, carpenter, weaver | Works at the anvil, bench, loom | Materials, their guild | Tools, repairs, goods |
| Merchant, shopkeeper | Stands at the counter | Prices, other towns, caravans | Trade |
| Innkeeper | Behind the bar, serving | Rumors, travelers | Rooms, food, rumors |
| Guard | Walks a beat, stands at gates | Crimes, bandits | Directions, warnings, bounties |
| Priest, charm-maker | At the shrine | History, magic, the dead | Healing, blessings, maybe magic lore |
| Hunter, trapper | Away in the woods by day, at a cabin | The wilds, ruins, creatures | Furs, meat, guiding |
| Miner, quarrier | At the mine | Ores, caves | Ore, stone |
| Courier, carter | Travels between settlements | Roads, other towns | Delivery, news |
| Printer | At the press | Everything that made the paper | Newspapers |
| Bandit | Camps, raids | Roads, who carries money | Trouble |

- **Work is mostly shown, not done.** A smith hammering at the anvil plays an animation; their stock refreshes by the day, not by simulated smithing. A few jobs might change blocks (a farmer harvesting crops grown in the settlement's own fields), only in their own plots.
- **Jobs connect to the factory** through what a settlement needs and makes ([Trade and Quests](Trade%20and%20Quests.md)).

# Desires

[Personality and Desires](Population.md#personality-and-desires) gives each person one to three wants. Daily life uses them lightly:

- **They change routines:** someone who wants to see the city may leave on a caravan one day (a settlement-day event), someone in love goes to the tavern when their sweetheart does.
- **They make quests:** the most direct use ([Trade and Quests](Trade%20and%20Quests.md#generated-quests)).
- **They resolve:** a desire the player fulfils is gone, and a new one may appear later. The person remembers who helped.

Dwarf Fortress-style needs (hunger, sleep, social, a dozen more) that drive moment-to-moment choices are not planned: they cost a lot to simulate, and here a schedule does their job.

# AI

Active people choose what to do; the [Abilities](../Gameplay/Abilities.md#users) system does it.

- **Goals from the schedule,** with interrupts: a threat (flee, fight if a guard or bandit), a conversation, something interesting nearby (a crowd, a fire, a player doing something odd).
- **Intents, like players:** walking, opening doors, attacking or casting is the same intent the input system produces, so NPCs obey the same movement and ability rules as players and fake players ([Fake Players](../Simulation/Command%20Frames.md#fake-players)).
- **Barks:** short lines over their heads when the player passes, reacting to the same things greetings test ([Conversation](Conversation.md#barks)).
- **Following:** a person who joins the player (a hired guard, a guide, a quest escort) gets follower commands as in Arcanum: keep close, spread out, wait here, come along, leave.

# Costs

- **Code:** large. AI goal selection, navigation over editable blocks, spawning and despawning without popping, the scheduled level, the settlement day, followers. Navigation is the riskiest part: many voxel games' NPCs are remembered for getting stuck.
- **Animation:** medium to large. People need sitting, sleeping, working loops per job, eating, talking gestures, cowering, and combat sets. The characters already have idle and walk clips; everything else is new.
- **Runtime:** bounded by the active budget. Scheduled and abstract people cost almost nothing. A full city plaza is the stress case, both for AI and for drawing skinned characters, which the fake-player crowd test can measure early.

# Open Questions

- **The active budget** on a server with many players spread over several towns.
- **Sleeping and time skips:** if a player sleeps through the night, routines just read the new time; nothing special is needed. Whether sleeping is even a feature is a separate question.
- **Do people work at night,** and does anyone notice a player's base glowing on the horizon at night (a fun bark, a greeting test)?
