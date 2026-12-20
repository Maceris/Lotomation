---
status: idea
---

# Trade and Quests

What people sell and buy, what they ask of the player, and how settlements become part of the factory game instead of a side game next to it. Part of [People](People.md).

**Core rule: settlements are customers and suppliers, not just shops.** A factory game is about producing things; people who need what the factory makes, and pay in what it lacks, give production a purpose beyond the tech tree. Trade with individuals and quests from individuals are the small end of the same idea.

# Trade

## Nothing Only From People

People sell convenience, never exclusives. A world with `settlements: none` ([World Options](People.md#world-options)) must be able to get everything a world with people can.

- **Every item a person sells or pays with exists somewhere else in the world:** rare seeds grow wild in a distant biome, magical reagents come from a deposit, a creature or a ruin's loot, an old tool from a ruin. Buying it saves the trip, so it costs accordingly: the farther and harder the other source, the higher the price.
- **Intangible rewards** (an alternate recipe, a technique, a piece of lore, a blessing) are allowed only if the same thing can also be had another way: a shop or workstation the player builds, the same [Quest Reward Pools](../Gameplay/Mechanics.md#quest-reward-pools) that progression quests draw from, research, or something found in ruins.
- **A content check** can enforce it: every item in a merchant stock table, order reward or errand reward must also appear in a worldgen source, a loot table, a recipe or a reward pool, or loading reports it.
- **Settlements make things easier, not possible.** That keeps people a choice a world can turn off without losing anything it needs.
- **Barter with money on the side:** the trade screen has both inventories and a balance, as in Arcanum, Neverwinter Nights and Baldur's Gate 3. Either side can add gold to even it out.
- **Prices:** an item's base value, times the settlement's need or surplus for it, times the merchant's reaction to the player ([Reaction](Conversation.md#reaction)), moved a little by charisma (a persuasion check can open a better price, not set it every time). Baldur's Gate 3 does much the same with attitude and persuasion.
- **Stock comes from the settlement:** what it makes (from its trades, biome and nearby resources) and what caravans bring from tied settlements. It is generated per day from `hash(merchant, day)`, so it refreshes without being simulated; only what the player bought or sold is saved, and that fades back over days.
- **Prices are clamped both ways:** buying always costs more than selling pays, whatever the player's charisma and standing, so buying and selling back never makes money. Caves of Qud's prices can be pushed nearly to free.
- **Settlements have budgets:** a village can only pay so much a week, a city much more, so selling to people is spread over many customers, not one.
- **Demand saturates:** selling a thousand iron ingots to one village drops the price to nothing for weeks, so dumping surplus needs many customers.
- **Services:** repair, healing, identifying, training ([Generators](Conversation.md#generators)), lodging, guiding, ferrying, hiring a follower.

## Gold

**People use gold, counted in gold pieces (gp), and the factory has no money of its own.** Automation grows without limit; if anything the factory makes could buy from people, a late factory would buy every town out and trade, charisma and errands would stop mattering ([Currencies](../Gameplay/Mechanics.md#currencies)).

- **Gold is earned only from people:** selling to merchants, filling settlement orders, errand rewards, services the player does for them (guiding, escorting, building).
- **No exchange.** Gold never converts to or from another currency (the casino's tokens included), and nothing in the factory makes it: gp are money, not the metal. A world can't turn throughput into gold except by selling to people, which the next point bounds.
- **What bounds it is the settlements, not the factory:** each settlement has a weekly budget and its demand saturates ([Trade](#trade)), so the gold a player earns grows with how many places they trade with and how well they get on with them, not with how big their factory is. A rail line to ten towns earns more than one town; a factory ten times bigger doesn't.
- **What gold buys** is what people offer: goods (convenience, under the rule above), services, lodging, training, hiring followers, fines, bribes and gifts. It buys nothing in the casino.
- **Held by each player** ([Players and Teams](../User%20Data/Save%20File%20Format.md#players-and-teams)), not an item, so it can't be stored by the chestful or piped. Players can hand gold to each other in the trade screen.
- **One money per world** keeps it simple; the interface always says gold, and cultures name it their own way ("crowns", "shells") in text. Separate currencies per region with money changers are possible for a mod.
- **Without people** gold doesn't appear.


## The Factory as a Supplier

The hook that ties people to the rest of the game:

- **Settlements want things,** from their kind, culture and problems: a village wants nails, glass and a pump; a city wants rails, lamps, steel by the ton; a town after a flood wants stone and timber. The list changes with the settlement day.
- **Orders:** a settlement's merchant or council posts standing orders on its notice board ("500 bricks a week to Highbridge"), paid in gold, standing, and things that are far or slow to get otherwise (rare dyes, exotic seeds, magic reagents), by the rule above ([Factions](Factions%20and%20Hostility.md#factions)). Orders are the factory's repeatable production goals, with a customer who has a face ([Errands and Orders](../Gameplay/Mechanics.md#errands-and-orders)).
- **Delivery is logistics,** which is what the game is about ([Design Pillars](../Design%20Pillars.md)): carry it at first, then carts, rails, boats and drones to a depot at the settlement's edge. A town connected by rail to the base is a satisfying thing to build.
- **Building for them:** some orders are construction: a bridge over the river, a mill, street lamps, a water tower. The player builds it in place, which shows in the town for good and becomes news ([Facts](Knowledge%20and%20News.md#facts)).
- **Settlements change visibly** with what the player builds and supplies for them: lit streets, a pump in the square, a rail station. They never grow by themselves ([No Growth](Settlements.md#no-growth)), so the player's work is the change.

# Quests

The [Quests](../Gameplay/Quests.md) note is about progression: a team's checklist through the tech tree. People add a second kind: **errands**, given by a person, about the world.

## States

Arcanum's quest states fit errands well:

| State | Meaning |
| --- | --- |
| Unknown | Never heard of |
| Mentioned | Heard about, not taken |
| Accepted | Taken |
| Achieved | Done, not yet turned in |
| Completed | Turned in; permanent |
| Done by another | Another player finished it (multiplayer) |
| **Botched** (a flag) | Failed for now: the person to rescue died. Clearing it (they were raised) returns to the state before. A completed quest can't be botched |

- **When the giver is gone,** dead or no longer in their role, an achieved errand can still be turned in to someone who wants it done: their family, their successor in the role, or another member of their faction. Who qualifies is part of the template, and that person gives the reward and the thanks. If nobody does, the errand is botched ([Death](Factions%20and%20Hostility.md#death)).

- **`@quest:<id>`** ([Generators](Conversation.md#generators)) speaks to the current state, from banks written for that quest: hints when mentioned, impatience when accepted, thanks when completed.
- **Errands are shared by a party,** as a tabletop party takes on a job together:
  - **The party** is the teammates who were there when the errand was accepted (in the conversation or close by), plus any teammate the taker shares it with later. A member can leave an errand; a teammate can be invited at any time.
  - **Progress is shared:** any member can do a step, carry the parcel or turn it in.
  - **Rewards go to each member,** as with progression quests, where each player claims their own ([Players and Teams](../User%20Data/Save%20File%20Format.md#players-and-teams)): gold, standing and reward-pool picks for everyone. A unique thing (the giver's heirloom, a named item) goes to one member, chosen by the party at turn-in.
  - **Standing and memory are per player:** the giver remembers each member who helped, and each member's standing rises ([Factions](Factions%20and%20Hostility.md#factions)).
  - **Players outside the party,** in other teams, see "done by another" if the party finishes first.
- **Rewards** come from gold, standing, the giver's own goods, and the same reward pools as progression quests, under [Nothing Only From People](#nothing-only-from-people). Caves of Qud offers a choice of one of three rewards scaled to the place's tier, which matches the existing `Choice` reward ([Quests](../Gameplay/Quests.md)).

## Generated Quests

Daggerfall's guild quests and Skyrim's Radiant quests fill a template's roles (giver, target, place, item) from what exists when the quest starts. Here the roles come from the population, ties and facts, which already exist lazily:

| Template | Roles | Comes from |
| --- | --- | --- |
| Deliver a letter or a parcel | Giver, recipient in another settlement | A tie ([Ties Between Settlements](Population.md#ties-between-settlements)): "take this to my cousin in Highbridge" |
| Find someone | Giver, missing person, a place | A settlement-day event: someone left and didn't arrive |
| Fetch or make an item | Giver, item | A desire ([Personality and Desires](Population.md#personality-and-desires)); the item may be something the factory makes |
| Clear a threat | Giver, bandit camp or creature lair | Facts about raids; a camp from [Settlements](Settlements.md#kinds) |
| Escort | Giver, traveler, destination | A person moving to a tied settlement |
| Learn something | Giver, a fact, who knows it | [Knowledge](Knowledge%20and%20News.md#who-knows-what): find the one person who saw it |
| Mend things | Giver, the parties | A grudge tie or a feud between factions |
| Build something | A settlement, a structure | [The Factory as a Supplier](#the-factory-as-a-supplier) |
| Find a place or a relic | Giver, a ruin or a historic site, maybe an heirloom | [History](Population.md#history): what a settlement's story says was lost |
| Honor or settle a shrine | Giver, a shrine | What the settlement reveres or despises ([Character](Settlements.md#character)) |

- **Quests start from people, not from a board of random tasks:** a quest exists because someone has a desire or a problem, so asking anyone "do you need anything?" ([`@wants`](Conversation.md#generators)) has a real answer, and refusing it leaves a real problem.
- **A role in a settlement nobody has generated** becomes a [promise](Population.md#promises-facts-decided-at-runtime), so the person waiting at the other end exists when the player gets there.
- **Bounded:** a settlement offers a few errands at a time, and generated quests never block the main progression.

## In the Quest Book

Errands go in the same quest book as progression ([How It's Revealed to the Player](../Gameplay/Tiers.md#how-its-revealed-to-the-player)), in an **Errands** tab that appears with the first errand. One book means one place to look and one key to open it; a separate journal would split attention, and Arcanum's lesson with newspapers is that players miss what isn't where they already look.

The tab works differently from the progression tabs, because errands are a different kind of quest:

| | Progression tabs | Errands tab |
| --- | --- | --- |
| Shape | A fixed tree with prerequisites, the same in every world | A list that grows from play, different in every world |
| Owner | The team | The party that took it: the teammates who share it |
| States | Locked, available, done | Mentioned, accepted, achieved, completed, done by another, botched |
| Can fail | No | Yes: botched, or the giver died with nobody to take it over; some expire |
| Shows | Requirements and rewards | Who gave it, where they are, what was said, what is known so far, map marks |
| Grouped by | Tier and branch | Active, then by settlement or giver; finished ones move to an archive |

- **What was said:** each errand keeps the lines that mattered (the request, the clue, the address), so a player back after a week can read why they are going to Highbridge.
- **Mentioned errands** (heard about, not taken) are listed separately, so rumors of work aren't lost.
- **Map marks** link both ways: an errand's places show on the map, and a mark on the map names its errand.
- **Orders** from settlements ([The Factory as a Supplier](#the-factory-as-a-supplier)) are errands too, with a progress bar for repeating deliveries like a throughput quest.
- **The Journal** sits beside it: what the player knows, sorted by kind ([What the Player Knows](Knowledge%20and%20News.md#what-the-player-knows)).
- **Without people** neither tab appears.

## Authored Quests

Hand-written quests use the same states, dialog files and scripts (`script:"file.iks#label"`), and can claim specific generated people or places by conditions ("the oldest priest in the nearest town with a shrine"), so authored content works in a generated world. A handful of good authored quests per culture would carry the generated ones.

# Costs

- **Code:** medium for trade (the screen, prices, stock, saturation), medium for errands (states, templates, roles, promises), medium for orders and delivery depots.
- **Content:** medium. Item values and settlement needs, quest templates with their dialog banks, a few authored quests.
- **Design risk:** orders and building for settlements are the part most likely to make people feel essential to Lotomation rather than bolted on, and the part with the most balance work (what towns pay, so it neither breaks progression nor gets ignored).

# Open Questions

- **Parties across teams:** whether players from different teams can share an errand, as strangers can join up for a job.
