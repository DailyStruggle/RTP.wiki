### /rtp 
randomly teleport
* world:[world] - teleport within a world's default region
* region:[region] - teleport within a specific region
* player:[player] - make a different player teleport
* near:[player] - randomly teleport in a configured radius around another player
* biome:[biome] - find a biome within a region
* region parameters - make a temporary region to teleport the sender or specified player according to the given parameters, using default parameters where not defined 

### /rtp help 
see commands that the user has permission for

### /rtp reload
reload regions and configuration files. Allow 5 seconds for settings propagation

### /rtp update
make or change configuration files

### /rtp fill
load and check each chunk within the region, to learn bad placements and reduce future rerolls
* todo: list subcommands
* region:[region] - which region to fill

    As learned data becomes useless if region settings change, any fill commands should be run after region configuration