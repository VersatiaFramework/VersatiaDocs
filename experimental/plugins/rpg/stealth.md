---
title: VersatiaRpg-Stealth
counterpart: /admin/experimental/rpg/stealth
description: How your plugin reads whether a player is in stealth or hidden from a viewer with VersatiaRpg-Stealth, reveals a player from its own weapons and skills, changes how far a player is seen, and follows stealth through its events.
---

# VersatiaRpg-Stealth

VersatiaRpg-Stealth hides players in the dark: a player whose feet are in the dark is in stealth, and
everyone beyond the range of their locator bar dot stops seeing them. An attack, a shot, a hit taken or
standing up from sneaking shows them to everyone for a few seconds. It decides nothing about damage: a bonus for a hit from stealth
is your plugin's.

:::admin

Installing VersatiaRpg-Stealth, how dark hides a player, the ranges and what reveals a player are on the
[VersatiaRpg-Stealth](/admin/experimental/rpg/stealth) page of the server admin guide.

:::

## Stealth {/* #stealth */}

| Step | What happens |
|---|---|
| start | the light at the player's feet falls to the server's `light.hide-at-most` (6 by default) or darker |
| hidden | from every player further than vanilla's locator bar range: the smaller of the hidden player's `waypoint_transmit_range` and the viewer's `waypoint_receive_range`; vanilla brings the transmit range to 0 while a player sneaks, wears a carved pumpkin or a mob head, or is invisible |
| reveal | a hit the player deals, a shot with a bow, a crossbow or a thrown trident, a hit they take, standing up from sneaking, or your plugin's `reveal`: everyone sees them for `reveal.duration` (3 seconds by default), every further one starting that time again |
| end | the light rises to `light.show-at-least` (8 by default), a reveal, the player leaves the server or becomes a spectator, or VersatiaRpg-Stealth stops |

A player is hidden with `Player.hidePlayer`, VersatiaRpg-Stealth being the hider, so a player hidden by
another plugin, a vanish plugin say, stays hidden whatever stealth does.

## Working with stealth {/* #working-with-stealth */}

VersatiaRpg-Stealth exposes `Stealth`, which your plugin injects:

| Member | Does |
|---|---|
| `stealth.isInStealth(player)` | whether the player is in stealth now |
| `stealth.isHidden(player, viewer)` | whether stealth hides the player from the viewer now |
| `stealth.reveal(player)`, `stealth.reveal(player, 10.seconds)` | shows the player to everyone for the server's `reveal.duration`, or for the time given, unless more time is left |

A hit is still dealt from stealth while your listener runs: VersatiaRpg-Stealth reveals the attacker only
at the `MONITOR` priority, so a bonus for a hit from stealth reads it at any priority before:

```kotlin
class Backstab(private val stealth: Stealth) : Listener {
    @EventHandler
    fun onHit(event: EntityDamageByEntityEvent) {
        val attacker = event.damager as? Player ?: return
        if (stealth.isInStealth(attacker)) event.damage *= 2
    }
}
```

## Revealing from your own skills {/* #revealing-from-your-own-skills */}

VersatiaRpg-Stealth sees vanilla's hits and shots only. A skill that attacks in its own way, launching
a projectile a bow does not shoot or damaging without a hit, reveals the player itself:

```kotlin title="Wrong: the caster stays hidden"
fun cast(player: Player) {
    // error-next-line
    player.launchProjectile(SmallFireball::class.java)
}
```

```kotlin title="Right"
fun cast(player: Player) {
    player.launchProjectile(SmallFireball::class.java)
    // fix-next-line
    stealth.reveal(player)
}
```

## How far a player is seen {/* #how-far-a-player-is-seen */}

The server sets the base of every player's `waypoint_transmit_range` and `waypoint_receive_range` in
VersatiaRpg-Stealth's settings, and VersatiaRpg-Stealth sets it again when a player joins and at every
reload. A plugin that changes how far a player is seen, with a cloak or a skill, adds a modifier to the
attribute, which the base leaves alone:

