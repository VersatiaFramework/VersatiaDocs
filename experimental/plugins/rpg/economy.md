---
title: VersatiaRpg-Economy
counterpart: /admin/experimental/rpg/economy
description: How your plugin reads, adds and takes the money of a player with VersatiaRpg-Economy, shows an amount in its messages and follows every change through an event.
---

import CodeCards, {CodeCard} from '@site/src/components/CodeCards';

# VersatiaRpg-Economy

VersatiaRpg-Economy keeps money in whole coins. With VersatiaRpg-Characters every character has a
wallet of its own, and a player who plays no character has none; without it every player has one. The
wallets live in the database, loaded before a player joins and saved after every change.

:::admin

Installing VersatiaRpg-Economy, naming the currency and its commands are on the
[VersatiaRpg-Economy](/admin/experimental/rpg/economy) page of the server admin guide.

:::

## Money of a player {/* #money */}

Your plugin injects `Economy`, with `@ConditionalOnPlugin("VersatiaRpg-Economy")` on the class when it
runs without it too:

| Member | Does |
|---|---|
| `balance(player)` | the player's money, `null` while they play no character |
| `has(player, amount)` | whether they have at least that much |
| `deposit(player, amount)` | adds an amount, more than 0 |
| `withdraw(player, amount)` | takes an amount, more than 0; nothing when they have less |
| `set(player, amount)` | sets their money, 0 or more |

A change answers an `EconomyResult`: `DONE`, `NO_WALLET` (the player plays no character),
`INSUFFICIENT` or `TOO_MUCH` (more than a wallet holds). Call it on the server thread.

## Amounts in messages {/* #amounts-in-messages */}

An amount is a `Money` argument: it shows as "5 coins" in the style `money`, the currency named by the
server in the form its number takes, in the messages of any plugin; `{price.amount}` is the number
alone.

<CodeCards>
<CodeCard title="Shop.kt">

```kotlin
@ConditionalOnPlugin("VersatiaRpg-Economy")
class Shop(private val economy: Economy, private val messages: Messages) {
    fun buy(player: Player, price: Long) = when (economy.withdraw(player, price)) {
        EconomyResult.DONE -> messages["bought"].send(player, arg("price", Money(price)))
        else -> messages["too-poor"].send(player, arg("price", Money(price)))
    }
}
```

</CodeCard>
<CodeCard title="messages/messages.yml">

```yaml
bought: "<positive>Bought for {price}."
too-poor: "<negative>That costs {price}."
```

</CodeCard>
</CodeCards>

## In dialogues {/* #in-dialogues */}

With [VersatiaNpcs](../npcs.md#adding-to-dialogues) on the server, VersatiaRpg-Economy registers the
dialogue actions `give-money` and `take-money` and the condition `money`; the admin guide's
[In dialogues](/admin/experimental/rpg/economy#in-dialogues) shows how a dialogue writes them. The
[server tag](/docs/messages/arguments#server-tags) `<money:5>`, "5 coins", works in every plugin's
texts, with or without VersatiaNpcs, and leaves the style `<money>` as it is.

## Events {/* #events */}

| Event | When | A listener can |
|---|---|---|
| `BalanceChangedEvent` | after the money of a player changed, already saved | show it, log it, count it for a quest |

Its `player`, `before` and `after` say whose money changed and from what to what; a change leaving the
money as it was fires none. The repository's
[docs/events.md](https://github.com/VersatiaFramework/VersatiaRpg/blob/master/docs/events.md#versatiarpg-economy)
describes it in full.

## Corner cases {/* #corner-cases */}

- **A deleted character** takes its money along.
- **VersatiaRpg-Characters added later**: the money players had stays theirs, out of reach of their
  characters, which start with none.
