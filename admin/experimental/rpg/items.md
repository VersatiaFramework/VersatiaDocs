---
title: VersatiaRpg-Items
counterpart: /experimental/plugins/rpg/items
description: Installing VersatiaRpg-Items, the types of items of items.yml with their looks, parameters, stats and requirements, the layout of their lore, and the /items command.
---

# VersatiaRpg-Items

VersatiaRpg-Items gives a server its own items: each type is made of a Minecraft item, gives the stats
the server sets, asks for a level, a class or stats, and tells all of it in its lore. A player who does
not meet a requirement can neither wear nor hold the item.

## Installing {/* #installing */}

Put `VersatiaRpg-Items.jar` into `plugins/` and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRpg-Items runs on it |
| CommandAPI | optional | `/items` |
| [VersatiaRpg-Stats](stats.md) | optional | the stats items give and require |
| [VersatiaRpg-Characters](characters.md) | optional | the classes items require |
| [VersatiaModule-ItemViews](../item-views.md) | optional | the lore rendered for each player, with what they miss of an item's requirements marked |
| [VersatiaNpcs](../npcs.md) | optional | items in its dialogues ([In dialogues](#in-dialogues)) |
| [VersatiaTrade](../trade.md) | optional | keeps items that are not `tradeable` out of trades between players |

A type that gives stats without VersatiaRpg-Stats, or requires classes without VersatiaRpg-Characters,
fails the start, naming it.

## Types of items {/* #types-of-items */}

```yaml title="plugins/VersatiaRpg-Items/items.yml"
items:
  short_sword:
    material: iron_sword
    model: rpg:short_sword
    stats:
      minecraft:attack_damage: 6
      minecraft:attack_speed: -2.4
      rpg:critical_chance: 5
    requires:
      level: 10
      classes: [warrior, barbarian]
      stats: {rpg:strength: 30}
```

| Key | Means |
|---|---|
| `material` | the Minecraft item it is made of; its own attributes are gone, so give it everything it should give, its attack speed too |
| `model` | optional, a model of the server's resource pack |
| `equipment` | optional, for a type worn on the body: an equipment of the server's resource pack, shown on the body in place of the material's own |
| `parameters` | optional, the names of the values an item is made with: `required` those every item has, `optional` those it may have; see [Parameters](#parameters) |
| `slot` | where it gives its stats: `hand`, `off_hand`, `head`, `chest`, `legs` or `feet`; by default the material's own slot (`head` for a helmet), else `hand` |
| `stats` | what it adds to each stat: vanilla attributes (`minecraft:attack_damage`, `minecraft:armor`) and the stats of [VersatiaRpg-Stats](stats.md#the-servers-stats) |
| `requires` | `level`, an experience level; `classes` of VersatiaRpg-Characters; `stats`, the least values of the stats of VersatiaRpg-Stats, counted without what items give; and the kinds other plugins add |
| `droppable` | optional, `false` keeps players from dropping the items, and dispensers from ejecting them; a player who dies keeps them |
| `tradeable` | optional, `false` keeps the items out of the trades of villagers and wandering traders and, with [VersatiaTrade](../trade.md), of trades between players |

Each type needs its name in `plugins/VersatiaRpg-Items/messages/items.yml`, and may have a description,
a line or a list of lines; [Editing messages](../../messages.md) explains the format:

```yaml title="plugins/VersatiaRpg-Items/messages/items.yml"
item:
  short_sword:
    name: "Short sword"
    lore:
      - "The light sword of a recruit."
```

`/versatia reload items` applies a change: items in players' inventories take their new look at once,
those in chests when one is opened.

## Parameters {/* #parameters */}

A type's `model` and `equipment` may name its parameters as `{name}`, so that one type shows the look of
each item's own values, such as its upgrade level:

```yaml title="plugins/VersatiaRpg-Items/items.yml"
items:
  shadow_helmet_1:
    material: leather_helmet
    model: shadow:light_1_helmet_{upgradeLevel}
    equipment: shadow:light_1_{upgradeLevel}
    parameters:
      required: [upgradeLevel]
```

`/items give Steve shadow_helmet_1 upgradeLevel:8` gives one with the model
`shadow:light_1_helmet_8` and the equipment `shadow:light_1_8`, which the resource pack holds. A value
is lower-case letters, digits, `_`, `-` or `.`. A model or equipment naming an optional parameter an item
was made without is left out, and the item shows its material's own.

`parameter-defaults` in `config.yml` gives the value of a required parameter left out, so that
`/items give Steve shadow_helmet_1` gives one at level 0; without a default the command refuses:

```yaml title="plugins/VersatiaRpg-Items/config.yml"
parameter-defaults:
  upgradeLevel: 0
```

Other plugins may add parameters of their own, which the command suggests with their values.

## Sets of items {/* #sets-of-items */}

A set is several types given together by one command, such as the four parts of an armor. Under `sets` in
`items.yml` it has an id, written like a type's and different from every type's, and the ids of its types:

```yaml title="plugins/VersatiaRpg-Items/items.yml"
sets:
  set_mage: [mage_helmet_1, mage_chestplate_1, mage_leggings_1, mage_boots_1]
```

`/items give Steve set_mage upgradeLevel:6` gives one of each, every part made with `upgradeLevel` 6; with an
amount, `/items give Steve set_mage 2 upgradeLevel:6`, two of each. A set takes the parameters of its types:

- **A parameter any type of the set requires is required of the set**, and the command refuses without it unless it has a default.
- **A name several types share is one parameter**: the value goes to every type that has a parameter of that name.
- **A name no type of the set has** is refused, the parameters of the set named in the reply.

`/items list` shows the sets under the types, each with the ids of its types.

## Requirements {/* #requirements */}

In survival and adventure a player who misses a requirement cannot put the item on, the hotbar passes
over its slot, and using it does nothing. An item worn that stops being theirs to use, after a level was
lost, moves into their inventory. In creative and spectator nothing is stopped, but only the items whose
requirements a player meets give stats.

## The lore {/* #the-lore */}

```yaml title="plugins/VersatiaRpg-Items/config.yml"
lore:
  order: [description, space, stats, space, requirements]
  hidden-stats: [minecraft:attack_speed]
  unusable: requirements
  unusable-tooltip: ''
  decimal-separator: '.'
  decimals:
    minecraft:
      attack_damage: 1
```

`order` lists the parts of the lore, top to bottom: `description` (the type's, then the item's own,
which a plugin may give it), `stats`, `requirements`, `unusable`, and the parts other plugins add under their
names, which stay empty while no plugin adds them. The part
`stats` opens with what the item is: the line of its slot, `lore.kind.<slot>` (`Weapon` for `hand`,
`Helmet` for `head`), or the type's own, `item.<id>.kind`; write `""` for no such line. In the
line of a stat, `{value}` is what the item gives and `{percent}` the same times 100, for a fraction
such as `minecraft:knockback_resistance` (`+{percent}%` reads `+10%`). `space` is an
empty line that shows only between two parts with lines; `force-space` one that always shows.
`hidden-stats` are stats an item gives without a line in its lore. A number shows up to two decimals
after `decimal-separator`; a stat under `decimals` always shows exactly as many as it says. The texts, a header over a part
(`lore.header.<part>`, shown only over a part with lines, `""` for none), the line of a stat and those of the
requirements, are in `messages/items.yml`. Every line takes the style `itemLore` of
[the server's styles](../../messages.md#styles), grey and upright by default.

Without the [ItemViews module](../item-views.md) the lore is written on the item, the same for every
player. With it, each player sees the lore worked out for them, and `unusable` says what shows
that they miss a requirement: `requirements` marks the lines of the requirements they miss, in the
style `unmetRequirement`; `item` shows the whole item, its name and every line, in the style
`unusableItem`. A plugin can put the lore of an item in a style of its own as well, such as its
tier's, which colours the headers and lines inside it as the server's styles file says. Both are red by default, and the names inside them, a heading, a label or a value
(`accent`), take the colours the section gives them:

```yaml title="plugins/VersatiaCore/styles.yml"
unusableItem:
  style: "<red>"
  heading: "<dark_red><bold>"
  label: "<red>"
  accent: "<dark_red>"
unmetRequirement:
  style: "<red>"
  label: "<red>"
  accent: "<dark_red>"
```

### An item a player cannot use {/* #an-item-a-player-cannot-use */}

With the ItemViews module, `unusable: frame` leaves the item's lines as they are and puts the warning
around them: the requirements the player misses are marked as with `requirements`, the tooltip takes
the style `unusable-tooltip`, the name ends in `lore.unusable-name-suffix` of the messages, and the part
`unusable`, where you put it into `order`, is the line `lore.unusable-notice`:

```yaml title="plugins/VersatiaRpg-Items/config.yml"
lore:
  order: [description, space, stats, space, requirements, space, unusable]
  unusable: frame
  unusable-tooltip: rpg:unusable
```

A tooltip style is a frame and a background of the server's resource pack: `rpg:unusable` is
`assets/rpg/textures/gui/sprites/tooltip/unusable_frame.png` and `unusable_background.png`. A player
whose pack lacks them sees the missing texture, so leave `unusable-tooltip` at `''` without such a pack.

### Requirements met and missed {/* #requirements-met-and-missed */}

Each requirement has three texts: `met` and `unmet`, as the player looking at the item meets it, with the
ItemViews module, and `neutral`, in the lore every player reads, without it. `{missing}` is what
the player misses, 7 levels or 5 of a stat:

```yaml title="plugins/VersatiaRpg-Items/messages/items.yml"
lore:
  requirement:
    level:
      neutral: "<label>Level:</label> {level}"
      met: "<green>✔ Level: {level}</green>"
      unmet: "✖ Level: {level} ({missing} more)"
```

One text in place of the three, `level: "<label>Level:</label> {level}"`, serves them all.

## In dialogues {/* #in-dialogues */}

With [VersatiaNpcs](../npcs.md#dialogues) on the server, its dialogues give, take and name items. An
item is a type of `items.yml` (`friend_sword`) or `minecraft:` and a Minecraft item (`minecraft:dirt`),
a plain one with no data of its own; a number of them is written `{item: friend_sword, amount: 2}`.

```yaml title="plugins/VersatiaNpcs/dialogues/town/smith.yml"
start: offer
nodes:
  offer:
    text: "Bring me six iron ingots and the <item:friend_sword> is yours."
    choices:
      - text: "Here they are"
        if: {item: {item: minecraft:iron_ingot, amount: 6}}
        actions:
          - take: {item: minecraft:iron_ingot, amount: 6}
          - give: friend_sword
      - text: "Later"
```

| Name | Kind | Does |
|---|---|---|
| `give` | action | gives the player the items; refuses while their inventory has no room for them |
| `take` | action | takes the items from the player's inventory; refuses while they hold fewer |
| `item` | condition | holds while the player has the items in their inventory, armour aside |
| `<item:friend_sword>` | tag | the item's name, as `item.<id>.name` of the messages gives it, or a Minecraft item's, in the player's language |

A choice whose `give` or `take` refuses shows with the reason under it, `dialogue.no-room` or
`dialogue.missing` of `plugins/VersatiaRpg-Items/messages/items.yml`, yours to word. The tag
`<item:...>` works in the messages of every plugin too, not only in dialogues.

## Commands and permissions {/* #commands-and-permissions */}

| Command | Permission | Default | Does |
|---|---|---|---|
| `/items list` | `versatia.items.command.items` | operators | lists the types and the sets of `items.yml` |
| `/items give [player] <type or set> [amount] [name:value...]` | the same | operators | gives items of a type, or of every type of a set; what the inventory cannot hold drops at the player's feet |

A `[player]` left out is you; the console names one.

## Corner cases {/* #corner-cases */}

- **A dialogue cannot give a type whose items need parameters**: reading it fails, naming the type. It cannot give a set at all.
- **A set that names a type `items.yml` lacks, lists no type, or has an id that is also a type's** fails the start or the reload, naming it.
- **`droppable` and `tradeable` restrict no container**: an item that may not be dropped or traded
  can still be put into a chest another player opens. Both are read from the type, so a change
  applies to the items players already hold; `locked.drop` and `locked.trade` of the messages tell
  a player why.
- **The actions of a choice are checked together**, in the order written: a `take` makes room for
  a `give` after it, two `give` need room together, and a `take` after a `give` may take what it
  gave.

- **An item whose type `items.yml` no longer has** keeps its look and gives nothing.
- **What a player misses of a stat** is rounded up, so `{missing}` never reads 0; for a class it is empty.
- **Installing or removing the ItemViews module** needs nothing more: an item takes the lore of the
  new way the next time it is touched, as at a reload.
- **A worn item whose requirements stop being met while the inventory is full** stays on: it gives
  nothing, shows as unusable, and moves into the inventory at the next change there that leaves a free
  slot (storage first, then the hotbar).
- **In creative mode** a player can put on and hold any item, one they cannot use too, which then gives
  nothing. Back in survival or adventure such an item goes from their armour and off hand into the
  inventory at once, where there is room, and the hotbar passes over it again.
