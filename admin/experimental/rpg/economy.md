---
title: VersatiaRpg-Economy
counterpart: /experimental/plugins/rpg/economy
description: Installing VersatiaRpg-Economy, naming the currency in the forms its numbers take, and the commands that show and change the money of players.
---

# VersatiaRpg-Economy

VersatiaRpg-Economy keeps money in whole coins: with VersatiaRpg-Characters a wallet for every
character, without it one for every player. Other plugins pay and charge it, such as a shop or a
quest's reward.

## Installing {/* #installing */}

Put `VersatiaRpg-Economy.jar` into `plugins/` and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRpg-Economy runs on it |
| VersatiaModule-Database | required | the wallets, in a SQLite file in `plugins/VersatiaRpg-Economy/` unless its `database.yml` names another database |
| CommandAPI | optional | `/money` and `/economy` |
| VersatiaRpg-Characters | optional | a wallet for every character; without it, one for every player |
| [VersatiaNpcs](../npcs.md) | optional | money in its dialogues ([In dialogues](#in-dialogues)) |

## The currency {/* #currency */}

The currency's name is in the messages, in the form its number takes:

```yaml title="plugins/VersatiaRpg-Economy/messages/economy.yml"
money:
  one: "<money>{amount}</money> coin"
  few: "<money>{amount}</money> coins"
  many: "<money>{amount}</money> coins"
```

`one` follows 1, `few` 2 to 4 but not 12 to 14 (22, 103, 1004), `many` any other number. A language
with two forms writes the same text in `few` and `many`; Polish writes `poteflon`, `poteflony` and
`poteflonów`. The style `money` colours amounts in every plugin's messages (gold by default; set it in
`plugins/VersatiaCore/styles.yml`). The same file holds the replies of the commands.
`/versatia reload economy` applies a change.

## Commands {/* #commands */}

| Command | Permission | Default | Does |
|---|---|---|---|
| `/money` | `versatia.economy.command.money` | everyone | shows your money |
| `/economy balance [player]` | `versatia.economy.command.economy` | operators | shows the money of a player online |
| `/economy give [player] <amount>` | the same | operators | adds to it |
| `/economy take [player] <amount>` | the same | operators | takes from it, nothing when they have less |
| `/economy set [player] <amount>` | the same | operators | sets it |

A `[player]` left out is you; the console names one.

With VersatiaRpg-Characters the commands reach the character a player plays now; a player in the lobby
has no wallet.

## In dialogues {/* #in-dialogues */}

With [VersatiaNpcs](../npcs.md#dialogues) on the server, its dialogues give, take and show money, a
whole number of coins above 0:

```yaml title="plugins/VersatiaNpcs/dialogues/town/ferryman.yml"
start: ask
nodes:
  ask:
    text: "The crossing costs <money:3>."
    choices:
      - text: "Here you are"
        actions: [take-money: 3]
        next: crossing
      - text: "Too much"
  crossing:
    text: "Hold on tight."
```

| Name | Kind | Does |
|---|---|---|
| `give-money` | action | adds the coins to the player's money; refuses while they have no wallet or cannot hold so much |
| `take-money` | action | takes the coins; refuses while they have less or no wallet |
| `money` | condition | holds while the player has at least so many coins |
| `<money:5>` | tag | "5 coins", as [The currency](#currency) words it |

The tag `<money:5>` works in the messages of every plugin too, not only in dialogues; written
without a number, `<money>...</money>` is the style of amounts.

A choice whose action refuses shows with the reason under it, `dialogue.no-wallet`,
`dialogue.too-much` or `dialogue.insufficient` of `plugins/VersatiaRpg-Economy/messages/economy.yml`,
yours to word. With VersatiaRpg-Characters the money is that of the character a player plays, and
nobody in the lobby talks to NPCs.

## Corner cases {/* #corner-cases */}

- **A deleted character** takes its money along.
- **VersatiaRpg-Characters added later**: the money players had stays theirs, out of reach of their
  characters, which start with none.
