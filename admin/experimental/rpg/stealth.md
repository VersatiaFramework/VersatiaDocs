---
title: VersatiaRpg-Stealth
counterpart: /experimental/plugins/rpg/stealth
description: Installing VersatiaRpg-Stealth, how dark hides a player and how bright shows them again, how far players are seen, what reveals a hidden player, and how often it is all checked.
---

# VersatiaRpg-Stealth

VersatiaRpg-Stealth hides players in the dark: a player whose feet are in the dark is in stealth, and
everyone beyond the range of their locator bar dot stops seeing them. An attack, a shot, a hit taken or
standing up from sneaking shows them to everyone for a few seconds.

## Installing {/* #installing */}

Put `VersatiaRpg-Stealth.jar` into `plugins/` and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRpg-Stealth runs on it |

## Stealth {/* #stealth */}

```yaml title="plugins/VersatiaRpg-Stealth/config.yml"
check-interval: 250ms
light:
  hide-at-most: 6
  show-at-least: 8
range:
  transmit-base: 60000000
  receive-base: 60000000
  crouch-modifier: -1.0
hide-from-creatures: true
min-change-interval: 1s
reveal:
  duration: 3s
  on-attack: true
  on-shot: true
  on-hit: true
  on-stand-up: true
particles:
  enabled: true
  vanish:
    - {particle: white_smoke, count: 40, lift: 1.0, spread: {x: 0.3, y: 0.6, z: 0.3}, speed: 0.03}
    - {particle: cloud, count: 20, lift: 1.0, spread: {x: 0.35, y: 0.5, z: 0.35}, speed: 0.04}
    - {particle: poof, count: 12, lift: 1.0, spread: {x: 0.25, y: 0.4, z: 0.25}, speed: 0.02}
  appear:
    - {particle: white_smoke, ring: 1.3, count: 14, lift: 0.4, speed: 0.12}
    - {particle: white_smoke, ring: 1.3, count: 14, lift: 1.0, speed: 0.12}
    - {particle: white_smoke, ring: 1.3, count: 14, lift: 1.6, speed: 0.12}
    - {particle: poof, count: 8, lift: 1.0, spread: {x: 0.2, y: 0.4, z: 0.2}, speed: 0.01}
```

- `check-interval` is how often the light at every player's feet and the distances between players are
  checked, with its unit (`250ms`, `1s`): shorter reacts sooner, longer costs the server less. A reveal
  never waits for it.
- `light` is the light level at a player's feet, 0 (darkest) to 15, the sky light dimmed by the time of
  day included: a player enters stealth at `hide-at-most` or darker and leaves it only at `show-at-least`
  or brighter. A light between the two changes nothing, so a flickering torch does not toggle them;
  `show-at-least` must be greater than `hide-at-most`, and may be 16, which no light reaches. To hide every
  player beyond the range whatever the light, write `hide-at-most: 15` and `show-at-least: 16`.
- `hide-from-creatures` hides players in stealth from creatures too: a creature does not attack a player in stealth
  beyond the range, and one already chasing them loses them at the next check. Creatures have no locator bar, so the
  range is the hidden player's transmit range alone; sneaking, a worn head or invisibility shrink it as for players.
- `min-change-interval` is the shortest time between two changes of stealth, and between two changes of
  whether one player sees another, for one walking back and forth across the edge of the range.
- `reveal` says what shows a hidden player to everyone for `duration`, every further one starting that
  time again: `on-attack` a hit they deal (an arrow or a primed TNT counting as its source's), `on-shot`
  a shot with a bow or a crossbow or a thrown trident, `on-hit` a hit they take from a creature or its
  projectile, `on-stand-up` standing up from sneaking, so that a player who sneaked past someone in the
  dark does not stay hidden as they stand.

`/versatia reload stealth` applies a change; a new `check-interval` from the next check.

## Particles {/* #particles */}

The particles of `particles` in `plugins/VersatiaRpg-Stealth/config.yml` show only the player who loses sight of a
hidden player (`vanish`) or sees them again (`appear`), around that player; others nearby may see them all along and
see nothing. A player leaving the server or becoming a spectator shows none.

- `enabled: false` turns them all off; `vanish: []` or `appear: []` one of them.
- Each entry is a `particle`, as `/particle` names it (one that needs a colour takes `color: '#rrggbb'`, and `dust` a
  `size` too), with a `count` (1 unless given), a `lift` above the feet in blocks (1.0 unless given), a `spread`
  (`{x: 0.3, y: 0.5, z: 0.3}`, how far they scatter) and a `speed`.
- With `ring: <radius>`, the `count` particles stand on a circle of that radius around the player at `lift`, drawn in
  towards them at `speed`: three rings at 0.4, 1.0 and 1.6 make the default vapour gathering into the player.

```yaml title="plugins/VersatiaRpg-Stealth/config.yml"
particles:
  enabled: true
  vanish:
    - {particle: dust, color: '#2b2b40', size: 1.5, count: 30, spread: {x: 0.3, y: 0.6, z: 0.3}}
  appear: []
```

## How far players are seen {/* #how-far-players-are-seen */}

A player in stealth is hidden from everyone further away than the range of their locator bar dot,
vanilla's rule: the smaller of the hidden player's `waypoint_transmit_range` and the viewer's
`waypoint_receive_range`.

- `range.transmit-base` and `range.receive-base` are the bases of these two attributes, in blocks, 0 to
  60000000, set for every player when they join and at every reload. The locator bar follows them
  too. Vanilla's 60000000 is so far that only a range brought to 0 hides anyone; with `32` a player in
  the dark is hidden from everyone more than 32 blocks away.
- `range.crouch-modifier` is how much sneaking takes off the transmit range, -1 to 0: the range is
  multiplied by (1 + the value). -1, vanilla's, brings it to 0, so a player sneaking in the dark is hidden
  from everyone however close; -0.5 halves it; 0 makes sneaking change nothing. The locator bar keeps
  vanilla's -1.

Vanilla also brings the transmit range to 0 for a player wearing a carved pumpkin or a mob head, and for
an invisible one: in the dark they are hidden from everyone, whatever these settings say.

## Corner cases {/* #corner-cases */}

- **The tab list**: a hidden player is also off the tab list of those who do not see them, until they are
  seen again.
- **A player another plugin hides**, a vanish plugin say, stays hidden whatever stealth does.
- **Every reveal counts, in stealth or not**: a player who stands up in the light cannot enter stealth
  until `reveal.duration` has passed.
- **Particles** show a change of sight, never of stealth: a player entering or leaving stealth in front of someone who
  sees them all along shows that player none.
- **Spectators** are never hidden and see everyone.
- **The range bases are VersatiaRpg-Stealth's**: a base set with `/attribute ... base set` is replaced
  when the player joins again or at the next reload. A player keeps the last base in their data when the
  plugin is removed: set both to `60000000` and reload first.
- **A reload** keeps who is in stealth and from whom they are hidden; new thresholds apply from the next
  check.
- **Only players** enter stealth. A creature the hidden player hits or shoots, or which hits them, sees them again, since
  that reveals them; the warden still follows vibrations and smell.
