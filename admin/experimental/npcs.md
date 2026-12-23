---
title: VersatiaNpcs
counterpart: /experimental/plugins/npcs
description: Installing VersatiaNpcs, editing Citizens NPCs in game with its tool, drawing their patrol routes, giving them skins and writing the dialogues they speak.
---

# VersatiaNpcs

VersatiaNpcs adds to [Citizens](https://citizensnpcs.co/) NPCs what you build a world with: an NPC
walks the points of its route round and round, you draw the route in game with a tool that shows
every point and the path the NPC will really take, an NPC wears a skin you choose by name, from
`skins.yml` or from another plugin, such as the looks of a class, and it speaks a dialogue you
write, which remembers where each player left it. Citizens keeps the NPCs themselves.

## Installing {/* #installing */}

Put `VersatiaNpcs-0.0.1.jar` into `plugins/` next to VersatiaCore and Citizens, and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaNpcs runs on it |
| Citizens | required | the NPCs: a build for Minecraft 26.3, 2.0.44 or later |
| CommandAPI | optional | `/npcs`, without which NPCs cannot be edited; routes, skins and dialogues already set keep working |
| VersatiaModule-Database | optional | dialogues, which keep each player's progress in the database; without it no dialogue is read and the log says so |

## Editing NPCs {/* #editing-npcs */}

You edit NPCs as you edit regions, with a tool in your main hand (a blaze rod named NPC tool):

1. Look at an NPC and type `/npcs edit`. You get the tool, the NPC is selected and its menu shows in
   the chat: rename, type, turning to players, skin, route, delete. `/npcs edit <id>` edits one out
   of sight; looking at none, `/npcs edit` gives the tool alone.
2. A right click on an NPC selects it, or lets it go when it is selected. A left click on a block,
   with no NPC selected, offers to create one there (`/npcs create <name>`).
3. `/npcs route edit` (Draw a route in the menu) makes right clicks add points to the selected
   NPC's route. A left click on a point picks it and the next right click moves it there; a left
   click while sneaking removes it. The action bar shows how many points the route has.
4. `/npcs place` (Place it with the tool) makes right clicks move the NPC instead.
5. `/npcs stop` ends editing and takes the tool away; leaving the server does too.

While you select an NPC, every player holding the permission sees its route: a hologram over each
point with its number, an outline of the block it stands on, sparks along the path Citizens
measured and flames along a leg too long for its pathfinder, whose points are outlined in red. Such
a leg is one the NPC will not walk: add a point between.

## Commands and permission {/* #commands */}

All of `/npcs` needs `versatia.npcs.command.npcs` (op by default). An `<id>` is the NPC's number in
Citizens, which `/npc list` shows.

| Command | Does |
|---|---|
| `/npcs edit [id]` | edits the NPC you look at, or the one numbered so, with the tool; gives the tool alone when there is none |
| `/npcs stop` | ends editing and takes the tool away |
| `/npcs create <name>` | creates a player-shaped NPC where the tool offered it, else where you stand, and edits it; the name is the rest of the line |
| `/npcs delete <id> [confirm]` | deletes an NPC with its route and skin, after you confirm |
| `/npcs rename <id> <name>` | renames an NPC |
| `/npcs type <id> <type>` | makes it another living entity type |
| `/npcs look <id>` | switches whether it turns to players near it |
| `/npcs skin set <source> <path…>` | dresses the selected NPC in a skin ([Skins](#skins)) |
| `/npcs skin clear` | takes that skin off |
| `/npcs dialogue set <id>` | makes the selected NPC speak a dialogue ([Dialogues](#dialogues)) |
| `/npcs dialogue clear` | makes it speak none |
| `/npcs dialogue reset [player] <id>` | an online player, you without a name, starts that dialogue anew, with every character of theirs and every NPC |
| `/npcs place` | right clicks with the tool move the selected NPC |
| `/npcs route edit` | right clicks with the tool edit the selected NPC's route |
| `/npcs route add [here] [position]` | adds a point at the block you look at, or where you stand with `here`, last or at a position |
| `/npcs route list` | lists the points of the selected NPC's route |
| `/npcs route remove <position>` | removes a point |
| `/npcs route clear` | removes the whole route |

## Skins {/* #skins */}

`/npcs skin set` takes the name of a source and the words of a skin's path, and tab completion
offers each word. The source `npcs` is VersatiaNpcs's own `skins.yml`; other plugins add sources of
their own, such as VersatiaRpg-Characters, which offers its looks as `characters`
(`/npcs skin set characters warrior default`).

```yaml title="plugins/VersatiaNpcs/skins.yml"
village:
  smith: {value: "ewogICJ0aW1l...", signature: "QDBxAm9v..."}
  guards:
    captain: {value: "ewogICJ0aW1l...", signature: "kR3fT0aX..."}
```

Group skins as you like, to any depth: an entry with a `value` and a `signature` is a skin, any
other a group, and the words of its path name it (`/npcs skin set npcs village guards captain`).
Groups and skins are named with 1 to 64 lower-case letters, digits, `_` or `-`. The value and the
signature are those mineskin.org gives for a skin's PNG file, copied whole. `/versatia reload npcs`
reads the file again and dresses the NPCs wearing its skins anew; a mistake fails the start or the
reload, naming its place.

## Dialogues {/* #dialogues */}

A dialogue is a file of `plugins/VersatiaNpcs/dialogues/`, in folders as you like; its id is its
path without `.yml` (`town/ferryman`). The file names the NPCs that speak it in `npcs`, or
`/npcs dialogue set town/ferryman` makes the selected NPC speak it (the Dialogue line of its menu
too); several NPCs may speak one. A right click on the NPC opens a window: the NPC's name, the text
of a node and its choices, which the player clicks, and a Goodbye button.

```yaml title="plugins/VersatiaNpcs/dialogues/town/ferryman.yml"
npcs: [12, Ferryman]
start:
  - if: {flag: refused}
    then: grumpy
  - greeting
nodes:
  greeting:
    text: |-
      Another traveller. Where to, {player}?
      <hint>The ferry leaves at dawn.</hint>
    choices:
      - text: "To the island"
        next: island
      - text: "Nowhere with you"
        actions: [flag: refused]
  island:
    text: "Hop in, then. Come back when you need me."
    actions: [checkpoint: back-again]
  back-again:
    text: "Back again? Same place?"
    choices:
      - text: "Yes"
        next: island
      - text: "Not now"
  grumpy:
    note: The player turned him down once
    text: "{npc} looks the other way."
```

- `npcs` names the NPCs that speak the file: a number, a name, or a list of both. A name gives the
  dialogue to every NPC so called, NPCs placed later included. An NPC is in the `npcs` of one file
  at most, and the dialogue `/npcs dialogue set` chose wins over it.
- `on-open` holds actions run at every opening, before those of the node, also when the
  conversation goes on at a checkpoint; a `checkpoint` without a value there names the node opened.
- `start` names the node a conversation opens at, and `next` the node a choice leads to: a node's
  name, or a list of branches, each `if`/`unless` conditions with `then` and a node, the last one a
  node alone, taken when no other is. A choice without `next` ends the conversation.
- A node has a `text` and may have `choices` and `actions`, which run each time it opens. A choice
  has a `text` and may have `next`, `if`, `unless`, `actions` and an `id`, which plugins and their
  events see (its position from 1 otherwise). `note` is yours, for whoever reads the file.
- `if` shows a choice, or takes a branch, when all its conditions hold, `unless` when none does; a
  choice whose conditions fail does not show.
- Texts are [MiniMessage](../messages.md) with the styles of your server and two arguments,
  `{player}` and `{npc}`, and the tags plugins add to every message of the server: `<npc:4>` writes
  the name of the NPC numbered 4, and other plugins add tags of their own, such as `<class>` of
  VersatiaRpg-Characters.

VersatiaNpcs has these actions and conditions built in; other plugins add their own, such as
`give` and `take` of [VersatiaRpg-Items](rpg/items.md#in-dialogues), `give-money` of
[VersatiaRpg-Economy](rpg/economy.md#in-dialogues) and `quest` of
[VersatiaRpg-Quests](rpg/quests.md#in-dialogues), and an unknown name fails the
reading, listing every name there is.

| Name | Kind | Value | Does |
|---|---|---|---|
| `checkpoint` | action | none, or a node | the next conversation with this NPC in this dialogue opens at that node; in a choice, without a value, at the node the choice leads to |
| `flag` | action | a name | remembers the flag for the player in this dialogue with this NPC |
| `experience` | action | a number above 0 | gives the player that many experience points (`experience: 15`) |
| `flag` | condition | a name, or a list | holds when the player has every flag named, in this dialogue with this NPC |
| `npc` | condition | an NPC's number, or a list | holds when the player talks to that NPC, for a dialogue several NPCs speak |

A choice whose action cannot run now (an item the player lacks, for an action of another plugin)
shows in the `negative` tone with the reason under it, and a click on it does nothing. The actions
of one list are checked in the order written, each against what the ones before it will leave: a
`take` makes room for a `give` after it, and two `give` need room together.

Dialogues are read once the server has started, at every `/versatia reload npcs`, and when a file of
the folder changed, at the next conversation, so a file you upload speaks at once. All files are
read or none: a mistake fails the reading, naming the file and the place in it, and the dialogues
read before stay; while a changed file fails, a player with the permission reads why at every
conversation. A node nothing leads to, an NPC speaking a dialogue that no file holds and an NPC two
ways give a dialogue are named in the log. Where each player's dialogues go on and their flags are
kept in the database, per player and NPC, or per character and NPC with
[VersatiaRpg-Characters](rpg/characters.md), where a player in the lobby talks to no NPC: two NPCs
speaking one file each remember their own. `/npcs dialogue reset` forgets one dialogue with every
NPC.

## Files {/* #files */}

```yaml title="plugins/VersatiaNpcs/config.yml"
editor:
  tool: BLAZE_ROD
  reach: 200
  point-block: ORANGE_STAINED_GLASS
  too-far-block: RED_STAINED_GLASS
  mark-glow: true
```

`tool` is the item you edit with, `reach` how far a click into the air reaches and how far
`/npcs edit` finds the NPC you look at, in blocks. `point-block` outlines the block each point
stands on and `too-far-block` a point a too long leg goes through; an outline glows, seen through
the terrain, in the colour of the dye its block is made with, unless `mark-glow` is `false`.

`plugins/VersatiaNpcs/npcs.yml` holds each NPC's route, chosen skin and dialogue by its number; you
edit it with the tool, not by hand. `plugins/VersatiaNpcs/dialogues/` holds the dialogues you
write ([Dialogues](#dialogues)). `plugins/VersatiaNpcs/messages/npcs.yml` holds what VersatiaNpcs says,
yours to word and translate ([Editing messages](../messages.md)).

## Corner cases {/* #corner-cases */}

- **An NPC keeps its skin without its source.** The skin is stored on the NPC in Citizens, so it
  stays while the plugin that offered it is stopped or gone, and Citizens never fetches it from
  Mojang. A skin its source no longer gives stays on the NPC, and the log names it.
- **An NPC that cannot reach a point** tries three times, then stands until its route changes, and
  the log names the point. Points of one route lie in one world.
- **Where a patrol starts:** an NPC spawning heads for the point of its route nearest to it, then
  goes on in order, from the last point back to the first.
- **Deleting an NPC with Citizens' own `/npc remove`** leaves its route in `npcs.yml`; delete NPCs
  with `/npcs delete`, which removes both.
- **A window closed with Escape** tells the server nothing: the conversation ends when the player
  next talks to an NPC. Only the last window shown answers a click.
- **A reload closes every open conversation**, so no click reaches a dialogue read before. A file
  read again because it changed leaves open windows as they are: the next conversation uses it.
- **Which dialogue an NPC speaks:** the one `/npcs dialogue set` chose, then a file whose `npcs`
  names its number, then one naming its name, as Citizens shows it. A number or a name in the
  `npcs` of two files fails the reading, naming both.
- **Progress follows the NPC and the file**: an NPC given another dialogue starts it anew, and goes
  on where it was when given the first one back; a checkpoint naming a node the file no longer has
  opens at `start`.
- **A dialogue that fails while a player talks**, through an action or a condition of a plugin that
  stopped or failed, ends the conversation: the player reads that the NPC cannot talk now, the log
  says why.
