---
title: VersatiaNpcs
counterpart: /admin/experimental/npcs
description: What VersatiaNpcs adds to Citizens NPCs, and how your plugin offers skins, adds actions and conditions to dialogues, and listens to conversations.
---

import CodeCards, {CodeCard} from '@site/src/components/CodeCards';

# VersatiaNpcs

VersatiaNpcs adds to [Citizens](https://citizensnpcs.co/) NPCs what a server builds its world with:
an NPC walks the points of its route round and round, builders draw the route in game with a tool
that shows every point and the path the NPC will really take, an NPC wears a skin chosen by name
from the sources plugins offer, such as the looks of a class, and it speaks a dialogue: a file of
nodes and choices shown in a window, which remembers where each player left it. Citizens keeps the
NPCs themselves; VersatiaNpcs keeps their routes, skins and dialogues.

Your plugin works with it in three ways: it offers skins, it adds to what dialogues can do, and it
listens to conversations. Everything else about the NPCs goes through the Citizens API and its
events.

:::admin

Installing VersatiaNpcs, editing NPCs in game, writing dialogues and its files are on the
[VersatiaNpcs](/admin/experimental/npcs) page of the server admin guide.

:::

Add VersatiaNpcs to the build with `compileOnly("dev.versatia:VersatiaNpcs:0.0.1")`, put it under
`softdepend:` in `plugin.yml` and mark every class naming it with
`@ConditionalOnPlugin("VersatiaNpcs")`, so your plugin runs without it.

## Offering skins {/* #offering-skins */}

A builder gives an NPC a skin with `/npcs skin set <source> <path…>`: the name of a source, then the
words of the skin's path. VersatiaNpcs registers its own `skins.yml` as the source `npcs`; your
plugin adds a source by injecting `NpcSkins` and registering an `NpcSkinSource` under a name. The
source lists the paths of its skins, words separated by `/`, and gives the texture of each: the
value and Mojang's signature, as mineskin.org gives them.

The source is a bean of your plugin, registered as it starts and reloads:

```kotlin title="OutfitSkinSource.kt"
@ConditionalOnPlugin("VersatiaNpcs")
@LocalBean
class OutfitSkinSource(private val npcSkins: NpcSkins, private val outfits: Outfits) : NpcSkinSource {
    @AutoInvoke(Phase.PLUGIN_RELOAD_OR_START)
    fun register() = npcSkins.register("outfits", this)

    override fun paths() = outfits.all().map { "${it.kind}/${it.name}" }

    override fun texture(path: String) = outfits.at(path)?.texture
}
```

An outfit holds its texture as a `SkinTexture(value, signature)`. `/npcs skin set outfits guard red`
then dresses the selected NPC in the outfit at `guard/red`, and tab completion offers each word.
Registering again, at every start and reload of what the skins are read from, replaces the source
and dresses every NPC wearing one of its skins again, so a changed texture reaches the NPCs by
itself. Name a class that offers NPC skins after the role, ending in `SkinSource`.

## Adding to dialogues {/* #adding-to-dialogues */}

A dialogue file names actions in the `actions` of a node or a choice (`pay-tokens: 3`) and
conditions in the `if` and `unless` of a choice or a branch (`tokens: 3`), each a name, a colon
and a value; the admin guide's [Dialogues](/admin/experimental/npcs#dialogues) shows the whole
format. VersatiaNpcs has `checkpoint` and `flag` built in; your plugin adds names of its own by
injecting `Dialogues` and registering a `DialogueAction` or a `DialogueCondition` in a
`PLUGIN_START_ONLY` function, before the dialogues are read, once the server has started:

<CodeCards>
<CodeCard title="PayTokensAction.kt">

```kotlin
@ConditionalOnPlugin("VersatiaNpcs")
@LocalBean
class PayTokensAction(private val dialogues: Dialogues, private val tokens: Tokens, private val messages: Messages) :
    DialogueAction<Int> {
    @AutoInvoke(Phase.PLUGIN_START_ONLY)
    fun register() = dialogues.action("pay-tokens", this)

    override fun read(value: DialogueValue) = value.int().also { if (it < 1) value.fail("is not a number of tokens above 0") }

    override fun check(talk: Talk, value: Int) =
        if (tokens.of(talk.player) < value) messages["tokens.too-few"].get(arg("tokens", value)) else null

    override fun run(talk: Talk, value: Int) {
        tokens.take(talk.player, value)
    }
}
```

</CodeCard>
<CodeCard title="HasTokensCondition.kt">

```kotlin
@ConditionalOnPlugin("VersatiaNpcs")
@LocalBean
class HasTokensCondition(private val dialogues: Dialogues, private val tokens: Tokens) : DialogueCondition<Int> {
    @AutoInvoke(Phase.PLUGIN_START_ONLY)
    fun register() = dialogues.condition("tokens", this)

    override fun read(value: DialogueValue) = value.int()

    override fun test(talk: Talk, value: Int) = tokens.of(talk.player) >= value
}
```

</CodeCard>
<CodeCard title="dialogues/ferryman.yml">

```yaml
start: ask
nodes:
  ask:
    text: "Three tokens to cross, {player}."
    choices:
      - text: "Here they are"
        if: {tokens: 3}
        actions: [pay-tokens: 3]
        next: crossing
      - text: "Not today"
  crossing:
    text: "Hold on tight."
```

</CodeCard>
</CodeCards>

`read` turns the value written after the name into what the action or condition works with, when
the dialogues are read: `DialogueValue` gives it as `string()`, `int()`, `strings()`, a `list()` or
a map (`value["id"]`, `keys`), each failing with an error naming the place in the file, and
`fail(reason)` adds a mistake of your own (`Value at "nodes.ask.choices[1].actions[1].pay-tokens" is
not a number of tokens above 0`). A mistake fails the start or the reload of VersatiaNpcs, so the
admin learns of it before a player meets it. `Talk` says who talks to which NPC, in which dialogue,
at which node and choice.

Before a choice runs, VersatiaNpcs asks every action of it for `check`: a reason from any of them
blocks the choice, which the player sees in the `negative` tone with the reason under it, and a
click on it does nothing. Then the actions run, in their order. A condition decides whether a
choice shows at all, or which branch of `start` or `next` leads on. The actions of a node and of
the file's `on-open` are checked the same way when it opens, and run only when none refuses.

`check` sees the player before any action of the list runs. An action whose change another of the
same list must see (two `pay-tokens` in one choice, a `take` making room for a `give`) records it in
`talk.plan(key) { start }`: one object per list of actions, made by the first check asking for
`key`, a key of your plugin's own such as the class of what it holds, and passed on to every later
check of the list:

```kotlin title="PayTokensAction.kt"
class PlannedTokens(var left: Int)

override fun check(talk: Talk, value: Int): Component? {
    val planned = talk.plan(PlannedTokens::class) { PlannedTokens(tokens.of(talk.player)) }
    if (planned.left < value) return messages["tokens.too-few"].get(arg("tokens", value))
    planned.left -= value
    return null
}
```

Name a class adding an action after what it does, ending in `Action` (`PayTokensAction`), one
adding a condition after what it asks, ending in `Condition` (`HasTokensCondition`), and what a
check plans after what it holds, starting with `Planned` (`PlannedTokens`) and keyed by its class,
each in the package of the feature it serves, and register it in a `PLUGIN_START_ONLY` function: a registration
made later, once the server has started, reads every dialogue again.

The texts of dialogues take the [server's tags](/docs/messages/arguments#server-tags), with the
arguments `player` and `npc` in hand: a word that depends on the player is a `@ServerTag` class of
your plugin, which every other plugin's texts can use too. VersatiaNpcs adds `<npc:4>`, the name
of the NPC numbered 4.

## Whose progress {/* #whose-progress */}

Where a dialogue goes on and the flags it set are kept per player and NPC, in the database, so two
NPCs speaking one file each remember their own. A plugin of characters makes them per character,
as VersatiaRpg-Characters does:
`dialogues.owner { characters.playedBy(it)?.id }` names the UUID whose progress a player's
conversations use, null while they play none, which keeps them from talking to NPCs. One plugin of
the server decides; a click in a window opened for another character ends the conversation. When a character is deleted,
`dialogues.forget(account, character)` removes its progress, whether its player is online or not.
`dialogues.open(player, npc)` starts a conversation as a right click on the NPC does.

## Events {/* #events */}

| Event | When | A listener can |
|---|---|---|
| `DialogueStartEvent` | before a conversation with an NPC opens | deny it, with a reason the player reads |
| `DialogueChooseEvent` | a player clicks a choice, before its actions run | deny it, with a reason the player reads; the window shows the node again |
| `DialogueChoiceMadeEvent` | after the actions of a choice ran | read the choice and `next`, the node it leads to, null when the conversation ends |
| `DialogueEndedEvent` | after a conversation ended, with its `cause` | undo what it started |

`cause` is `CHOICE` (a choice leading to no node), `CLOSED`, `LEFT`, `INTERRUPTED` (VersatiaNpcs
reloaded or stopped) or `FAILED`. A conversation that opened ends with exactly one
`DialogueEndedEvent`. A plugin denying with `deny(reason)` hands a whole sentence from its own
messages; one cancelling without a reason shows VersatiaNpcs' `dialogue.denied`. The properties of
each are in the repository's
[docs/events.md](https://github.com/VersatiaFramework/VersatiaNpcs/blob/master/docs/events.md).

```kotlin title="DialogueRules.kt"
@ConditionalOnPlugin("VersatiaNpcs")
@LocalBean
class DialogueRules(private val combat: CombatTags, private val messages: Messages) : Listener {
    @EventHandler
    fun onStart(event: DialogueStartEvent) {
        if (combat.isTagged(event.player)) event.deny(messages["combat.no-talk"].get(arg("npc", event.npc.name)))
    }
}
```

## Corner cases {/* #corner-cases */}

- **NPCs keep their skins without the source.** The texture goes onto the Citizens skin trait with
  its signature, so an NPC wears it while the plugin that offered it is stopped or gone, and Citizens
  never asks Mojang for it. When the source is back without that path, the NPC keeps what it wears
  and the log names the skin.
- **A name belongs to one plugin.** Registering a name another plugin registered fails, naming that
  plugin; your plugin's sources go when it stops.
- **Paths are words.** A path is split at `/` into the words a builder types, so a word holds no
  space; the source's own order is the order tab completion offers.
- **Registering after the start reads the dialogues again**, and a plugin that stops takes its names
  with it: a dialogue still naming one fails where it is used, ending the conversation, until it is
  read again.
- **An action that throws** ends the conversation: the player reads that the NPC cannot talk now,
  the log names the dialogue and the exception. Actions that ran before it are not undone, so keep
  what can fail in `check`.
- **Without VersatiaModule-Database no dialogue is read**, so nothing of yours is called.
