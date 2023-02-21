Todo: update for v2 commands, add diagrams

### Page Goal
A main goal of this plugin is intuitive interaction, so a thorough understanding of this plugin's design is unsurprisingly rare.

When using parameters that don't map to a known region, the plugin will instantiate a single-use region and start searching from scratch. If used for general teleportation, this can lead to unexpectedly long teleport times.

The goal of this wiki page is to patch a knowledge gap and lay out some useful setup steps, depending on the experience desired.

**brackets signify a placeholder**, e.g. `[region]` -> `nether`

### rtp info

With the `rtp.info` permission, you can check region and world settings for any regions and worlds you have access to.

`/rtp info`

`/rtp info region:[]`

`/rtp info world:[]`

### Single World, Single Region
As the simplest configuration, there's only one place you want people to go to when they teleport randomly.

There's already a default region, and you can adjust it to your needs by editing `regions/default.yml` 

or somewhat more simply by using `/rtp update regions default.yml [setting]:[value]` with any/all settings that you feel like adjusting, in any order.

### Single World, Multiple Regions
More regions means more configuration.

You can create a new region by adding a section in `regions.yml` and copy/paste region configuration

or more simply by using `/rtp update regions add:[new region name]` with any/all settings that you feel like adjusting, in any order.

To delete a region, remove its file from the regions directory after shutdown.

Only one region can be selected by default when using `/rtp`. You can change that region mapping in `worlds/[world name].yml` or by using `/rtp update worlds [world name].yml region:[]`. If a world added at runtime is for some reason not being recognized, it should be available on next restart.

### Multiple Worlds, Multiple Regions
Same as above, there is one default region, so you need to make more. Follow above instructions for creating regions. 

To create regions in other worlds, modify `world` in `region/[].yml` or specify `world:[]` in your `update regions` commands.

To call other regions from other worlds, modify `worlds/[world name].yml` or use `/rtp update worlds [world name].yml region:[]`