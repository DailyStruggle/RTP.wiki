todo - describe each configuration file in /rtp/

Copies of the default config files can be found in the [resources directory](https://github.com/DailyStruggle/RTP/tree/V2/src/main/resources)

lang files, created at runtime, are intended to allow remapping of configuration names and thereby provide support for language packs without code changes, though it's mostly untested

### plugin.yml

plugin.yml describes commands and permissions. Bukkit picks these up at plugin enable.

### config.yml

config.yml contains basic settings that don't fit elsewhere, like global warmup and cooldown times and which commands to run after teleporting

### economy.yml

todo, low priority

### logging.yml

todo, low priority

### messages.yml

todo, low priority

### performance.yml

todo, low priority

### safety.yml

todo, low priority

### /worlds/

maps input location to target area, including player's current location

for each world, if a config file does not exist, copies and renames default.yml. _Do not delete default.yml_

if a player is in that world and has permission, point to that `region`

if a player does not have permission, point to the config file for the world specified by `override`

detects and breaks infinite loops on second reference to the same configuration

### /regions/

target areas, each will contain its own memory and tasks.

each new region is copied from default.yml or written by the server owner(s). _Do not delete default.yml_

**These files control the core features of RTP.**

mainly controls shape and vert

if a player does not have permission, point to the config file for the region specified by `override`

detects and breaks infinite loops on second reference to the same configuration