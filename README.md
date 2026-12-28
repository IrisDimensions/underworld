![Underworld: a wooded valley of red trees and small lights below a dark stone cliff](.github/pictures/header.webp)

# Underworld

An [Iris](https://github.com/VolmitSoftware/Iris) pack for the Nether. It builds the land of [Overworld](https://github.com/IrisDimensions/overworld) out of Nether blocks: the same 386 biomes in the same places, with lava in the rivers and seas.

![Drowning Mire with its stone arches, on the left in Overworld and on the right in Underworld](.github/pictures/both-worlds.webp)

## Biomes

![The same sixteen places in both packs, here in Underworld: Ice Spikes, Mesa, Osaka Violet Forest, Mushroom Forest, Magnetics Glass, Tropical Volcanic Plains and ten more](.github/pictures/biomes.webp)

The [biome catalog](https://docs.volmitsoftware.com/iris/44-biome-catalog) shows every one of them, with its settings.

## Caves

![Twelve cave biomes, among them Amethyst Cavern, Mushroom Tunnels, Lantern Grotto and Rime Garden](.github/pictures/caves.webp)

## Coasts and seas

![The same nine places in Underworld, where every sea is lava: Mushroom Ocean, Prismatics Shore, Tropical Beach Charred, Dark depths, Swamp Ocean and four more](.github/pictures/seas.webp)

## Generation contract

- `underworld` is the active dimension. It keeps the Overworld height, continents, regions, biome selection, generators, caves, hydrology and coordinates, and uses `environment: NETHER` with `coordinateScale: 1.0`.
- `upperDimension` is intentionally empty, and the pack contains no roof dimension or upper-dimension resources.
- The active dimension uses full ambient block lighting and exact vanilla-Nether fog colors for each biome derivative. Its oceans, surface fluid, and enabled cave aquifers all resolve through the dimension fluid palette to lava; no lower pack palette places water or a waterlogged block.
- Streams, rivers, ponds, lakes, waterfalls, underground streams and springs use the same settings as in the Overworld and run through the same places. They carry lava, their beds are blackstone, basalt, netherrack and soul soil, and the water plants are left out.
- Lower terrain, cave, decorator, procedural, and object palettes use Nether terrain, vegetation, lighting, ores, and Nether structure materials instead of Overworld blocks.
- Cave families, cave shapes and cave biomes have the same key, size and place as in the Overworld, apart from Drowned Windows, which only this pack has, and the mixed sandstone caves, which the Overworld does not open from its hot region. The materials differ, cave pools hold lava, and there are no dirt or grass blocks in the caves. The amethyst caves and several of the prismatic caves are obsidian and polished blackstone in wavy stripes with a little amethyst or terracotta. No cave holds lamps; the only light comes from lava, glow lichen, amethyst crystals and magma veins in the rock, and in the ice caves from lava alone.
- Magnetics uses the same Magnetic Hollows, Flux Crystal Caverns and Polarity Grotto as the Overworld, in basalt, blackstone, obsidian and amethyst. Its floating islands have the same shapes too.
- The ice, sulfur and moss caves follow the Overworld room by room. The ice caves are soul soil and soul sand with pillars and walls of bone and quartz and diorite icicles; the Buried Hall is built from quartz bricks. The sulfur caves are basalt and blackstone with gilded blackstone, and netherrack where the Overworld has cinnabar. The moss caves are warped and crimson nylium with wart blocks, fungi and vines.
- Procedural trees, fungi, coral, crystals and rock formations have the same names, shapes and places as in the Overworld. The ice and glass formations even use identical recipe files; only the material snippets they name differ. Shores and oceans of the frozen regions take the ice formations in blackstone and basalt.
- Every active surface biome exposes sparse Nether quartz through a coherent Simplex gate calibrated to roughly 2% of surface columns, or about 5.1 candidates per chunk before competition with the biome's other decorators. Accepted columns form irregular connected surface veins averaging roughly 5 to 8 blocks per cluster instead of independent one-block flecks. Underground quartz and Nether gold use Minecraft 26.2's 16/10 attempts, configured vein sizes, netherrack-only host rule, and band from 10 blocks above the bottom to 10 below the top. Ancient debris uses the vanilla large absolute-Y 8..24 triangular pass and small bottom-to-top pass, both with sparse candidate shapes, full air-exposure rejection, and Nether-base-stone hosts. Regional duplicate ore and gilded-blackstone deposits are removed.
- All lower biomes have unique custom biome IDs, exact derivative fog colors, Nether ambience, no precipitation, and one of the five vanilla Nether derivatives. Native derivative spawn tables remain the baseline ecology. A compact Iris ambient layer supplements them with derivative-themed Piglins, Zombified Piglins, Hoglins, Magma Cubes, Skeletons, Endermen, and lava-surface Striders; aerial Ghasts remain native-only so their vanilla placement rules are preserved. Global and per-chunk cooldowns keep the supplemental population bounded, and every spawn entry uses equal rarity for Bukkit/modded parity. Arbitrary fire and soul-fire surface decorators run at 30% of their former fire-placement rate without reducing the non-fire entries in mixed palettes.
- Minecraft's own structures are off, listed in `importedStructures.disabled`, and none of its features generate. The pack builds its own fortresses, bastions and shattered gates instead, and fossils in the Fallen Lands. Structures and features of mods and datapacks still generate.
- Hamlets, towns, castles, forts, monasteries, stockades, camps, temples, stone circles, graveyards, crypts, dungeons, mines and ruins have the same names, layouts, sizes and places as in the Overworld. They are built from quartz, basalt, blackstone, nether brick, crimson and warped wood. Piglins live in the towns, piglin brutes guard them, young hoglins and striders fill the pens, and moats hold lava.
- Entities, spawners and loot are Nether-only. The Overworld mobs are left out.

The lower terrain layout is designed to be coordinate-for-coordinate compatible with the source Overworld graph when both worlds use the same seed. Palette changes alter blocks but not the lower generator links, noise fields, biome lists, height ranges, or coordinate transforms.

## Install and validate

Current Iris builds do not download packs during startup. `/iris download pack=underworld` installs the flat-root stable asset through `https://github.com/IrisDimensions/underworld/releases/latest/download/underworld.zip`. Manual installation remains supported by extracting or copying this entire tree as `underworld` under the Iris packs root:

- Bukkit/Paper/Folia: `plugins/Iris/packs/underworld/`
- Fabric/Forge/NeoForge: `config/irisworldgen/packs/underworld/`

On Bukkit-family servers, validate with:

```text
/iris pack validate pack=underworld
/iris pack status pack=underworld
```

Before marking terrain or generation changes with `V+`, use Java 25 from a current Iris checkout for the offline generation and bounded hydrology coverage gates:

```text
./gradlew --no-daemon :probe:genProbe \
  -PprobePack=/absolute/path/to/underworld \
  -PprobeDimension=underworld \
  -PprobeWarmupChunks=64 \
  -PprobeMeasuredChunks=256 \
  -PprobeStudio=true

./gradlew --no-daemon :probe:hydrologyPackProbe \
  -PprobePack=/absolute/path/to/underworld \
  -PprobeDimension=underworld \
  -PprobeSeeds=1,19,331,1337 \
  -PprobeMinimumTileX=8 \
  -PprobeMaximumTileX=23 \
  -PprobeMinimumTileZ=8 \
  -PprobeMaximumTileZ=23 \
  -PprobeRequiredCoverage=SURFACE_POOL@lava,RIFFLE@lava,CASCADE@lava,WATERFALL@lava,UNDERGROUND_POOL@lava,UNDERGROUND_DROP@lava,SINKHOLE@lava,INLAND_GROTTO@lava,DEEP_POOL@deep_lava \
  -PprobeStudio=true

./gradlew --no-daemon :probe:generationOrderProbe \
  -PprobePack=/absolute/path/to/underworld \
  -PprobeDimension=underworld \
  -PprobeSeed=77 \
  -PprobeMinimumChunkX=2048 \
  -PprobeMaximumChunkX=2051 \
  -PprobeMinimumChunkZ=2048 \
  -PprobeMaximumChunkZ=2051 \
  -PprobeParallelism=4 \
  -PprobeShuffleSeed=1337 \
  -PprobeMulticore=false \
  -PprobeStudio=true
```

The generation probe runs the canonical pack validator before creating its test engine. The hydrology probe scans 1,024 explicit seed-tile combinations and fails unless every required feature/profile selector is accepted. The generation-order probe requires identical block and biome output across forward, reverse, shuffled, and bounded-parallel generation.

Create a disposable managed world with `/iris create underworld_test type=underworld seed=1337`. A managed `iris:*` world is not automatically the destination of vanilla Nether portals. To replace the selected save's actual Nether in place, back it up, run `/iris replace minecraft:the_nether type=underworld`, and restart once; Iris preserves the canonical Nether identity and seed while replacing its chunk store and generator. `coordinateScale: 1.0` supplies the 1:1 ratio.

The stable ZIP contains only the active lower-dimension resources.

## Pack publication

An unmarked commit at the head of `master` updates the mutable `beta` prerelease. If the full head commit message contains the literal, case-sensitive marker `V+`, beta publication is skipped and that exact commit is published as a stable release instead. The release tag is the positive integer `version` in `dimensions/underworld.json`, and the flat-root release asset is `underworld.zip`.

Stable version tags are immutable. Increment the dimension version before marking another commit with `V+`; publication fails if that version tag already exists. Stable publication only checks the archive and dimension identity, creates the flat-root ZIP, and publishes it with the commit changes since the previous stable release. It does not clone or build Iris or run generation probes.

The `Publish V+ Pack Release` manual workflow defaults to a non-publishing dry run and can publish the selected commit without a `V+` marker when `dry_run` is disabled.

Both publication workflows build and integrity-check a flat-root `underworld.zip` from the exact triggering commit, then publish that archive. Generation probes remain an explicit pre-release QA step and are not part of publication.

## Source and credits

Underworld continuously tracks the sibling IrisDimensions Overworld repository for terrain geometry while retaining independent ores and Nether-specific materials and runtime content. The original pack credits Astrash, ArMiN231, Brian, Coco, Cyberpwn, Espen, K530, RaydenKonig, RepixelatedMC, and Strangeone101. See `IrisDimensions-license.md` for the source license.