```kotlin title="Wrong: the next reload sets the base back"
// error-next-line
player.getAttribute(Attribute.WAYPOINT_TRANSMIT_RANGE)?.baseValue = 8.0
```

```kotlin title="Right"
val cloak = AttributeModifier(NamespacedKey(plugin, "cloak"), -0.5, AttributeModifier.Operation.MULTIPLY_SCALAR_1)
// fix-next-line
player.getAttribute(Attribute.WAYPOINT_TRANSMIT_RANGE)?.addTransientModifier(cloak)
```

`MULTIPLY_SCALAR_1` with -0.5 halves the range, as vanilla's own modifiers of the range do with -1.

## Events {/* #events */}

| Event | When | A listener can |
|---|---|---|
| `StealthStartEvent` | before a player in the dark enters stealth | cancel it: the player stays seen, and the event fires again at the next check while it stays dark |
| `StealthStartedEvent` | after a player entered stealth | tell them they are hidden |
| `StealthHideEvent` | before a player in stealth is hidden from one viewer beyond the range, fired only while a plugin listens | cancel it, for a viewer who notices hidden players |
| `StealthCreatureHideEvent` | before a creature is kept from targeting a player in stealth beyond their transmit range, or loses them, fired only while a plugin listens | cancel it, for a creature that notices hidden players (a boss) |
| `StealthHiddenEvent` | after stealth hid a player from one viewer, fired only while a plugin listens | show that viewer alone how the player vanished |
| `StealthShownEvent` | after stealth stopped hiding a player from one viewer, with `ended`, why stealth ended or null when the viewer came within range; fired only while a plugin listens | show that viewer alone how the player appeared |
| `StealthEndedEvent` | after a player left stealth, with its `cause` | follow it, by its cause |

`cause` is `LIGHT`, `ATTACK`, `SHOT`, `HIT`, `STAND_UP` (stopped sneaking), `REVEALED` (your plugin's `reveal`), `QUIT` or `ENDED` (the
player became a spectator, or VersatiaRpg-Stealth stopped). Their properties are in the repository's
[docs/events.md](https://github.com/VersatiaFramework/VersatiaRpg/blob/master/docs/events.md#versatiarpg-stealth).

A rule of another plugin denies the start: VersatiaRpg-Stealth names no other plugin, so a server keeping
players in combat mode out of stealth does it in its own plugin:

```kotlin
@ConditionalOnPlugin("VersatiaRpg-Combat")
class NoStealthInCombat(private val combat: Combat) : Listener {
    @EventHandler
    fun onStart(event: StealthStartEvent) {
        if (combat.isInCombat(event.player)) event.isCancelled = true
    }
}
```

VersatiaRpg-Stealth shows the server's particles of vanishing and appearing itself, to that viewer alone. An effect of
your own (a sound, a message) belongs to the viewer who lost or regained sight of the player too, never to the player's
stealth: others nearby may see them all along.

```kotlin title="Wrong: a hiss for everyone, also when nobody lost sight of the player"
@EventHandler
fun onStarted(event: StealthStartedEvent) {
    // error-next-line
    event.player.world.playSound(event.player.location, Sound.BLOCK_FIRE_EXTINGUISH, 1f, 1f)
}
```

```kotlin title="Right"
@EventHandler
fun onHidden(event: StealthHiddenEvent) {
    // fix-next-line
    event.viewer.playSound(event.player.location, Sound.BLOCK_FIRE_EXTINGUISH, 1f, 1f)
}
```

## Corner cases {/* #corner-cases */}

- **Light and distances are checked** every `check-interval` of the server's settings (250 ms by default),
  so stealth starts and ends that much after the light changes; a reveal is at once.
- **`isHidden`** answers for stealth only: a player another plugin hides is not hidden by stealth.
- **Only players** enter stealth. With the server's `hide-from-creatures`, a creature does not target a player in stealth
  beyond their transmit range and loses one it chases; a target your plugin sets with `mob.target` stays.
