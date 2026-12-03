---
title: VersatiaRegions
sidebar_label: Overview
pagination_label: VersatiaRegions
counterpart: /experimental/plugins/regions
description: Installing VersatiaRegions, naming layers and regions in regions.yml, painting their shapes in game, and the files, commands and messages that come with it.
---

# VersatiaRegions

VersatiaRegions gives your server regions of any shape, in layers: lands, then the places inside
them, then whatever you need. In a layer every column of the world lies in at most one region, and
a place inherits from the region of every layer it lies in, the innermost one winning: a cemetery
painted inside a land takes the land's values unless it sets its own. You name the regions in
`regions.yml`, or builders add them with a command, and builders paint their shapes in game. What a region's values do is up to the plugins
reading them, such as your server's own; VersatiaRegions itself plays the music they name
([Region music](music.md)).

## Installing {/* #installing */}

Put `VersatiaRegions-0.0.1.jar` into `plugins/` next to VersatiaCore and start the server:

| Plugin | Dependency | Needed for |
|---|---|---|
| VersatiaCore | required | everything: VersatiaRegions runs on it |
| CommandAPI | optional | `/regions`, without which regions cannot be drawn; plugins still read the regions there are |

## Layers and regions {/* #layers-and-regions */}

`regions.yml` lists, per world, its layers in order, the outermost first, and in each layer its
regions with the values plugins read from them:

```yaml title="plugins/VersatiaRegions/regions.yml"
worlds:
  karhan:
    lands:
      vayron:
        respawn: vayron-square
      mildhen: {}
    places:
      vayron-cemetery:
        respawn: cemetery-gate
      hunting-grounds-10-15: {}
```

A player in the cemetery reads `respawn: cemetery-gate`, one anywhere else in Vayron
`vayron-square`. The hunting grounds may cross the border of Vayron and Mildhen: each of their
columns inherits from the land it lies in.

- **Ids** are lower-case letters, digits, `_` and `-`, and a region's is unique on the server.
- **A region without values** is written `{}`; `mildhen:` with nothing after it is lost when the
  file is read.
- **Builders add, change and delete regions** with `/regions create`, the menu of
  `/regions edit` and `/regions delete`, which write this file, keeping its comments, and apply
  at once: what they do is here for you to read and change.
- **Builders add layers** with `/regions layer create <layer>`, or by naming a new layer in
  `/regions create`, which lists the layers of their world with a clickable place between each
  two, the outermost first, and inserts the new one where they click. The world's section is written again in the new order, which drops the
  comments inside it.
- **A region's name** players read is in `plugins/VersatiaRegions/messages/regions.yml` under its
  id, which the menu of `/regions edit` writes too; a region with none there reads as its id:

```yaml title="plugins/VersatiaRegions/messages/regions.yml"
region:
  vayron: "Vayron"
  mildhen: "Mildhen"
  vayron-cemetery: "Cemetery of Vayron"
  hunting-grounds-10-15: "Hunting grounds (levels 10-15)"
```

`/versatia reload regions` applies a change of both files.

## Drawing a region {/* #drawing-a-region */}

