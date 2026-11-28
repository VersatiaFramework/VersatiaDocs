---
title: Importing regions
description: Turning blocks placed under a map, a block per region at a height per layer, into VersatiaRegions layers and regions with /regions import.
---

# Importing regions

A map may already mark its regions with blocks under it: at one height a block per land, at the next
a block per place inside a land. `/regions import <file>` turns those blocks into layers and regions
of [VersatiaRegions](index.md), with their names and values, so that nobody paints them again.

## The import file {/* #the-import-file */}

An import file lies in `plugins/VersatiaRegions/imports/`, named as `/regions import` names it
without `.yml`. It says which world to read, where, and which blocks mark which region of which
layer:

```yaml title="plugins/VersatiaRegions/imports/old-map.yml"
world: world
bounds:
  min-x: -12000
  min-z: -4000
  max-x: 6000
  max-z: 9000
layers:
  lands:
    y: 0
    regions:
      vayron:
        blocks: [STONE, GRANITE, DIORITE, ANDESITE]
        name: 'Vayron'
        values:
          respawn: 'vayron-square'
      bergen:
        blocks: [COBBLESTONE]
  places:
    y: 1
    regions:
      vayron-cemetery:
        within: vayron
        blocks: [DIRT]
        name: 'Cemetery of Vayron'
      bergen-mine:
        within: bergen
        blocks: [DIRT]
```

| Key | What it is |
|---|---|
| `world` | the world whose map the blocks lie under |
| `bounds` | the columns read, from `min-x`, `min-z` to `max-x`, `max-z`, both included; without it, every generated column of the world |
| `layers` | the layers, the outermost first, each a layer of the world's in `regions.yml` or a new one, added after its last layer |
| `layers.<layer>.y` | the height of the blocks marking the layer's regions |
| `<region>.blocks` | the blocks marking the region, material names |
| `<region>.within` | a region of the layer before: the region's blocks mark it only in that region's columns, so that one block marks another region in each land |
| `<region>.name` | the name players read, as `/regions name` gives it |
| `<region>.values` | values, as `/regions set` gives them, lists and sections too |

A column lies in a region where the block at its layer's height is one of the region's blocks,
within the region of the layer before that `within` names. Bedrock marks no region: it lies under
every map. In a layer, one block marks one region within each region of the layer before, or one
region anywhere; a file asking more is refused.

## Running an import {/* #running-an-import */}

`/regions import <file>`, from the console too, first checks the whole file: a wrong value, a
world not loaded, a height outside the world or a region of another layer stops it before
anything changes, naming the value. It then reads every chunk the world's region files hold
within the bounds, a few at a time, telling you every 15 seconds how far it is, and never
generates one. Each chunk is loaded by the server, so that a chunk of an older Minecraft version is
brought up to date as when a player comes by.

Once the last chunk is read, it writes the layers, regions, names and values into `regions.yml` and
`messages/regions.yml`, puts every marked column into its region and reports, layer by layer, how
many columns each region got and which blocks, other than air and bedrock, marked no region, the
most frequent first. A region no block marks is left out. A marked column goes into its region
whatever region of its layer it lay in before; a column no block marks keeps its region, so an
import run again with a better file mends the first.

## Corner cases {/* #corner-cases */}

- **A region the file names that a builder creates now**, or that another layer has, refuses the
  file.
- **A region of the file already in its layer** keeps its columns where no block marks it, takes
  the marked ones and gets the file's name and values over its own.
- **A builder filling a layer** while the import ends is not overwritten: the import puts its
  columns into the grid as it is then.
- **One import at a time**: another waits for it to end.
- **A stop of the server** during an import changes nothing; run it again after the start.
- **Chunks loaded** by an import are saved in the current format, as any chunk a player visits.
