RTP is designed around the creation and usage of "regions", or pre-defined areas, each with its own parameters and memory.

regions can be added and removed arbitrarily, but updating a shape will clear region memory to fix mismatched datasets. While there are commands to set or update region parameters, those commands remove and re-add a region.

To ensure the plugin works out of the box with minimal effort, default region/world data is used as a foundation for creating a new world or region at runtime. These default parameters are configurable rather than built-in. The plugin will not work correctly without default configurations.  

When specifying parameters in a rtp command, a new region will be created from another region to meet those parameters. These temporary regions are deleted after use, and they do not retain information about which selections failed. Because of the lack of retained information and caching, this functionality is intended for testing rather than common use. I generally advise against the use of teleport parameters in player commands, signs, and portals.

Based on which world a player is in or what world name is given, their command will reference whatever region is specified in that world's configuration.