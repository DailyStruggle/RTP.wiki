(custom biomes not supported)
# 1.0 config.yml
config.yml contains an optional whitelist/blacklist, to be compared against a location/s biome before trying to load the chunk. This can be used for global regulation of biome placements.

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
  - DEEP_WARM_OCEAN
  - DEEP_OCEAN
  - RIVER
  - THE_VOID
  - THE_END
  - END_BARRENS
  - BASALT_DELTAS
  - SMALL_END_ISLANDS
  - FROZEN_RIVER
  - SNOWY_BEACH
  - STONE_SHORE
  - SWAMP
  - SWAMP_HILLS
  - MUSHROOM_FIELD_SHORE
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
  - MUSHROOM_FIELD_SHORE
```

# 2.0 Biome Parameter
When using /rtp with the rtp.biome permission, there's the option of specifying a biome to teleport to 

```
/rtp biome:[biome]
```

(todo: multiple biomes)

The selection algorithm will select a random location, then look up a nearest known location for the biome specified. If there is no known location for the biome, it will try a whole bunch of locations until it finds one or runs out of tries.

For best results, running /rtp fill will locate every biome within a region (that isn't blacklisted).

# 3.0 biomes in custom worlds
Because of limitations in how bukkit currently resolves biomes, biome selection within RTP might not work correctly with custom biomes. Where possible, it's preferable to use tools included with the world generator used.

I look forward to supporting custom biomes in the future.