Core -> /regions/ -> /worlds/ -> Core again & scan (sometimes)

Core configuration, such as config.yml and performance.yml, contains a few important details like warmup, cooldown, and use rate. For testing purposes, set player cooldowns low and raise them again once the other configuration is in order.

Biome and block configuration in safety.yml should be configured prior to testing, based on the server that's using the plugin.

/regions/ configuration controls where players can land. By default, there is only one place and it targets the server's primary world, as I don't know your world names or desired configuration ahead of time. Set the region's `world` to your desired world name, e.g. `world` or `survival` or `resource`. In many cases, operators will prefer to define additional regions so that players can use `/rtp` contextually for other areas in their overworld, nether, end, and/or custom dimensions.

/worlds/ configuration controls which regions to use based on player location or world input. You'll find that default configuration references one region, `default`, which is found at `/regions/default.yml` 

Check your logs for selection failures and correct your region settings and safety.yml according to the shape of the land.

Revisit your core configuration files for global settings, like costs, cooldowns, messages, and player safety.

Once your settings are final and the server is not yet released, consider running `/rtp scan region=x` one at a time for each region in static worlds to pre-build its spatial memory (the bad-location map), thereby reducing this plugin's time costs once the server is released.
