### /rtp 
randomly teleport
* world:[world] - teleport within a world's default region
* region:[region] - teleport within a specific region
* player:[player] - make a different player teleport
* biome:[biome] - find a biome within a region
* region parameters - make a temporary region to teleport the sender or specified player according to the given parameters, using default parameters where not defined. 

Subparameters depend on parameters provided and may change depending on types selected.

### /rtp help 
see commands that the user has permission for

### /rtp reload
reload regions and configuration files. Allow 5 seconds for settings propagation

### /rtp update
modify configuration at runtime via commands.

regions can be added or removed via this command, and all settings can be updated.

### /rtp fill
(Generates chunks if necessary, but the iteration used for shapes is not designed for perfect pregen)

Resets region memory on start.

load and check each chunk within the region, to learn bad placements and reduce future rerolls
* todo: list subcommands
* region:[region] - which region to fill

    As learned data becomes useless if region settings change, any fill commands should be run after region configuration