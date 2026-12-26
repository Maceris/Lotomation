---
status: idea
---

# Factions and Hostility

Who is on whose side, who fights whom, and what it takes for people to turn on the player. Part of [People](People.md).

**Core rule: people are peaceful toward players unless a player gives them a reason, or a game rule says otherwise.** Bandits prey on travelers and villages, not on players; a player who attacks, steals or vandalizes and is seen turns that around. This keeps the factory game's promise that combat is optional ([Combat](../Gameplay/Side%20Branches.md#combat)) and that the game doesn't destroy the player's stuff ([Design Pillars](../Design%20Pillars.md)).

# Factions

A faction is a group with a shared attitude.

| Kind | Example | Made by |
| --- | --- | --- |
| Settlement | The town of Highbridge | Each site |
| Polity | A league of towns, a lord's holdings | A group of sites in a region |
| Guild or order | Smiths, a temple order, mages | Culture data, present in settlements with that job |
| Family | A large, influential clan | A settlement's founder family and its ties |
| Outlaws | A bandit gang, smugglers | Camps, and their targets |

- **A person belongs to several:** their settlement, maybe a guild, maybe a family that matters.
- **Factions have relations** to each other, from -100 to 100, generated from pairs as ties are ([Ties Between Settlements](Population.md#ties-between-settlements)): neighboring towns may be rivals, a guild may hate the outlaws, two families may have a feud. Events change them.
- **Standing with players:** each player has a standing with each faction, which sets a person's starting reaction ([Reaction](Conversation.md#reaction)).
- **Teammates share a discounted part of it:** when a player's standing changes, each of their teammates' changes by a smaller share, for being affiliated with them. A player who destroys a village is hated there; their teammate is disliked but still somewhat tolerated. The share applies to rises too, so a team's good name grows a little with each member's help.
- **Notable people have likes and hates with reasons.** A town's leader, a guild master or a bandit captain is loved, liked, disliked or hated by some factions, each for a generated reason ("burned their granary", "sheltered them in the flood"), as Caves of Qud's legendary creatures are. Helping or crossing that person moves standing with those factions by how they feel, and the reason tells the player why, which makes taking sides readable.

# Hostility

The game rule `npc_hostility`:

| Level | Behavior |
| --- | --- |
| `peaceful` | No person ever attacks a player. Bandits avoid players, and crimes only cost reaction and standing |
| `provoked` (**default**) | People attack a player only when provoked: attacked, robbed with witnesses, or once the player is wanted. Bandits fight players only in self-defense or when the player is wanted by them |
| `hostile` | Outlaws and factions that hate the player attack on sight, like hostile creatures |

- **Demeanor:** within a level, each person's temperament decides how much provoking they need, as in Caves of Qud: a timid farmer flees even from a wanted player, an ordinary townsperson turns on someone their faction dislikes only when provoked, a hothead or bandit acts on a smaller grudge. Standing thresholds (unwelcome, ignored, welcomed, one of us) apply per demeanor.
- **Temporary hostility cools:** a faction angry about one incident calms after some days if standing isn't otherwise low, so one mistake doesn't make a town an enemy forever.
- **People still fight each other** at every level: bandits raid caravans and villages, guards fight bandits. Near the player this is real combat with [Abilities](../Gameplay/Abilities.md); everywhere else it is a settlement-day event ([The Settlement Day](Daily%20Life.md#the-settlement-day)).
- **Players never lose their base to NPCs** by default: raids target settlements, not player builds. A rule could allow raids on player bases for those who want it, and then they follow [Harmful World Edits](../Gameplay/Abilities.md#harmful-world-edits) like any other harm.
- **Friendly fire and allies:** followers count as the player's allies under [Friendly Fire](../Gameplay/Abilities.md#friendly-fire); people fight by faction, like creatures.

# Crime

Baldur's Gate 3 and Shadows of Doubt both make crime a matter of who saw it. That is the model here.

- **Crimes:** attacking or killing a person, taking from containers they own, breaking their blocks ([When Players Change a Settlement](Settlements.md#when-players-change-a-settlement)), trespassing in homes at night, lying to a guard who later finds out.
- **Witnesses:** active people who could perceive it, by line of sight, distance, light and noise, through the same perception query text commands use ([Shared With Text Commands](People.md#shared-with-text-commands)), and any whose home or goods it was. Nobody saw it, nobody knows, until the owner finds it gone, and then it's an unsolved crime fact with no culprit.
- **A seen crime is a fact** with the player as subject ([Facts](Knowledge%20and%20News.md#facts)): the witness's reaction drops, the faction's standing drops, and it spreads like any news. Guards may come to fine or fight, by the crime's weight.
- **No prisons:** the punishment is how people treat the player. A hostile faction's people are afraid of them, refuse to talk or trade, and guards may attack under `provoked` or `hostile` ([Hostility](#hostility)). Nobody is locked up, so no player waits out a sentence while their team plays on.
- **Fines buy back standing:** paying a fine, to a guard or the faction's leader, raises standing from hostile to the level where it recovers on its own over time ([Temporary hostility cools](#hostility)). It doesn't buy friendship, only the way back to it.
- **Bounties and wanted status** clear with time, payment, or a quest.

# Industry

The player is meant to build factories, so industry isn't held against them in general. Factions don't care about it: their standing moves for crimes, help and news, not for what the player builds.

- **Individuals can mind it:** a person may dislike a hill they loved being quarried away, a big factory built right by their village, or a works over their city that blocks out the sun. That lowers that person's own reaction ([Reaction](Conversation.md#reaction)) and shows in their greeting and lines ([The Greeting](Conversation.md#the-greeting)), by their traits: some never mind, some admire it.
- **Only nearby, visible works count,** and only while they stand there: knock down the eyesore and the grumbling fades.
- **Harm is different:** tearing down homes or city walls to build is breaking owned blocks, which is a crime ([When Players Change a Settlement](Settlements.md#when-players-change-a-settlement)), and moves standing like one.
- **A gentle source of errands:** a person bothered by a works may ask for something that makes up for it, such as street lights, a well, or a new home elsewhere, rather than punishing the player.

# Death

- **Dead people stay dead,** saved as an override, unless magic brings them back.
- **Settlements recover:** the settlement day moves new people in over time, with new ids ([Ids](Population.md#ids)), so a town the player emptied isn't empty forever, but the dead are remembered in its facts.
- **Important people die like anyone else.** Quest givers and leaders aren't protected; the world carries on without them:
  - **Their errands** are botched, or can be turned in to someone else who wants them done: family, the giver's successor, or another member of their faction ([States](Trade%20and%20Quests.md#states)).
  - **Leaders are replaced:** the settlement's government ([Character](Settlements.md#character)) picks a successor, an heir, a council's choice or a new steward, as a settlement-day event ([The Settlement Day](Daily%20Life.md#the-settlement-day)). The new leader has their own likes and hates, so a town can turn friendlier or colder after a death.
  - **Leaders can also be replaced while alive,** by an election, a coup or the player's doing, through the same event.

# Costs

- **Code:** medium. Factions and relations are small; witnesses, crime, guards responding and NPC combat AI are the bulk. Combat itself is the Abilities system.
- **Content:** small to medium: stat blocks, bandit camps, guard behaviors, crime lines.

# Open Questions

- **How big a teammate's share is,** and whether it shrinks for teammates far away or who haven't played lately.
- **Which deeds count as harm when nobody sees them,** such as a river polluted downstream, once the game has pollution.
