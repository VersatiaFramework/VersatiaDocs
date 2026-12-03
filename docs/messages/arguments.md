---
description: Arguments and their properties in messages, presentations of your own types and of the whole server, text without a file, and tags reading the arguments.
---

# Arguments and tags

import ExampleCard from '@site/src/components/ExampleCard';
import CodeCards, {CodeCard} from '@site/src/components/CodeCards';

A [message](index.md) shows the values the code hands over: `{name}` inserts an argument,
`{name.property}` one of its properties, and tags of your own can read the arguments too.

## Arguments and properties {/* #arguments-and-properties */}

`{name}` inserts the argument. `{name.property}` inserts one of its properties, and properties
chain: `{player.location.x}` is the x coordinate of the player's location. The text, not the code,
picks what to show, so a message file can switch from `{player}` to `{player.name}` without a
rebuild. An argument is never a tag:

```yaml title="Wrong: <player> and <world> are read as tags, and a tag that does not exist fails the load"
# error-next-line
joined: "<neutral><player> joined in <world>"
```

```yaml title="Right"
# fix-next-line
joined: "<neutral>{player} joined in {player.world}"
```

What a value offers depends on its type:

| Value                              | `{name}` inserts                  | Properties                                                        |
|------------------------------------|-----------------------------------|-------------------------------------------------------------------|
| `String`                           | the text, verbatim: tags in it are **not** parsed, so player input is safe | none |
| a number, `Boolean`, `Char`        | its text                          | none                                                              |
| `null`                             | nothing                           | none                                                              |
| `Component`                        | the component                     | `plain`                                                           |
| `Player`                           | the display name                  | `name`, `displayName`, `uuid`, `level`, `health`, `foodLevel`, `gameMode`, `ping`, `location`, `world` |
| any other `Entity`                 | its name                          | `name`, `type`, `uuid`, `location`, `world`                       |
| `OfflinePlayer`                    | the name, or the UUID             | `name`, `uuid`                                                    |
| `ItemStack`                        | the item name                     | `name`, `hoverable` (the name with the item's hover), `type`, `amount`, `maxStackSize` |
| `Location`                         | `x, y, z` as block coordinates    | `x`, `y`, `z`, `blockX`, `blockY`, `blockZ`, `yaw`, `pitch`, `world` |
| `World`                            | its name                          | `name`, `environment`, `time`, `players`                          |
| `Material`, `EntityType` and any other translatable value | its name in the viewer's language (`Component.translatable`) | none |
| a `List`, `Set`, any other `Iterable` or an array | the elements joined with `, `, each shown as an argument would be | `size` |
| a [`Presentable`](#your-own-values) | what its presentation says        | what its presentation says                                        |
| anything else                      | its `toString()`                  | none, unless [registered](#types-you-do-not-own)                  |

A value of a more specific type keeps its own row: a `Player` or an `ItemStack` is shown as above,
not as a translatable. Every value stands out by itself, in the server's
[`accent` style](styles.md#values-in-a-style); a player, an entity, an item, a location and a world
take the style named after them where the server defines one, and so does a value whose
[class](#your-own-values) or [registration](#types-you-do-not-own) names a style. Properties
are evaluated only when the text uses them, and once per call.
Argument names consist
of letters, digits, `_` and `-`; braces around anything else (`{}`, `{ x }`, `{1,2}`) are plain
text, so JSON or code in a message is left alone.

A backslash escapes a brace, as MiniMessage's `\<` escapes a tag, in the text and inside tag
arguments alike. Without it, a brace meant literally is read as an argument and the call fails
with `No argument "nick"; the arguments are: player`:

```yaml title="Wrong: {nick} is read as an argument"
# error-next-line
help: "Write {nick} in the template to insert your name, {player}."
```

```yaml title="Right"
# fix-next-line
help: "Write \\{nick} in the template to insert your name, {player}."   # shows {nick}
copy: "<click:suggest_command:'/template \\{nick}'>Copy</click>"        # suggests /template {nick}
```

In a double-quoted YAML string the backslash itself is written twice, as above; in a plain or
single-quoted one it is written once: `help: Write \{nick} ...`.

### Braces inside a tag {/* #braces-inside-a-tag */}

In the text a brace inserts the value's component. Inside the argument of a tag, where MiniMessage
reads a plain string, it inserts the value's plain text instead, escaped so that it can neither
end the argument nor open a tag:

```yaml
whisper: "<click:suggest_command:'/msg {player.name} '>Click to answer {player}</click>"
copy: "<insert:{player.name}>{player}</insert>"
```

An unquoted argument holding a brace is quoted for you. The text of `<hover:show_text:...>`, which
MiniMessage parses again, keeps the component.

## Your own values {/* #your-own-values */}

A class implements `Presentable` and says how it appears; `presentation { }` is a small builder
where everything is lazy:

```kotlin
class Offer(val item: String, val price: Price) : Presentable {
    override fun presentation() = presentation {
        component { text(item) }         // {offer}
        property("item") { item }        // {offer.item}
        property("price") { price }      // {offer.price}, and {offer.price.coins} if Price has that property
    }
}
```

A property may return anything an argument may be, which is how they chain. A presentation
without `component { }` can only be used through its properties; using the bare brace fails with
`{offer} cannot be inserted as text; use one of its properties: item, price`.

A class may also name the [style](styles.md#values-in-a-style) it is shown in, as a player has
`player`:

```kotlin
class Quest(val name: String, val reward: Int) : Presentable {
    override val style get() = "quest"

    override fun presentation() = presentation {
        component { text(name) }
        property("reward") { reward }
    }
}
```

`{quest}` then looks like `<quest>{quest}</quest>` in every message, without the tag: the value
takes that style where the server defines it, for which you
[ship its default](styles.md#default-styles), and the accent where it does not.

## Types you do not own {/* #types-you-do-not-own */}

For a type you cannot make `Presentable`, register a presentation on your `Text`, once, for
example in an `@AutoInvoke(Phase.PLUGIN_START_ONLY)` function of the main class, where `text` is
at hand:

```kotlin
@AutoInvoke(Phase.PLUGIN_START_ONLY)
fun describe() = text.present<Duration> { duration ->
    presentation {
        component { text("${duration.toMinutes()} min") }
        property("seconds") { duration.toSeconds() }
    }
}
```

The registration applies to everything your plugin parses, its messages included, and to nothing
else: `Text` is a [prototype of each plugin](index.md#one-instance-per-plugin). Among registered types, the one
nearest to the value's class comes first, so a presentation for `Entity` applies to a villager and
a more specific one for `Player` to players; your registrations come before the built-in ones,
`String`, numbers and collections included, and what they leave out, the component, the style or
a property, comes from the next presentation: a `present<Player>` defining one property keeps
`{player}` and `{player.name}`, and one defining the component keeps the `player` style.
Registering a type again replaces its presentation, and a
`Presentable` value always describes itself first.

A registration names the style of its values as a class [names its own](#your-own-values):

```kotlin
text.present<Town>(style = "town") { town -> presentation { component { text(town.name) } } }
```

## Presentations for the whole server {/* #server-presentations */}

A registration on your `Text` reaches your plugin alone. When one plugin should decide how a type
looks in the messages of every plugin, say an RPG plugin giving each player name a card with the
player's rank, it declares a `@ServerPresentation` class that implements `Presenter` for the type,
and the messages of every other plugin, here a trade plugin's, show the result:

<ExampleCard repo="VersatiaExample-Text-ServerPresentations" file="provider/src/main/kotlin/dev/versatia/example/serverpresentations/PlayerCardPresenter.kt" fileLabel="provider/.../PlayerCardPresenter.kt">
A provider giving every player a card with a rank, and a plugin that knows nothing of it showing both in its messages.
</ExampleCard>

<CodeCards>
<CodeCard title="PlayerCardPresenter.kt">

```kotlin
@ServerPresentation
class PlayerCardPresenter(
    private val ranks: Ranks,
    private val messages: Messages,
) : Presenter<Player> {
    override fun present(value: Player) = presentation {
        component {
            val card = messages["card"].get(arg("name", value.name), arg("rank", ranks.of(value)))
            value.displayName().hoverEvent(card)
        }
        property("rank") { ranks.of(value) }
    }
}
```

</CodeCard>
<CodeCard title="messages/trade.yml">

```yaml
offer: "<neutral>{player} ({player.rank}) offers you {item}."
```

</CodeCard>
</CodeCards>

The class is a [local bean](../dependency-injection/index.md) of its plugin, so its constructor is
injected and `@ConditionalOnPlugin` and `@Primary` apply. The type it presents is the one it gives
`Presenter`, `Player` here; a class that is no `Presenter`, or presents a generic type or `Any`,
fails the build. The presentation is in use from the moment the plugin's beans exist, before its
start functions run, until the plugin stops, and a reload keeps it like every bean. While it is in
use, every plugin's `{player}` shows the card, with no dependency on the RPG plugin and no change
to its code.

A server presentation **replaces only what it defines**: the component, the style and each
property separately. The card above defines the component and `rank`, so `{player.name}`,
`{player.ping}` and the other [built-in properties](#arguments-and-properties) stay, and as it
names no style, player names keep the look the server gives players. A presentation defining only
`property("rank")` leaves `{player}` exactly as it was. One naming a style,
`@ServerPresentation(style = "hero")`, shows the name in that style whichever presentation gives
the component, and `style = "accent"` shows it in the accent.

Several presentations may apply to one value, and each part comes from the first that defines it:

1. the value's own, when it is [`Presentable`](#your-own-values);
2. the server presentations and the plugin's own registrations together, the type nearest to the
   value's class first, and the server presentation first for the same type;
3. the built-in ones.

So a server presentation of `OfflinePlayer` covers players too, unless a server presentation or
your own registration presents `Player`; then that one comes first and the `OfflinePlayer` one
fills in what it leaves out.

Two plugins presenting the same type would contradict each other, so the one starting second
fails its start with a message naming both. Marking one of them `@Primary` decides, as
[among beans](../dependency-injection/qualifiers.md): the `@Primary` one is used while it runs,
and the other one when it stops.

## Text without a file {/* #text-without-a-file */}

`text.parse(input, ...arguments)` parses a string with the same rules and returns a `Component`,
for text that is built in code rather than read from a file:

```kotlin
class Welcome(private val text: Text) : Listener {
    @EventHandler
    fun onJoin(event: PlayerJoinEvent) =
        event.player.sendMessage(text.parse("<neutral>Welcome {player}, you are at {player.location}.", arg("player", event.player)))
}
```

`text.argumentNames(input)` lists the arguments a text refers to, and `text.miniMessage` is the
plain MiniMessage instance behind it.

Text your plugin reads from files of its own, such as the lines of a quest or a dialogue, is
checked with `text.check(input)` when it is read: it fails, as `parse` would, for a tag that does
not exist, needs no argument, and calls none of your [tags](#tags-with-access-to-the-arguments), so
a mistake fails the start or the reload instead of a player's view, as
[a message's would](styles.md#tags-that-do-not-exist):

```kotlin
@Value("greetings")
var greetings = listOf("<neutral>Welcome, {player}.")

@AutoInvoke(Phase.PLUGIN_RELOAD_OR_START)
fun checkGreetings() = greetings.forEach(text::check)
```

Register your tags before the check, since it knows only those already registered.

## Tags with access to the arguments {/* #tags-with-access-to-the-arguments */}

`text.tag(name) { arguments, context, values -> ... }` adds a MiniMessage tag, in angle brackets
like any tag, that resolves with the call's arguments in hand, in messages and in `parse` alike.
`values` gives the arguments by name, `values.require<Player>("who")` with a type check. This is
the hook for bridges such as a PlaceholderAPI tag that reads the target player from an argument:

```kotlin
text.tag("upper") { arguments, _, values -> Tag.selfClosingInserting(text(values.require<String>(arguments.pop().value()).uppercase())) }

text.parse("<upper:who> joined", arg("who", "Steve"))   // STEVE joined
```

:::warning[Insert outside strings as text]

A value from elsewhere, such as the result of `PlaceholderAPI.setPlaceholders`, may contain what a
player typed: a nickname, a prefix, a clan tag. Insert it as a text component, as `upper` does
with `text(...)`, never through `Tag.preProcessParsed` or `context.deserialize`: those parse it as
MiniMessage, and a clan tag `<click:run_command:'/op x'>` becomes a working click.

:::

Tag names are letters, digits, `_` and `-`, one name in either case as MiniMessage reads them
(`serverTime` is `<servertime>` too), and cannot shadow a standard tag; names starting with
`versatia-argument-` are reserved for the braces. Register a tag
when your plugin starts, in a `PLUGIN_START_ONLY` function or the `init` block of a bean: your
messages are [checked for tags that do not exist](styles.md#tags-that-do-not-exist) once the start
functions have run, and a tag registered later than that fails every message using it.

## Tags for the whole server {/* #server-tags */}

A tag on your `Text` reaches your plugin alone. When a tag belongs in the messages of every plugin,
say an items plugin naming its items, `<item:friend_sword>`, in a quest plugin's messages and in
an NPC's dialogue, declare a class carrying `@ServerTag` that implements `ArgumentTag`:

<ExampleCard repo="VersatiaExample-Text-ServerTags" file="provider/src/main/kotlin/dev/versatia/example/servertags/ItemTag.kt" fileLabel="provider/.../ItemTag.kt">
A provider adding the name of a Minecraft item to every plugin's texts, and a plugin that knows nothing of it writing the tag in its message.
</ExampleCard>

```kotlin
@ServerTag("item")
class ItemTag(private val items: Items, private val messages: Messages) : ArgumentTag {
    override fun resolve(arguments: ArgumentQueue, context: Context, values: Arguments): Tag {
        val id = arguments.popOr("<item> names an item: <item:friend_sword>").value()
        require(id in items.types) { "<item:$id> names no item of items.yml" }
        return Tag.selfClosingInserting(messages["item.$id.name"].get())
    }
}
```

Like a [server presentation](#server-presentations), the class is a local bean of its plugin,
whose constructor is injected and to which `@ConditionalOnPlugin` and `@Primary` apply, in use
from the moment the plugin's beans exist until it stops. Its name follows the rules of
[a tag of your own](#tags-with-access-to-the-arguments); a class that is no `ArgumentTag`, or a
name no tag may have, fails the build. Two plugins adding one name fail the start of the second
one, unless exactly one of them is `@Primary`.

In a plugin's texts its own tag wins over a server tag of the same name. A style takes no
arguments, so a server tag written without any yields to a style of its name: with an economy
plugin adding `<money:5>`, its style `<money>{amount}</money>` keeps working.

## Corner cases {/* #corner-cases */}

- **A tag of your own is called twice per parse**, because MiniMessage reads a text in two passes.
  Keep it free of side effects. It is not called at all when your messages are checked for tags
  that do not exist.
- **A tag of your own that answers `null`** is printed as text, as MiniMessage prints a tag nobody
  resolves; insert an empty component to show nothing.
- **An `Inventory` is an `Iterable`**, so `{inventory}` lists its items; an empty slot shows as
  nothing between two commas.
- **Backslashes before a brace pair up.** An odd number escapes it; in the text and in a quoted
  tag argument, where MiniMessage reads `\\` as one backslash, `\\{nick}` shows `\Steve` (with
  `nick` = `Steve`) and `\\\{nick}` shows `\{nick}`. A backslash before anything else is left to
  MiniMessage. `argumentNames` skips
  escaped braces, and a text whose only braces are escaped is parsed once like any constant text.
- **Inside an unquoted tag argument** the brace escape is the only backslash rule: MiniMessage
  reads every other backslash there literally, so `<insert:\{nick}>` inserts `{nick}` and
  `<insert:\\{nick}>` inserts `\\Steve`.
- **A server presentation runs on any thread.** `present` and the parts of what it returns run in
  the parse of whichever plugin shows the value, on that plugin's thread, the async chat event's
  included, and on several threads at once. Keep them cheap and thread-safe: read what a bean
  keeps, in a concurrent map for instance, never a database or a file.
- **A server presentation that inserts its own value into its component calls itself**: a card
  whose hover is a message with `{player}` builds the card again inside the card, until the stack
  overflows. Insert a property, `{player.name}`, which never asks for the component.
- **A property only a server presentation defines** exists while its plugin runs: without it,
  `{player.rank}` fails as `{player} has no property "rank"`, like any property no presentation
  defines. A plugin's default messages use what every server has; an admin adds `{player.rank}`
  to the messages of a server running the plugin that defines it.
- **Your registration of a type a server presentation presents** only fills in what that
  presentation leaves out. To show such a value your own way, wrap it in a class of your own that
  is `Presentable`.
- **Two presented types unrelated to each other**, both matching a value of a class that
  implements both, have no nearest one: the server's presentations come first, in the order their
  plugins started, then yours, in the order you registered them.
- **When the `@Primary` presentation of a type stops** and several others remain, the one whose
  plugin started first is used.
- **A server tag runs on any thread**, in the parse of whichever plugin shows the text, like a
  server presentation: keep it cheap and thread-safe.
- **Messages naming a server tag are checked at their plugin's start**: a plugin starting before
  the one adding the tag fails on `<item:...>` as on any tag that does not exist. A plugin's
  default messages use a server tag only of a plugin it depends on, which starts first; while
  that plugin is stopped, texts naming its tag fail where they are shown.
- **When the `@Primary` server tag of a name stops** and several others remain, the one whose
  plugin started first is used.
