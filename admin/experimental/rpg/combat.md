---
title: VersatiaRpg-Combat
counterpart: /experimental/plugins/rpg/combat
description: Installing VersatiaRpg-Combat, how long combat mode lasts, which hits start it, the pace of health and food regeneration in it, the dodge, and its messages.
---

# VersatiaRpg-Combat

VersatiaRpg-Combat brings combat mode: a player enters it with a hit, dealt or taken, and stays in it
until its timer runs out, every further hit resetting the timer; in it, the player heals and eats at a
pace you choose, and dodges by pressing sneak while holding a movement key. It changes no damage.

## Installing {/* #installing */}

Put `VersatiaRpg-Combat.jar` into `plugins/` and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRpg-Combat runs on it |

## Combat mode {/* #combat-mode */}

```yaml title="plugins/VersatiaRpg-Combat/config.yml"
duration: 10s
triggers:
  player-hits-player: true
  player-hits-creature: true
  creature-hits-player: true
regeneration:
  health: 0.3
  food: 0.3
notify: true
```

- `duration` is how long combat mode lasts after the last hit, with its unit (`10s`, `1m`): every hit
  resets the timer to it, never adding to the time left.
- `triggers` say which hits start it and reset its timer: a player hitting a player (both enter it),
  a player hitting another creature, a creature hitting a player. An arrow, another projectile or a primed TNT
  counts as its source's hit.
- `regeneration` is the pace at which health and food come back in combat mode, as a multiple of
  vanilla's: `0.3`, the default, is under a third of it, `1.0` vanilla's own pace, `0` none.
  Health is the natural regeneration from a full food bar, food what eating gives.
- `notify` sends players a line when they enter and leave combat mode.

`/versatia reload combat` applies a change; a player already in combat mode keeps the time they have.

## Dodge {/* #dodge */}

A player who presses sneak while holding a movement key leaps where the keys point: D and sneak, to the
right, S and sneak, back. Sneak without a movement key stays plain sneaking.

```yaml title="plugins/VersatiaRpg-Combat/config.yml"
dodge:
  enabled: true
  only-in-combat: true
  in-air: false
  strength: 0.9
  scale-with-speed: true
  lift: 0.25
  cooldown: 1s
```

- `enabled: false` switches the dodge off.
- `only-in-combat` lets only players in combat mode dodge; out of it, sneak behaves as in vanilla, so
  players can still start sneaking while they walk.
- `in-air` lets a player dodge off the ground too.
- `strength` is the speed of the leap and `lift` how high it carries, both in blocks per tick.
- `scale-with-speed` multiplies `strength` by how fast the player moves against vanilla's walk: a player
  slowed by 20% leaps 20% shorter, one 50% faster leaps 50% further. Sprinting does not count.
- `cooldown` is the time before the same player dodges again; `0s` for none.

A dodge costs nothing by itself; a plugin of yours may give it a cost.

## Messages {/* #messages */}

`plugins/VersatiaRpg-Combat/messages/combat.yml` holds the lines players read;
[Editing messages](../../messages.md) explains the format:

```yaml title="plugins/VersatiaRpg-Combat/messages/combat.yml"
started: "<neutral>You are in combat."
ended: "<neutral>You are out of combat."
dodge-denied: "<warning>You cannot dodge now."
```

`dodge-denied` is what a player reads when a plugin stops a dodge without a sentence of its own.

## Corner cases {/* #corner-cases */}

- **A hit another plugin cancels** (a protected region, say) starts nothing.
- **No dodge** while a player flies, glides, swims, rides, is in a riptide or in spectator mode.
