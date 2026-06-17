RTP defines its permissions in `plugin.yml` (and a few dynamic nodes, e.g. per-world / per-biome names, at runtime). Node names are case-insensitive. The authoritative, always-current list is in [plugin.yml](https://github.com/DailyStruggle/RTP/blob/V3/rtp-plugin/src/main/resources/plugin.yml); a fuller table with descriptions is in [docs/admin/COMMANDS.md](https://github.com/DailyStruggle/RTP/blob/V3/docs/admin/COMMANDS.md#full-permission-reference).

### Baseline (default: true)
| Node | Grants |
|---|---|
| `rtp.see` | See RTP messages and tab `/rtp` |
| `rtp.use` | Use `/rtp` to teleport yourself |
| `rtp.version` | Use `/rtp version` (alias `/rtp about`) |

### Bypasses & targeting (default: op)
| Node | Grants |
|---|---|
| `rtp.free` | Bypass economy charges |
| `rtp.noCooldown` | Bypass teleport cooldown |
| `rtp.noDelay` | Bypass teleport delay |
| `rtp.noDelay.chunks` | Bypass chunk-load delay |
| `rtp.noCancel` | Prevent teleport from being cancelled |
| `rtp.other` | Teleport another player with `player=<name>` |
| `rtp.notme` | Make yourself untargetable by others' `/rtp player=<name>` (console is exempt) |
| `rtp.world`, `rtp.worlds.*` | Use `world=` / target any world |
| `rtp.region`, `rtp.regions.*` | Use `region=` / target any region |
| `rtp.servers.*` | Target a region on any networked backend (network mode) |
| `rtp.params` | Override `shape` / `vert` / `worldBorderOverride` (implies `rtp.unqueued`) |
| `rtp.unqueued` | Generate a fresh location when none are queued |
| `rtp.biome`, `rtp.biome.*`, `rtp.biome.free` | Use the `biome=` parameter |

### Admin tooling (default: op)
| Node | Grants |
|---|---|
| `rtp.reload` | `/rtp reload` |
| `rtp.config` | `/rtp config` (legacy alias = `rtp.config.view` + `rtp.config.set`) |
| `rtp.config.view` / `rtp.config.set` / `rtp.config.set.<section>` | Scoped read / write of config files |
| `rtp.scan` | All `/rtp scan` subcommands |
| `rtp.test` | `/rtp test` runtime-test subcommands |
| `rtp.info` | `/rtp info` |
| `rtp.admin` | DRM/licensing info in `/rtp info`; umbrella over reload/config/scan/info |
| `rtp.*` | Aggregate; grants the full tree above |

### Interactive menu
| Node | Grants |
|---|---|
| `rtp.menu` | Open and use `/rtp menu` (see [Menu](https://github.com/DailyStruggle/RTP/wiki/Menu)) |
| `rtp.menu.admin` | Show the admin panel instead of the player picker rows |
| `rtp.config.view` | The config-editor row / config browsing within the menu |

### Auto-RTP on events (default: false)
Grant carefully - these teleport players automatically.
| Node | Triggers RTP on |
|---|---|
| `rtp.onevent.join` | every join |
| `rtp.onevent.firstjoin` | first join only |
| `rtp.onevent.respawn` | respawn after death |
| `rtp.onevent.changeworld` | changing worlds |
| `rtp.onevent.move` | movement |
| `rtp.onevent.teleport` | teleport (recursive) |
| `rtp.onevent.*` | all of the above |

### Per-player queue (default: false)
| Node | Grants |
|---|---|
| `rtp.personalqueue` | Reserve a pre-warmed location for this player |

> Each player with `rtp.personalqueue` increases the number of locations the server keeps in memory, on top of every region's `cacheCap`. Grant it deliberately.
