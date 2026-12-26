---
status: idea
---

# Conversation

How people talk to the player: dialog files, generated lines, checks, reactions and barks. Part of [People](People.md). Modeled closely on Arcanum's dialog files and generated dialog (Tim Cain's own videos describe both), with conditions and actions in the style of Neverwinter Nights' conversation editor and visible dice checks in the style of Baldur's Gate 3. See [NPC Games](../Prior%20Art/NPC%20Games.md).

**Core rule: a dialog is a small graph of lines, and any line can be a generator.** Authored lines say exactly what a writer wants. A generator line, such as `@barter` or `@rumor`, expands into a whole subtree of lines picked from banks, so a few writers can give thousands of people something to say. Arcanum got most of its reactivity this way with a handful of designers.

# Lines

A dialog is a set of lines joined by links. Each line is spoken by the NPC or offered to the player. Writers build them as nodes in the asset editor's graph editor ([Authoring](#authoring)), so the table below is what a line holds, not something typed by hand.

| Field | Arcanum column | Meaning |
| --- | --- | --- |
| `id` | B | The line's node id: given by the editor when the node is made (`npc3`, `check2`) and kept for life, so lines can be moved, reordered and inserted without renumbering, and nobody types one |
| `npc` or `pc` | D | The text, or a generator (`@...`). Who speaks it is the node's type. A player line is a short intent ([What the Player Says](#what-the-player-says)) |
| (none) | F | Arcanum's column for addressing a woman. Here a line has one text per language, and each language's own rules pick the forms it needs from who is speaking to whom ([Forms and Agreement](#forms-and-agreement)) |
| `if` | H, J | When the line can appear: a yes-or-no value linked into the line's `show` pin from condition nodes. Arcanum's IQ field and test field both become this |
| `check` | (none) | A dice check node: skill or ability, a DC (a setting, or a number linked in), and pass and fail pins |
| `replies` | (row order) | On NPC lines, links to the player's replies, in the order shown. Arcanum used the rows that followed; links let several NPC lines share one set of replies |
| `next` | L | On player lines, a link to the NPC line to go to. An End node, or no link, ends the conversation |
| `do` | N | Action nodes on the path after the line, run when the line is actually said in a conversation, not when it is floated as a bark |

**Alternatives:** an NPC line can be a list of candidates instead of one text, and the first whose condition passes is spoken. As in Neverwinter Nights, they go from most specific to a fallback with no condition, which is how an authored line can react to state without a branch for every case. The alternatives node has a `show` pin per candidate.

## Conditions and Actions

Conditions and actions are nodes too, in the style of Unreal's Blueprints. A graph has two kinds of link:

| Link | Carries | Pins | Like Blueprints' |
| --- | --- | --- | --- |
| **Flow** | Where the conversation goes next: lines, checks, branches, actions, the end | Many links in, one out. Loops allowed | Execution wires |
| **Value** | A yes or no, a number, text, a person, an item, a fact, a quest state | One link in, many out. Loops refused | Data wires from pure nodes |

- **Condition nodes are pure:** they read a value and pass it on, and nothing else. Reads such as NPC reaction, NPC trait, knows a fact, player has an item, quest state, flag, a player stat, time of day, the speaker's settlement; then compare, and, or, not, math and constants. A line's `show` pin takes the result; unlinked, the line always shows. A Branch node takes a yes or no and goes on by its `true` or `false` flow pin, for choices that aren't about showing a reply.
- **They become expressions.** The loader turns each condition into the same expression tree [Abilities](../Gameplay/Abilities.md#expressions) uses: integer math, comparisons and lookups, no loops, no side effects, checked at load. Every function registered for expressions (`npc.knows`, `player.has_item`, a mod's `myrpg:spell_slots_left`) appears as a node by itself, so a mod's functions need no editor work.
- **An Expression node** takes a typed formula with named inputs, such as `player.int >= 12 and npc.reaction > 20`, and outputs its result, for writers who would rather type one node than wire five. It makes the same tree.
- **Action nodes sit on the flow,** between a line and where it goes next, run in order: give or take items and money, change the NPC's reaction, set a flag, change a quest's state, declare a fact ([Facts](Knowledge%20and%20News.md#facts)), start trade, follower commands, mark the map. Values an action reads are worked out when it runs, so a condition after "reaction +5" sees the new reaction.
- **Barks run no actions by construction:** a floated line stops at the line itself and never follows its flow.
- **Anything bigger is a Script node:** it runs `file#label` in IkalaScript and goes on by its flow pin when the script ends. It is the graph form of Arcanum's negative line number that jumped into a script.
- **Everything runs on the server,** like the rest of the simulation: it works out which lines show and runs actions, and sends clients only the lines to show.
- **Reusable conditions and actions are subgraphs:** "is a regular customer" is a small graph with a yes-or-no Output, placed as one node wherever it's needed.
- **Keeping it readable:** reads are cheap to duplicate, so each line gets its own read node beside it rather than a long wire from one shared node, as Blueprints' style guides advise. Frames, reroutes and the outline view do the rest.

## On Disk

A dialog is a graph file, `<name>.dialog.yml`, in the same YAML the texture graphs use (Ikala-Graphics' `Graph Editor.md`): nodes keyed by id and sorted, each setting on its own line, links one per line as `from.pin > to.pin`, sorted. A change is a small diff, and the ids that links name are written by the editor, never typed. Part of the village smith, with the `version` and `at` lines left out (`npc1` has no `r3` because that reply was deleted; the other ids stay):

```yaml
# dialog lotomation:dialog/village_smith
nodes:
  check1:
    type: dialog/check
    set:
      skill: persuasion
      dc: '13'
  gen1:
    type: dialog/greeting
  gen2:
    type: dialog/barter
  npc1:
    type: dialog/npc
    replies: [r1, r2, r4]
  act1:
    type: action/reaction
    set:
      change: '5'
  act2:
    type: action/script
    set:
      label: smith.iks#discount
  cond1:
    type: npc/met_player
  npc2:
    type: dialog/npc
    replies: [r1, r2]
  pc1:
    type: dialog/pc
  sub1:
    type: subgraph:../base/farewell.dialog.yml
links:
  - act1.next > act2.in
  - act2.next > npc2.in
  - check1.pass > act1.in
  - cond1.value > pc1.show
  - gen1.out > npc1.in
  - gen2.done > npc1.in
  - npc1.r1 > gen2.in
  - npc1.r2 > pc1.in
  - npc1.r4 > sub1.in
  - npc2.r1 > gen2.in
  - npc2.r2 > sub1.in
  - pc1.next > check1.in
```

The text isn't in the graph. Each line's words are in the language tables under the dialog's name and the node's id:

```
dialog.village_smith.npc1 = Anything else?
dialog.village_smith.pc1 = Ask for a regular's price
dialog.village_smith.npc2 = Fine, fine. For you.
```

- **Translators work on the tables** and never open a graph. A language that needs different forms for who is speaking to whom writes them inside its own entry ([Forms and Agreement](#forms-and-agreement)); other languages don't see them. Mods and drafts can write text inline on the node instead.
- **The game reads the graph file as it is,** ignoring positions, frames and comments, so there is one source and nothing to convert. Dialog files are content like the KVT data files ([KVT](../User%20Data/KVT.md)): they reload, sync and are modded the same way. Arcanum wrote its dialog in spreadsheets and exported text; an import of tab-separated rows in the columns above is still cheap to add for drafting.
- **Every dialog inherits a base dialog** with the generators every person offers (`@barter` where they trade, `@ask`, `@rumor`, `@wants`, `@bye`), as every Caves of Qud conversation inherits one with trade and the water ritual. Files merge by node id: a content plugin's file can add nodes and link them to the base's ids, so it can add a reply to every smith without copying anything. Changing one of the base's own nodes is an override, shown as one in the editor.
- **Who gets which file:** a person's dialog comes from the most specific match: a named person, their job in this culture, their job, their class, then a generic file that is nothing but generators. Most people never have a file written for them.

# What the Player Says

The player picks **short intents**, not full lines: "Trade", "Ask about the mill", "Offer to help", "Lie: the cart was broken when I got it [Deception 12]". The person's answer carries the voice. Intents are easy to translate, easy for generators to make, and keep the choice clear; the conversation log records them as "You ask about the mill."

- **Menus nest.** An intent can open a submenu instead of being said, with a **Never mind** that goes back: Ask about… → People, Places, News, Your errand → the topics in each. The graph has a Menu node with a pin per entry, and generators build menus of their own.
- **Ask about** lists what the player knows, from their Journal ([What the Player Knows](Knowledge%20and%20News.md#what-the-player-knows)), not what this person knows, as Inform's "ask orc about wyvern" works on any topic. A person who knows nothing about it says so, which is itself an answer: the baker has never heard of the ruin, but the hunter has.
- **Tell about** lists the player's facts to pass on, which is how standing is earned by telling factions what they want to hear.
- **Give and Show** open the inventory to pick an item: a gift, a delivery, the locket that proves who sent you.
- **Long lists** are grouped, searchable, and put what matters here first: the errand with this person, facts about this town, people they are tied to.
- **Checks show on the intent,** skill and DC, before it is chosen ([Checks](#checks)).

# Generators

A generator is a node of its own, written `@name` or `@name:parameters` where lines are listed as text. It expands into a subtree of NPC and player lines from banks, handles its own branches (yes, no, not enough money), and leaves through its `done` pin when finished, as Arcanum's returned to the line's next.

| Generator | Who | Expands into | Arcanum's equivalent |
| --- | --- | --- | --- |
| `@greeting` | NPC | The opening line, from the greeting tests below | Greeting (G:) |
| `@money:<amount>` | NPC | Asks for money in the voice of their class; yes, no, can't afford | Money (M:) |
| `@barter` | PC | Asks to trade; opens the trade screen | Barter (B:) |
| `@use_skill:<skill>` | PC | Asks the NPC to repair, heal, identify; price and item choice | Use skill (U:) |
| `@train:<skill>` | PC | Asks for training; the NPC answers by their own level | Training |
| `@cast:<spell>` | PC | Asks for a spell: a blessing, a cure, a ward | Zap (Z:) |
| `@ask` | PC | Opens the topics this person can talk about: places, people, news, history | Ask a question (K:) |
| `@directions:<place>`, `@mark:<place>` | PC | Asks the way; `@mark` also marks the map, at the accuracy the NPC knows it | Directions, x marks the spot (X:) |
| `@rumor[:<ids>][:<price>]` | Both | Asking for or offering rumors the NPC knows; can charge, which inserts `@money` | Rumor |
| `@quest:<id>` | Both | Asking about work, or the NPC speaking to the quest's current state | Quest (Q:) |
| `@story` | PC | Asks about what the world is talking about right now | Check story state |
| `@insult` | Both | An insult by class, or by what the NPC dislikes about the player | Insult |
| `@yes`, `@no`, `@thanks`, `@sorry`, `@never_mind`, `@more`, `@bye` | PC | One line from a bank, for variety | Yes, no, appreciate, sorry, forget it, more questions, exit |
| `@about_self`, `@about:<tie>` | PC | Asks about their job, family, a person they are tied to ("my cousin in Highbridge") | (new) |
| `@wants` | PC | "Is there anything you need?", answered from their desires | (new) |

Letters are given where the videos name them. Mods register generators, like any registry. Generators are code; a reusable group of authored lines, such as a farewell every guard shares, is a subgraph instead ([Authoring](#authoring)).

## The Greeting

Arcanum's greeting was its most complicated generator and the source of most of its reactivity: whatever is most remarkable about the player is what the NPC opens with. Tests run in order; the first one that fires picks the line, and its rule says whether the conversation goes on or the NPC refuses to talk. A dialog can skip any test or override its line.

| # | Test | Typical result |
| --- | --- | --- |
| 0 | The NPC is dead (the player is talking with the dead by magic) | A line from the grave. Nearly always overridden |
| 1 | The player brought something alarming: a summoned creature, a drone, a machine that walks | Fear and refusal; a mage or engineer makes a dry remark and goes on |
| 2 | The player looks strange: invisible, transformed, glowing with an aura, in a mech suit | By effect: fear and refusal, a joke, or a comment and go on |
| 3 | What the player wears: nearly nothing, soot and grease, heavy armor in town, a weapon drawn | A comment by class and go on; a drawn weapon makes guards wary |
| 4 | Something the player did that this NPC knows: a famous deed, a crime, the factory's smoke over their fields | From [Knowledge and News](Knowledge%20and%20News.md); the best moment to show the world noticed |
| 5 | The NPC's own state: grieving, injured, busy at work, it's the middle of the night | A short line; may end the conversation |
| 6 | Reaction and whether they've met: first meeting or again, in seven bands | By class when friendly, by what they dislike when not |

The last test always fires, so every greeting has a line. Shopkeepers are the best showcase, as Tim Cain points out: "first time in the shop?" against "back again, my best customer", or, when they dislike the player, the same words said sarcastically.

## Reaction

Each person has a reaction to each player, from -100 to 100, in Arcanum's seven bands:

| Band | From | Lines by |
| --- | --- | --- |
| Love | 80 | Class |
| Friendly | 50 | Class |
| Courteous | 20 | Class |
| Neutral | -19 | Class |
| Suspicious | -20 | What they dislike |
| Dislike | -50 | What they dislike |
| Animosity | -80 | What they dislike |

- **The start** comes from the player's standing with the person's factions ([Factions and Hostility](Factions%20and%20Hostility.md)), the player's charisma modifier, and the person's traits.
- **It changes** with gifts, help, insults, crimes they saw, and actions in dialog.
- **It is stored only once it changes,** as part of the person's overrides ([What Is Saved](Population.md#what-is-saved)). Not having met is the default.
- **It moves prices** ([Trade](Trade%20and%20Quests.md#trade)) and decides whether the NPC helps at all.
- **"What they dislike"** replaces Arcanum's race banks, since players here are one people: an outsider, an engineer who digs up the land, someone they've heard bad things about.

## Checks

- **A check is a d20 roll** plus the player's modifier ([5e-Style Stats](../Gameplay/Abilities.md#5e-style-stats)) against a DC: persuasion and deception from charisma, intimidation from charisma or strength, insight from wisdom, recall from intelligence.
- **Shown, as in Baldur's Gate 3:** the line shows the skill and DC before it's chosen, and the roll is shown when it is made. Failing is allowed and goes somewhere, not just "no".
- **Seeded:** the roll comes from `hash(person, player, line, day)`, so reloading or asking again the same day gives the same answer. That stops save-scumming without a rule against it.
- **With `use_averages` on** ([Averages](../Gameplay/Abilities.md#averages)) a check passes when its chance is at least half.
- **Passive checks:** some lines appear only when a passive score passes (insight notices a lie, recall knows the history), with no roll.

# Text

- **Templates:** `{player.name}`, `{npc.name}`, `{npc.job}`, `{place}`, `{tie.kin.name}`, `{fact.subject}`, and the speaker's settlement and its history: `{settlement.revered}`, `{settlement.rival}`, `{settlement.specialty}` ([Character](Settlements.md#character)). A line that needs a value the person doesn't have isn't picked.
- **Banks are KVT lists of lines,** not graphs, tagged with when they fit: class, culture, reaction band, traits, first meeting or not. Picking one uses `hash(person, bank, day)`, so a person says the same thing twice in a row but not every day.

## Forms and Agreement

Arcanum kept a second column for every line addressed to a woman. That is one case of a bigger problem that text games like Inform have to solve: languages change words by who is speaking, who is listening, how many listeners there are, how formal it is, and the grammatical gender and number of the things named. Russian changes "I agree" by the speaker's gender, French and German by how formal the speaker is with the listener and by how many are listening, Japanese and Korean by politeness level, and articles and adjectives agree with nouns in most European languages. A female column covers one of these for one side.

**So a line has one text per language, and each language chooses its forms by rules,** from facts the game already has:

| Fact | Comes from | Example of what it changes |
| --- | --- | --- |
| Speaker's gender | The person | Russian verbs and adjectives about the speaker |
| Listener's form of address | The player's choice in the character creator | Words that agree with the person addressed |
| How many are listening | One player, or a party ([States](Trade%20and%20Quests.md#states)) | Plural "you": French *vous*, German *ihr* |
| Register: formal, familiar or rude | Class difference, reaction band, relationship (kin, friend, stranger), culture customs | *tu* or *vous*, *du* or *Sie*, Japanese politeness levels |
| Relationship and opinion | Ties and reaction ([Reaction](#reaction)) | Terms of address: "friend", "cousin", "stranger" |
| A named thing's grammar | Each name and item per language: gender, number, whether it is a proper name | Articles and agreement: *le* or *la*, *ein* or *eine*, "a" or "an" |
| A number | Counts in templates | Plural forms by the language's rules (Russian has three) |

- **English writes plain text** and almost never selects. A language adds selectors only where it needs them, so writers aren't asked to imagine every language's needs, and translators aren't limited to the English author's columns. This is the model of Mozilla's Project Fluent (messages with selectors on variables, and terms that carry grammatical attributes); the format follows it, with a library if a maintained Java one fits, or a small implementation of the same ideas. For example, with "You're late." in English:

  ```
  # fr
  dialog.gate_guard.late = { $register ->
      [familiar] { $listeners -> [one] Tu es en retard. *[other] Vous êtes en retard. }
     *[formal] Vous êtes en retard.
  }
  ```

- **The player's form of address** is chosen once (as in the character creator), and each language maps it to its own grammatical options, with a neutral wording or a default where a language has nothing better.
- **Register is worked out once per line,** not by writers: a noble to a beggar, a friendly smith to a regular, a guard who dislikes the player. Each language maps formal, familiar and rude to its own forms; English mostly ignores it, or picks "sir" over "friend".
- **Names and items carry their grammar** per language, as Inform objects carry an article and a gender: a generated town name gets its gender and whether it takes an article from the culture's name rules.
- **The checker** tests each language's entries: every selector has a default, every variable exists, every named term has the attributes its selectors read.


# Barks

Any line can be floated over a person's head instead of spoken in a conversation, as Arcanum did; when it is floated, its actions don't run. Barks come from the same tests as greetings (a comment on the player's odd hat as they pass) and from what the person is doing (a merchant calling out wares, guards talking about the bandits). They are the cheapest way to make a town feel aware. Barks about what a player just did are rules on action events, shared with text commands ([Shared With Text Commands](People.md#shared-with-text-commands)).

# Conversations in Play

- **The world doesn't pause.** In multiplayer it can't, and in single player Lotomation's world only stops for the pause menu. A conversation is a panel; the NPC stops and faces the player, and is told by the AI to stay put while it lasts.
- **One player at a time:** others who walk up hear an "I'm busy" bark. Players near a conversation can see its lines as speech bubbles, so a group can follow along.
- **Leaving ends it:** walking away or being attacked ends the conversation with a bark.

# Authoring

Dialog is edited as a graph in the asset editor, on the same graph editor the texture graphs use and the mesh graphs will. Hand-typed ids are what break first in a text dialog format, and a graph makes them the editor's job. IkalaScript's `yield` and `goto` could also express dialog, but every line would be code, which is wordier than text with settings and generators plugged in.

- **Node types:** NPC line, player line, check (pass and fail pins), alternatives (one pin per candidate, tried top to bottom), branch, a node per generator, condition and action nodes ([Conditions and Actions](#conditions-and-actions)), script, end, and subgraphs.
- **Reusable groups are subgraphs,** as with textures: a graph file placed in another as one node, its Input and Output nodes becoming the node's pins. The base dialog, a guard's shared farewell, or a merchant's haggling are subgraphs a writer builds; generators are the code-made equivalent and sit in the same node list.
- **The checker runs as you edit** and marks nodes the way a texture subgraph shows a broken link: lines nothing reaches, replies that go nowhere, checks without a fail link, unknown functions in Expression nodes, actions that can never run, unknown generators or script labels, and missing text for a language. The same checker runs as a command and a test over all shipped dialog.
- **A text panel** beside the canvas edits the selected line's words in full, one language at a time, and previews them for a chosen speaker and listener; a node shows only the start of its text.
- **An outline view** lists the same nodes as indented rows, for dialogs too big to read on a canvas (Arcanum's largest ran to hundreds of lines). Selecting a row selects its node.
- **A preview:** pick a person or make one up, set flags, reaction and quest states, and click through the conversation with generators expanded and the path lit on the graph. This is the biggest help to writers and could come after the first dialogs ship.
- **Banks get their own view,** a table of lines with their tags, filtered by class, band or culture, since they are lists, not graphs. Banks can be drafted with help, including from a language model at authoring time, then edited by hand. That keeps the cost of thousands of bank lines down while what ships is fixed and reviewed.
- **IkalaScript stays for logic and timing,** through script nodes: a guard walking the player to the gate while talking, a scene where people speak in turn. Its `yield` and `goto` suit those better than plain lines.

## What the Graph Editor Needs

The graph editor gives node and pin types no meaning, so most of this is registering dialog's own types. Five things are new in the editor itself, and each is general enough for the mesh graphs to use too:

- **Many links into one input.** The editor keeps each input to one link, which is right for data; a dialog line is reached from many places (every "anything else?" leads back to one line). A pin type gets a flag allowing many links in. Turning the links around instead would read backwards.
- **Pins per node.** A node type's pins are fixed, but each NPC line has its own number of replies. An NPC line node grows a pin per reply, each with its own id (`r1`, `r2`) saved in the file, so reordering replies never breaks a link.
- **Loops.** Dialog goes in circles; texture evaluation refuses cycles. The check belongs to the caller: dialog allows them in flow links and refuses them in value links.
- **Values typed on the pin.** An unlinked texture input takes a fixed default for its type; an unlinked value input in dialog (a DC, an amount of money, an item) shows a field on the node for its value, saved as a setting of the same name. Flow pins are also drawn differently from value pins, so the conversation's path stands out.
- **The text panel and the outline view** above.

## Language Models at Runtime

Tim Cain hopes that language models could do this kind of system with far more variety. It is possible as a mod: the generator picks the line and the facts as now, and a model rephrases it in the person's voice. It is not planned for the base game: it needs a model on the player's machine or a service, it is slow, it can say things the game doesn't know or allow, and it breaks the seeded, repeatable answers above. The data in this note (facts, traits, reaction, the chosen line) is exactly what such a mod would need, so nothing here blocks it.

# Costs

- **Code:** medium. The dialog engine, generators, the expression functions and their nodes, actions, the panel, checks and barks. The greeting is the largest single generator.
- **Content:** the largest cost of the whole People plan. Arcanum-style variety needs banks per class and reaction band: the greeting alone is 7 bands, about 11 classes, first and later meetings, a few lines each, so several hundred lines, before rumors, quests, insults and the rest. A first version can cut classes to four or five and grow from there.
- **Writing tools:** medium, and far less than a separate dialog editor, since the canvas, history, files and subgraphs exist. About three to four weeks of graph editor additions ([What the Graph Editor Needs](#what-the-graph-editor-needs)), two to three for the dialog node types, condition and action nodes turned into expressions, the checker and the loader, and two to three for the preview, which can wait.

# Open Questions

- **The form-of-address choices** the character creator offers, and how each shipped language maps them.
- **How many classes** the first version needs before the banks feel varied.
