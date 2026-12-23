---
title: VersatiaRpg-Quests
counterpart: /experimental/plugins/rpg/quests
description: Installing VersatiaRpg-Quests, writing quests whose objectives form a state machine, their conditions, the journal, the markers and the commands.
---

# VersatiaRpg-Quests

VersatiaRpg-Quests runs the server's quests: files of objectives that lead a player from a start
through stages to a finish, which completes the quest, or a fail. With VersatiaRpg-Characters every
character runs quests of its own, without it every player.

## Installing {/* #installing */}

Put `VersatiaRpg-Quests.jar` into `plugins/` and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRpg-Quests runs on it |
| VersatiaModule-Database | required | where each player is with their quests, in a SQLite file in `plugins/VersatiaRpg-Quests/` unless its `database.yml` names another database |
| CommandAPI | optional | `/quest` and `/quests` |
| VersatiaRpg-Characters | optional | quests for every character; without it, for every player |
| Citizens | optional | objectives completed at an NPC, particles above it and its distance on the action bar |
| [VersatiaRegions](../regions/index.md) | optional | the condition `region` |
| [VersatiaRpg-Items](items.md) | optional | its types in the condition `item`; without it, materials only |
| [VersatiaNpcs](../npcs.md) | optional | quests in its dialogues ([In dialogues](#in-dialogues)) |

## A quest {/* #a-quest */}

Every file of `plugins/VersatiaRpg-Quests/quests/` is a quest, its id the path without `.yml`; folders
keep them in order:

```yaml title="plugins/VersatiaRpg-Quests/quests/town/landfall.yml"
title: "Landfall"
objectives:
  start:
    type: start
    text: "Dry land at last. Talk to the captain."
    next: find-guard
    branches: [gave-up]
  find-guard:
    text: "The guards pay well. Bring two friend swords to <npc:6>."
    npc: 6
    near-distance: 10
    completion: npc
    next: done
    conditions:
      - item: friend_sword
        amount: 2
        consume: true
    checklist:
      - text: "Talk to the captain"
        done: true
      - "Find the guard"
  done:
    type: finish
    text: "The guard hired you."
  gave-up:
    type: fail
    text: "You turned the captain down."
```

| Key | Means |
|---|---|
| `title` | the quest's name players read |
| `type` | `start`, `state` (a stage, the default), `finish` or `fail`; a quest has at least one start, finish and fail |
| `text` | what the journal and the messages say of the objective; MiniMessage, with `{player}` and the server's tags such as `<npc:6>` |
| `next` | where completing the objective leads; for a stage that names none, the first finish |
| `branches` | other objectives a dialogue or a command may move the quest to |
| `npc` | the number of the Citizens NPC the player is sent to |
| `near-distance` | within so many blocks of that NPC the action bar says the objective is nearby (0, the default, never) |
| `completion` | what completes the objective once its conditions are met: `auto` (meeting them), `npc` (a right click on its NPC) or `dialogue` (a dialogue's action, the default) |
| `conditions` | what the objective asks for ([Conditions](#conditions)) |
| `checklist` | lines the journal shows under the objective, each ticked with `done: true` |

A quest may move to an objective its objective names in `next` or `branches`, or to any ending; never
back to a start, and its stages may not loop. A mistake keeps every quest from being read and names
its place in the log; the quests read before stay. A file changed while the server runs is read again
before a quest is next used, so writing quests needs no reload.

## Conditions {/* #conditions */}

| Condition | Value | Holds when |
|---|---|---|
| `kill: zombie` | a creature (`minecraft:zombie`), with `amount` (1 by default) | the player killed so many while the objective was active; an NPC never counts |
| `item: friend_sword` | a type of VersatiaRpg-Items, or a material (`minecraft:carrot`), with `amount` and `consume` | the player carries so many; with `consume: true` they are taken when the objective completes |
| `region: harbour` | a region of VersatiaRegions in the layer `objectives.region-layer` | the player stands in it |

Other plugins add conditions of their own. A right click on the NPC of an objective with
`completion: npc` whose conditions are not met tells the player what they still miss.

## The journal and the markers {/* #journal */}

`/quest` opens the journal, a book: the quests a player runs, each with the objective it is at, its
checklist and how far its conditions are met, then those completed and failed. With Citizens, the NPC
of each active objective has particles above it, which only that player sees, and the action bar
says how far the nearest one is:

```yaml title="plugins/VersatiaRpg-Quests/config.yml"
objectives:
  check-interval-ticks: 20
  region-layer: quest-regions
  marker:
    enabled: true
    particle: HAPPY_VILLAGER
    range: 48.0
  action-bar:
    enabled: true
journal:
  crafting-slot: false
```

`check-interval-ticks` is how often `completion: auto` objectives are checked and the markers drawn,
`particle` a particle without data, and `range` how near a player must be to see it.
`crafting-slot: true` also puts the journal in the top right corner of the inventory's crafting grid,
where a click opens it; it never leaves that corner. `/versatia reload quests` applies a change.

Every text is in `plugins/VersatiaRpg-Quests/messages/quests.yml`, yours to word. The style `quest`
colours a quest's name in every plugin's messages, and the scope `journal` of
`plugins/VersatiaCore/styles.yml` gives the names the journal uses darker colours, for the book's
light paper.

## Commands {/* #commands */}

| Command | Permission | Default | Does |
|---|---|---|---|
| `/quest` | `versatia.quests.command.quest` | everyone | opens your journal |
| `/quests start [player] <quest> [start]` | `versatia.quests.command.quests` | operators | starts a quest anew, at a start objective |
| `/quests next [player] <quest> <objective>` | the same | operators | moves it to an objective it leads to, or any ending |
| `/quests back [player] <quest> <objective>` | the same | operators | moves it back to an objective leading to the one it is at |
| `/quests complete [player] <quest>` | the same | operators | completes its objective, when its conditions are met |
| `/quests finish\|fail [player] <quest>` | the same | operators | ends it at its first finish or fail |
| `/quests remove [player] <quest>` | the same | operators | forgets it, so the player may start it again |
| `/quests list [player]` | the same | operators | lists the quests of a player online |

A `[player]` left out is you; the console names one.

With VersatiaRpg-Characters the commands reach the character a player plays now; a player in the lobby
has no quests.

## In dialogues {/* #in-dialogues */}

With [VersatiaNpcs](../npcs.md#dialogues) on the server, its dialogues move quests and ask about them:

```yaml title="plugins/VersatiaNpcs/dialogues/town/captain.yml"
start: greet
nodes:
  greet:
    text: "Looking for work?"
    choices:
      - text: "I am"
        if: {quest: {id: town/landfall, status: not-started}}
        actions: [quest: {id: town/landfall, action: start}]
      - text: "Here are the swords"
        if: {quest: {id: town/landfall, objective: find-guard}}
        actions: [quest: {id: town/landfall, action: complete}]
      - text: "Not for you"
        actions: [quest: {id: town/landfall, action: gave-up}]
```

| Name | Kind | Value |
|---|---|---|
| `quest` | action | `id`, and `action`: `start` (at the start objective `objective` names, or the first), `complete`, `finish`, `fail`, or the id of an objective to move to |
| `quest` | condition | `id`, and any of `status` (`not-started`, `active`, `completed`, `failed`), `objective` and `conditions-met` (`true` or `false`); every part given holds |

A choice whose `quest` action cannot be done now shows with the reason under it: what the player
still misses, `dialogue.conditions-unmet`, or `dialogue.unavailable`. The quest and the objectives a
dialogue names are checked when the dialogues are read; while the quest files have a mistake, they are
not.

## Corner cases {/* #corner-cases */}

- **A deleted character** takes its quests along.
- **An objective a changed file no longer has**: a quest at it stays there, out of the journal and the
  markers, until `/quests next` moves it.
- **Kills** count only toward the objective active when they happen; moving to another objective
  starts the count anew.
- **VersatiaRpg-Characters added later**: the quests players ran stay theirs, out of reach of their
  characters, which start with none.
