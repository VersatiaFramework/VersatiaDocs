---
title: VersatiaNpcs
counterpart: /experimental/plugins/npcs
description: Installing VersatiaNpcs, editing Citizens NPCs in game with its tool, drawing their patrol routes and giving them skins from skins.yml or another plugin.
---

# VersatiaNpcs

VersatiaNpcs adds to [Citizens](https://citizensnpcs.co/) NPCs what you build a world with: an NPC
walks the points of its route round and round, you draw the route in game with a tool that shows
every point and the path the NPC will really take, and an NPC wears a skin you choose by name, from
`skins.yml` or from another plugin, such as the looks of a class. Citizens keeps the NPCs
themselves.

## Installing {/* #installing */}

Put `VersatiaNpcs-0.0.1.jar` into `plugins/` next to VersatiaCore and Citizens, and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaNpcs runs on it |
| Citizens | required | the NPCs: a build for Minecraft 26.3, 2.0.44 or later |
| CommandAPI | optional | `/npcs`, without which NPCs cannot be edited; routes and skins already set keep working |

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

`plugins/VersatiaNpcs/npcs.yml` holds each NPC's route and chosen skin by its number; you edit it
with the tool, not by hand. `plugins/VersatiaNpcs/messages/npcs.yml` holds what VersatiaNpcs says,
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