`/regions create <layer> <region>` adds a region to a layer of the world you stand in and starts
you editing its area, as Change the area in the menu of `/regions edit <region>` (see
[Commands and permission](#commands)) does: you get the region brush (a blaze rod,
`editor.tool` of `config.yml`) and shows, within 48 blocks, the region's outline: its saved border
in green and the lines you draw in light green, both yours to change, and the borders of the other
regions of the layer in light blue, which you do not change here. Each outline and each border is a
glass wall from the lowest top block of its columns near you to two blocks over the highest, or,
with `editor.mark-height: surface`, blocks over the terrain; both glow through the terrain unless
`editor.mark-glow` is off. Nobody but builders sees them. A region shows its outline only while
someone edits its area; the others, those edited earlier included, show their borders. With the brush in your main hand:

| Input | Does |
|---|---|
| right click | adds the column clicked, with a line from the last one you added |
| Shift + right click | adds a column starting a new line |
| left click | removes the column clicked from the outline, a column of the saved border too |
| Shift + left click | removes the lines through the column clicked; on the saved border, its straight side through the column, stepped or not (a slope of one column up for every two across is a side too), keeping the corners where other sides go on |
| swap-hands key (F) | writes the outline as the region's new shape, wherever you look |

A click into the air reaches the block you look at, up to 128 blocks away, and a click on a mark
takes the mark's column, wherever on its wall you click; holding a button draws or removes as you
sweep. The brush breaks and uses nothing, and any other item in your hand builds
as always. After each change the action bar tells how many columns the region would have after F
(and how many of them lie in other regions), or that the outline encloses nothing yet. Everyone
editing a region edits the same outline, and sees the others' changes.
Stop editing, in the message telling you that you edit and in the menu, takes the brush away;
`/regions clear` throws your changes away, the outline being
the saved border again.

## Filling {/* #filling */}

F writes the outline as the region's new shape, wherever you look: the outline's columns and every
area it encloses, the enclosure judged by the sides of columns, so an outline touching only at
corners holds too. The outline starts as the region's saved border, so:

- **An unchanged outline** gives the region as it is.
- **An arc out of the region and back into it** adds what it encloses.
- **A stretch of the border removed and a line drawn across inside** cuts the region down to what
  the new outline encloses; the rest is the region's no longer.
- **Holes and enclaves** of other regions that the saved border enclosed stay out.
- **An outline drawn up to other regions** need not close by itself: their borders close it, and
  the region ends next to them, sharing nothing.
- **An outline enclosing nothing** is closed by the first F: a line joins the last column you added
  to the first of that chain of lines, and the next F writes it. One that cannot be closed is
  written as it is only for a region with no columns yet; a region that has some keeps them, and
  you are asked to close the outline.
- **A shape covering other regions** asks which side gives way: Cut the new region (it keeps out of
  the others) or Cut the existing ones (they lose what the new shape covers), clickable for a
  minute. You are told when a region loses all its columns or falls apart into pieces.
- **After a fill** the outline is the new saved border, so you go on editing, and the chat
  suggests what the region may want next, each a click that puts the command into your chat box:
  a name while it has none, the value keys other regions of its layer set and it does not, and
  any other value.

A region's border is its own row of columns: where two regions meet, you see two rows, one each.
Filled shapes are saved at once; the lines drawn are not, and a restart forgets them.

## Seeing the regions {/* #seeing-the-regions */}

`/regions show [layer]` shows you, as editing does, the borders of the regions of a layer of your
world in light blue, without editing any; without a layer, those of every layer, each in its
colour (`editor.layer-blocks` of `config.yml`), the message naming the layers in their colours.
Where the borders of two layers meet, the inner layer's shows. Hide them again with the message's
click, `/regions hide`, or by editing a region.

Wherever regions show, while editing too, a sign stands at the middle of each region within
128 blocks (`editor.sign-radius`), farther than the borders show: on the column of the region nearest to the mean of its columns, where
`/regions tp` takes you, so it lies in the region even where the region curves. It names the
region and its layer (`sign` of `messages/regions.yml`, four lines), on both sides, its front
turned to you when it appears, inside a block of red glass (`editor.sign-block`) glowing red
through the terrain, so that you find it from afar. Only your client has it: the world holds no
sign there.

## Commands and permission {/* #commands */}

All of `/regions` needs `versatia.regions.command.regions` (op by default). The chat suggests seven
commands, `/regions clear` while you edit a region and `/regions hide` while regions show:

| Command | Does |
|---|---|
| `/regions list` | lists the layers of every world, the outermost first, with the ids of their regions; a click on an id shows the region's menu, with its name and values, a click on `teleport` takes you to its middle, and a place before each layer and after the last adds a layer there |
| `/regions here` | lists the region of each layer at the column you stand in, the outermost layer first, with the region's id |
| `/regions show [layer]` | shows the borders of a layer's regions, or of every layer's (see [Seeing the regions](#seeing-the-regions)) |
| `/regions create <layer> <region>` | starts creating a region of a layer of your world, editing its area; `regions.yml` holds it from its first fill, so a region given up before leaves nothing; a layer the world lacks is added first, at the place you click among the world's layers (at once in a world without any) |
| `/regions edit <region>` | shows the region's menu |
| `/regions tp <region>` | teleports you onto the column of the region nearest to its middle, standing on the highest block there |
| `/regions delete <region>` | tells what deleting a region takes and offers to; `confirm` deletes its columns and its entry of `regions.yml`, values included, and its layer when it was the last region there |
| `/regions clear` | throws away what you changed of the outline of the region you edit |

The menu of `/regions edit` shows where the region is and how many columns it has, then a click for
each change:

- **Name**: change it, written like any message, or remove it, the region then reading as its id;
  give it one while it has none.
- **Values**: change or delete each, add one, or add one of the keys other regions of the layer
  set and this one does not. A value is `true` or `false`, a whole or a decimal number, else text.
- **Change the area**: starts editing it, as in [Drawing a region](#drawing-a-region); Stop
  editing while you do.
- **Teleport to it**: onto the column of the region nearest to its middle, standing on the
  highest block there.
- **Delete the region**: as `/regions delete`.

A region being created shows no name and no values in its menu: they come with its first fill.

A click that needs your input puts a command into the chat box for you to finish. Those commands
and the others the messages click are not suggested, and run typed as well:

| Command | Does |
|---|---|
| `/regions name <region> [name]` | sets the name players read; without a name the region reads as its id |
| `/regions set <region> <key> <value>` | sets a value |
| `/regions unset <region> <key>` | removes a value |
| `/regions area <region>` | starts editing a region's area, in its world |
| `/regions stop` | stops editing |
| `/regions resolve new` or `existing` | answers which side a filled shape cuts |
| `/regions layer create <layer> [position]` | adds an empty layer to your world; without a position, lists the layers with a clickable place to put it, 0 being the outermost |
| `/regions layer insert <world> <position> <layer>` | adds an empty layer to a world at a place, 0 being the outermost |
| `/regions layer delete <layer>` | deletes a layer of your world that has no region left |
| `/regions hide` | hides the regions `/regions show` shows |
| `/regions import <file>` | paints regions where the blocks an import file names lie under a map (see [Importing regions](importing.md)) |

## Files {/* #files */}

The shapes are kept in the world's folder, one file per layer, so they travel with the map:
`<world>/VersatiaRegions/regions/<layer>.bin`. Back them up with the world. A copy of the map
from your builders brings its shapes; its regions must be in your `regions.yml`.

```yaml title="plugins/VersatiaRegions/config.yml"
editor:
  tool: BLAZE_ROD
  reach: 128
  render-radius: 48
  mark-height: span
  mark-glow: true
  draft-block: LIME_STAINED_GLASS
  saved-block: GREEN_STAINED_GLASS
  existing-block: LIGHT_BLUE_STAINED_GLASS
  layer-blocks:
    - LIGHT_BLUE_STAINED_GLASS
    - ORANGE_STAINED_GLASS
    - MAGENTA_STAINED_GLASS
    - YELLOW_STAINED_GLASS
    - RED_STAINED_GLASS
    - PURPLE_STAINED_GLASS
    - WHITE_STAINED_GLASS
  sign-radius: 128
  sign-block: RED_STAINED_GLASS
```

| Key | What it is |
|---|---|
| `editor.tool` | the item builders draw with, a material name |
| `editor.reach` | how far a click into the air reaches, in blocks |
| `editor.render-radius` | how far from a builder outlines and borders show, 1 to 128 blocks; each marked column is an entity only builders see |
| `editor.mark-height` | `span`: every mark of an outline or a region's border reaches from the lowest top block of its columns within the render radius to two blocks over the highest; `surface`: a block over the column's top block |
| `editor.mark-glow` | whether the marks glow, seen through the terrain, in the colour of the dye their block is made with (white for another block) |
| `editor.draft-block`, `editor.saved-block`, `editor.existing-block` | the blocks marking the lines drawn, the saved border of the region edited and the borders of the other regions |
| `editor.layer-blocks` | the blocks marking each layer's borders when `/regions show` shows every layer, the outermost first; with more layers than blocks, the list starts again |
| `editor.sign-radius` | how far from a builder the regions' signs show, 1 to 512 blocks, within the builder's view distance |
| `editor.sign-block` | the block around each sign, glowing in the colour of the dye it is made with; the glow shows as far as the server tracks display entities (`entity-tracking-range.display` of `spigot.yml`, 128 blocks by default) |

The `music` keys of `config.yml` are on [Region music](music.md).

The texts builders read, and the sentence a player reads when a plugin stops them crossing into a
region without a reason of its own (`move.denied`), are in `messages/regions.yml` with the regions'
names; [Editing messages](../../messages.md) explains the format.

## Corner cases {/* #corner-cases */}

- **A region removed from regions.yml whose columns are still in a file** fails the start,
  naming the file and the region: put it back, then delete it with `/regions delete`.
- **Another builder changing the layer** while your fill is worked out asks you to fill again.
- **A region removed by a reload** while you edit it ends your editing at your next click.
- **Unloaded chunks** show no marks until you come closer.
- **A region being created** is forgotten, with its outline, once nobody edits it: its builders
  stopped, left the server or edit another region. A reload keeps it; a restart forgets it.
- **A block placed where a region's sign stands** hides the sign until it shows again.
- **A command the chat does not suggest**, typed, gets no suggestions for its arguments either.
- **A click of a menu** works for 12 hours after the menu was shown; show it again after that.
- **A fill over a box of more than 268 million columns** is refused.
