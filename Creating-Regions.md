Region creation is done using the setRegion command. The name given is created as a new region.

For example,
_/rtp setRegion region:nether world:world_nether_

this will create a new region that will teleport players somewhere in world_nether



Then you can set it as a world's default region using the setWorld command.

_/rtp setWorld world:world_nether region:nether_

this will ensure that when a player calls /rtp with no parameters in world_nether and has the proper permissions, they will be teleported somewhere within the region named "nether"