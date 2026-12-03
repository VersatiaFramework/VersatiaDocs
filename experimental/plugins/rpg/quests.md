---
title: VersatiaRpg-Quests
counterpart: /admin/experimental/rpg/quests
description: How your plugin starts, moves and ends a player's quests with VersatiaRpg-Quests, adds kinds of conditions of its own and follows every change through events.
---

import CodeCards, {CodeCard} from '@site/src/components/CodeCards';

# VersatiaRpg-Quests

VersatiaRpg-Quests runs quests whose objectives form a state machine: a quest goes from a start
objective through stages to a finish, which completes it, or a fail. The quests are files the server
writes; with VersatiaRpg-Characters every character runs quests of its own, and without it every
player. Where each one is lives in the database, saved at every change.

:::admin

Writing quests, the conditions of objectives, the journal and the commands are on the
[VersatiaRpg-Quests](/admin/experimental/rpg/quests) page of the server admin guide.

:::

## Quests of a player {/* #quests-of-a-player */}

Your plugin injects `Quests`, with `@ConditionalOnPlugin("VersatiaRpg-Quests")` on the class when it
runs without it too. A quest is named by its id, its file's path under `quests/` without `.yml`
(`town/landfall`):

| Member | Does |
|---|---|
| `ids` | the ids of the quests read |
| `status(player, quest)` | `NOT_STARTED`, `ACTIVE`, `COMPLETED` or `FAILED`; `null` while the player plays no character |
| `objective(player, quest)` | the objective an active quest is at, or the ending an ended one reached |
| `active(player)` | the ids of the quests the player runs now |
| `start(player, quest, entry, anew)` | starts a quest, at the start objective `entry` or its first; a quest run before starts again only `anew` |
| `move(player, quest, objective)` | moves it to a stage its objective leads to, or to any ending |
| `complete(player, quest)` | completes the objective it is at, when every condition of it is met, and goes on to its `next` |
| `finish(player, quest)`, `fail(player, quest)` | ends it at its first finish or fail |
| `remove(player, quest)` | forgets it, so the player may start it again |

A change answers a `QuestResult`: `DONE`, or why it did not happen, such as `NO_OWNER` (the player
plays no character), `UNKNOWN_QUEST`, `ALREADY_STARTED`, `NOT_ALLOWED` (the quest does not lead
there), `CONDITIONS_UNMET` or `DENIED` (a plugin denied the start; the player read why). Every change
tells the player and fires an event ([Events](#events)). Call it on the server thread.

## Conditions of your own {/* #conditions-of-your-own */}

An objective lists `conditions`, each a kind and its value; VersatiaRpg-Quests brings `kill`,
`item` and `region`. A kind of your own is an `ObjectiveCondition`, named ending in `Condition` and
added with `addCondition` in a `PLUGIN_START_ONLY` function, so that the quests, read once the server
has started, find it:

<CodeCards>
<CodeCard title="LevelCondition.kt">

```kotlin
@ConditionalOnPlugin("VersatiaRpg-Quests")
class LevelCondition(private val plugin: Plugin, private val quests: Quests) : ObjectiveCondition<Int> {
    @AutoInvoke(Phase.PLUGIN_START_ONLY)
    fun register() = quests.addCondition(plugin, "level", this)

    override fun read(value: QuestValue) = value["level"].int()

    override fun progress(player: Player, value: Int) = ConditionProgress(minOf(player.level, value), value)

    override fun describe(value: Int) = Component.text("Level $value")
}
```

</CodeCard>
<CodeCard title="plugins/VersatiaRpg-Quests/quests/guard.yml">

```yaml
title: "The Guard"
objectives:
  start:
    type: start
    text: "Come back when you are stronger."
    completion: auto
    next: hired
    conditions:
      - level: 10
  hired: {type: finish, text: "You are hired."}
  left: {type: fail, text: "You left."}
```

</CodeCard>
</CodeCards>

`read` turns the entry into your value when the quests are read, a mistake failing them with its
place (`value.fail(...)`); `progress` says how much of it a player has, `3/5` in the journal;
`consume` takes what it uses up when the objective completes, and `keys` names the keys its entry may
hold besides the kind's own, such as `amount`. A kind belongs to one plugin, and goes when it stops.

## In dialogues {/* #in-dialogues */}

With [VersatiaNpcs](../npcs.md#adding-to-dialogues) on the server, VersatiaRpg-Quests registers the
dialogue action `quest`, which starts, completes, moves and ends quests, and the condition `quest`,
which asks where a player is with one; the admin guide's
[In dialogues](/admin/experimental/rpg/quests#in-dialogues) shows how a dialogue writes them.

## Events {/* #events */}

| Event | When | A listener can |
|---|---|---|
| `QuestStartEvent` | before a player starts a quest | deny it with `deny(reason)`, a sentence the player reads |
| `QuestStartedEvent` | after a player started a quest | give what the quest starts with |
| `QuestObjectiveChangedEvent` | after an active quest went to another stage; `cause` is `COMPLETE`, `MOVE` or `BACK` | follow the player's way through it |
| `QuestCompletedEvent` | after a quest reached a finish | give its reward |
| `QuestFailedEvent` | after a quest reached a fail | take back what it lent |
| `QuestRemovedEvent` | after a quest was forgotten for a player | forget its own data of that quest |

Each carries the `player` and the `quest`, and the objectives it went between. The repository's
[docs/events.md](https://github.com/VersatiaFramework/VersatiaRpg/blob/master/docs/events.md#versatiarpg-quests)
describes them in full.

## Corner cases {/* #corner-cases */}

- **A kind registered after the server started** reads the quests again, so a file naming it is read
  then.
- **A deleted character** takes its quests along, without `QuestRemovedEvent`.
