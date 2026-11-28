---
title: Region music
description: Playing tracks of your resource pack in regions of VersatiaRegions, by day, by night or at any time, with the music-day, music-night and music values and the music keys of config.yml.
---

# Region music

[VersatiaRegions](index.md) plays music in its regions: each player hears a track the region where
they stand names, then a pause, then the next track, chosen where they stand then. The tracks are
sounds of your resource pack; VersatiaRegions only knows their names and lengths.

## Naming the music of a region {/* #naming-music */}

Three values of a region in `regions.yml` name its tracks:

| Value | Plays |
|---|---|
| `music-day` | by day in the world's time, from tick 23000 to 13000 |
| `music-night` | by night, from tick 13000 to 23000 |
| `music` | at any time, in a region setting neither `music-day` nor `music-night` |

```yaml title="plugins/VersatiaRegions/regions.yml"
worlds:
  karhan:
    lands:
      vayron:
        music-day: [fields, market]
        music-night: [crickets]
    places:
      vayron-cave:
        music: [drips]
      vayron-crypt:
        music: []
```

Each value is a list of tracks, one chosen at random, or one text with the tracks split at commas,
which `/regions set vayron-cave music drips,echo` writes. Like any value, the music is inherited
from the outer layers: the first region from the innermost layer out that names tracks for the time
of day decides. The cave plays `drips` day and night, the crypt is silent, and anywhere else in
Vayron players hear `fields` or `market` by day and `crickets` by night.

## The tracks {/* #tracks */}

`config.yml` lists the tracks regions may name, each with its length, and says which sound of the
resource pack each one is:

```yaml title="plugins/VersatiaRegions/config.yml"
music:
  sound: "music.{track}"
  source: music
  pause: 60s
  silence-game-music: true
  tracks:
    fields: 2m 10s
    market: 95s
    crickets: 3m
    drips: 70s
```

| Key | What it is |
|---|---|
| `music.sound` | the sound of a track, `{track}` standing for its name: the track `fields` is the sound `music.fields` of the resource pack |
| `music.source` | the sound category it plays in, whose volume slider players turn: `music`, `record`, `ambient`, `master`, ... |
| `music.pause` | the silence after each track |
| `music.silence-game-music` | whether the game's own music is stopped, so that it never plays over the tracks; it is, every half a second, while `music.tracks` lists any |
| `music.tracks` | each track's length, after which the next one starts once the pause is over; without any track, no region plays music |

A track a region names and `music.tracks` lacks is named in the server log and never played.
`/versatia reload regions` reads both files again; a track playing goes on to its end.

## Corner cases {/* #corner-cases */}

- **A track plays to its end** wherever the player walks meanwhile; the region they stand in when
  the pause is over chooses the next one. It plays at the place where it started, heard alike for
  1600 blocks around.
- **A teleport farther than 200 blocks**, into another world too, and a respawn start the music
  anew where the player arrives: picking a character in a lobby starts the music of the place
  they enter.
- **Where no track plays**, VersatiaRegions looks again every five seconds, so walking into a
  region with music starts it within a few seconds.
- **The game's own music** is cut within half a second of starting, then the client waits its
  usual while before trying again. A resource pack that silences it never lets it start, and
  `silence-game-music: false` leaves it to the pack.
- **A plugin may stop a track or change it** before it plays, such as a lobby playing music of its
  own.
