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
| `/economy balance <player>` | `versatia.economy.command.economy` | operators | shows the money of a player online |
| `/economy give <player> <amount>` | the same | operators | adds to it |
| `/economy take <player> <amount>` | the same | operators | takes from it, nothing when they have less |
| `/economy set <player> <amount>` | the same | operators | sets it |

With VersatiaRpg-Characters the commands reach the character a player plays now; a player in the lobby
has no wallet.

## Corner cases {/* #corner-cases */}

- **A deleted character** takes its money along.
- **VersatiaRpg-Characters added later**: the money players had stays theirs, out of reach of their
  characters, which start with none.
