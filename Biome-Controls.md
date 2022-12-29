(custom biomes not supported)
# 1.0 safety.yml
safety.yml contains an optional whitelist/blacklist, to be compared against a location/s biome before trying to load the chunk. This can be used for global regulation of biome placements.

## 1.1 example uses
here are some example use cases

### 1.1.1 optimization
by removing any biome that's likely to produce an undesired block (e.g. water), the chunk won't need to be loaded to check that block.

here's a sample of a 1.17 biome list to reduce water and void hits
```
biomeWhitelist: false
biomes:
  - OCEAN
  - WARM_OCEAN
  - COLD_OCEAN
  - DEEP_COLD_OCEAN
  - DEEP_FROZEN_OCEAN
  - DEEP_LUKEWARM_OCEAN
  - DEEP_OCEAN
  - RIVER
  - THE_VOID
  - THE_END
  - END_BARRENS
  - BASALT_DELTAS
  - SMALL_END_ISLANDS
  - FROZEN_RIVER
  - SNOWY_BEACH
  - STONY_SHORE
  - SWAMP
```

### 1.1.2 Manipulating Biome Rarity
by removing biomes as selection options, you can force players to explore to find them.

You can whitelist common biomes, e.g.
```
biomeWhitelist: true
biomes:
  - DESERT
  - PLAINS
  - NETHER_WASTES
  - END_HIGHLANDS
```

or you can cut out specific biomes, e.g.
```
biomeWhitelist: false
biomes:
  - MUSHROOM_FIELDS
```

# 2.0 Biome Parameter
When using /rtp with the rtp.biome permission, there's the option of specifying a biome to teleport to, based on which biomes you have permission to access.

```
/rtp biome:[biome]
```

As of 2.0.0, you can also select from multiple biomes, e.g.

```
/rtp biome:[biome1],[biome2],[biome3]
```

This will allow placement in any of the given biomes.

# 3.0 biomes in custom worlds
Because of limitations in how bukkit currently resolves biomes, biome selection provided by RTP might not work correctly with custom biomes.

As of 2.0.0, biome functions can be overridden using `BukkitRTPWorld.setBiomeGetter()` and `BukkitRTPWorld.setBiomesGetter()` to support any/all custom biomes situationally