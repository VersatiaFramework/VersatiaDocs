---
title: VersatiaNpcs
counterpart: /admin/experimental/npcs
description: What VersatiaNpcs adds to Citizens NPCs, and how your plugin offers skins that builders give NPCs with /npcs skin set.
---

# VersatiaNpcs

VersatiaNpcs adds to [Citizens](https://citizensnpcs.co/) NPCs what a server builds its world with:
an NPC walks the points of its route round and round, builders draw the route in game with a tool
that shows every point and the path the NPC will really take, and an NPC wears a skin chosen by
name from the sources plugins offer, such as the looks of a class. Citizens keeps the NPCs
themselves; VersatiaNpcs keeps their routes and chosen skins.

Your plugin works with it in one way: it offers skins. Its NPCs are Citizens NPCs, so everything
else goes through the Citizens API and its events; VersatiaNpcs fires no events of its own.

:::admin

Installing VersatiaNpcs, editing NPCs in game and its files are on the
[VersatiaNpcs](/admin/experimental/npcs) page of the server admin guide.

:::

## Offering skins {/* #offering-skins */}

A builder gives an NPC a skin with `/npcs skin set <source> <path…>`: the name of a source, then the
words of the skin's path. VersatiaNpcs registers its own `skins.yml` as the source `npcs`; your
plugin adds a source by injecting `NpcSkins` and registering an `NpcSkinSource` under a name. The
source lists the paths of its skins, words separated by `/`, and gives the texture of each: the
value and Mojang's signature, as mineskin.org gives them.

Add VersatiaNpcs to the build with `compileOnly("dev.versatia:VersatiaNpcs:0.0.1")`, put it under
`softdepend:` in `plugin.yml` and mark the source with `@ConditionalOnPlugin("VersatiaNpcs")`, so
your plugin runs without it:

```kotlin title="OutfitSkinSource.kt"
@ConditionalOnPlugin("VersatiaNpcs")
@LocalBean
class OutfitSkinSource(private val npcSkins: NpcSkins, private val outfits: Outfits) : NpcSkinSource {
    @AutoInvoke(Phase.PLUGIN_RELOAD_OR_START)
    fun register() = npcSkins.register("outfits", this)

    override fun paths() = outfits.all().map { "${it.kind}/${it.name}" }

    override fun texture(path: String) = outfits.at(path)?.texture
}
```

An outfit holds its texture as a `SkinTexture(value, signature)`. `/npcs skin set outfits guard red`
then dresses the selected NPC in the outfit at `guard/red`, and tab completion offers each word.
Registering again, at every start and reload of what the skins are read from, replaces the source
and dresses every NPC wearing one of its skins again, so a changed texture reaches the NPCs by
itself. Name a class that offers NPC skins after the role, ending in `SkinSource`.

## Corner cases {/* #corner-cases */}

- **NPCs keep their skins without the source.** The texture goes onto the Citizens skin trait with
  its signature, so an NPC wears it while the plugin that offered it is stopped or gone, and Citizens
  never asks Mojang for it. When the source is back without that path, the NPC keeps what it wears
  and the log names the skin.
- **A name belongs to one plugin.** Registering a name another plugin registered fails, naming that
  plugin; your plugin's sources go when it stops.
- **Paths are words.** A path is split at `/` into the words a builder types, so a word holds no
  space; the source's own order is the order tab completion offers.
