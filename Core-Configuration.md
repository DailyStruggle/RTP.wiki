The default config files are bundled in the plugin jar and copied into your `plugins/RTP/` folder (on Fabric/NeoForge, `config/rtp/`) on first run. The packaged copies live in the [resources directory](https://github.com/DailyStruggle/RTP/tree/V3/rtp-plugin/src/main/resources).

`lang/<locale>/` files remap configuration and message names so language packs can ship without code changes. See [TRANSLATION_GUIDE](https://github.com/DailyStruggle/RTP/blob/V3/docs/dev/TRANSLATION_GUIDE.md).

You can edit any of these on disk and run `/rtp reload`, or change individual keys at runtime with `/rtp config <file> <key>=<value>` (atomic write + auto-reload).

### Top-level files

| File | Purpose |
|---|---|
| [`config.yml`](https://github.com/DailyStruggle/RTP/wiki/Config-yml) | Basic settings that don't fit elsewhere - teleport delay/cooldown, post-teleport commands, database, menu, etc. |
| [`economy.yml`](https://github.com/DailyStruggle/RTP/wiki/Economy) | Price-related settings. Requires Vault as an economy interface. |
| [`safety.yml`](https://github.com/DailyStruggle/RTP/wiki/Safety) | Placement validation and correction: valid/invalid biomes and blocks, the block-token grammar, fall/suffocation platform creation. |
| [`performance.yml`](https://github.com/DailyStruggle/RTP/wiki/Performance) | Tuning for faster/slower servers (cache rate, cache caps, attempt limits, async behavior). Edit case by case - misuse can effectively DDoS the server. |
| [`messages.yml`](https://github.com/DailyStruggle/RTP/wiki/Messages) | All user-facing messages. Supports Bukkit color codes, hex color codes, MiniMessage tags, and PlaceholderAPI placeholders. Read it before requesting formatting support. |
| [`logging.yml`](https://github.com/DailyStruggle/RTP/wiki/Logging) | Enable/disable specific log categories. |
| [`language.yml`](https://github.com/DailyStruggle/RTP/wiki/Language) | Select the active locale. Changed via the dedicated language path (re-initializes every parser). |
| [`integrations.yml`](https://github.com/DailyStruggle/RTP/wiki/Integrations) | Third-party hook settings (claim plugins, PvP/combat-tag gate, etc.). |
| [`metrics.yml`](https://github.com/DailyStruggle/RTP/wiki/Metrics) | Runtime-metrics (TPS/MSPT/heap/queue) settings. |
| [`network.yml`](https://github.com/DailyStruggle/RTP/wiki/Network) | Multi-server / proxy (network mode) settings: transport, backend selection, reservation tokens. |

### Directories

| Directory | Purpose |
|---|---|
| `worlds/` | Maps an input location (a world name or the player's current world) to a target region. See [Worlds](https://github.com/DailyStruggle/RTP/wiki/Worlds). |
| `regions/` | Target areas - each holds its own memory and tasks; controls shape and vert. See [Regions](https://github.com/DailyStruggle/RTP/wiki/Regions). |
| `effects/` | Lifecycle effect presets (particles, sounds, fireworks, potions). See [Effects](https://github.com/DailyStruggle/RTP/wiki/Effects). |
| `schematics/` | Optional schematics used by some placement features. |

**Do not delete `default.yml`** in `worlds/` or `regions/`. New worlds/regions are created at runtime by copying it. Both directories detect and break infinite `override` loops on a second reference to the same configuration; if a player lacks permission for a world/region, RTP follows that file's `override` to the fallback configuration.
