# Plugin Behavior
this page describes how the plugin behaves in common circumstances

## Command behavior

This plugin's response to a valid player command `rtp` is fairly basic

![diagram RTP command](https://github.com/DailyStruggle/RTP/assets/28832622/f715210f-ef3e-4cf1-977d-ac83bb3e4ee6)

All location selection is handled within region objects. If a region is not supplied, then world-to-region mappings are used, based on input or current player location.

Once a region is obtained, RTP executes a sequence of tasks for selection, loading, teleportation, then cleanup. 

Selection results may be supplied by a region's cache (filled asynchronously), which allows immediate execution of `SetupTeleport` to get to `LoadChunks`. If chunks are already loaded and the teleport delay has been met, then `LoadChunks` may immediately execute `DoTeleport`. This sequence can result in teleportation within milliseconds, on the condition that locations have already been prepared and additional chunks don't need to be loaded immediately. 

Once DoTeleport is executed, all remaining tasks are invisible to the player, so tasks like cleanup can be run later when timings allow.

There are additional behaviors not noted in the diagram, such as secondary placement validation and player messaging, left out to keep the core design clear.

## Caching behavior

On each gametick, an async task will be spawned. During this task, RTP will decide whether to execute a selection task for a region (region calls are divided across a time period supplied by configuration). The currently selected region may perform operations to find a valid location, or it may idle (do nothing) if its cache has reached its cacheCap value and no players have a personalQueue permission. 

It's important to note that the number of locations that may be held on a server is proportional to the summ of all cacheCap values and all players with rtp.personalQueue permission

Just like with commands, caching will log when it fails to select a location. A lot of these logs (e.g. more than one per second) usually indicates broken configuration or world generation.

todo - draw this