# Intended usage

LeafRTP is built around one core idea: **a region is a pre-defined area with its own parameters and its own memory.** Almost everything else - caching, safety scanning, spatial memory, per-world behavior - hangs off that idea. Read this page first; it explains the model the rest of the wiki assumes you already have.

!!! note "The one-sentence mental model"
    You define **regions** (where players may land and how), you point each **world** at a region, and players run a parameter-free `/rtp`. The engine pre-generates and remembers safe destinations per region so the teleport is instant and never freezes the server.

---

## The happy path

This is how LeafRTP is meant to be run, start to finish:

1. **Install** the jar and start the server once so the default config tree is written.
2. **Configure** your region geometry (shape, size, center) - see [Regions](https://github.com/DailyStruggle/RTP/wiki/Regions) and [Typical configuration order](https://github.com/DailyStruggle/RTP/wiki/Typical-Configuration-Order).
3. **Point each world at a region** in that world's configuration - see [Worlds](https://github.com/DailyStruggle/RTP/wiki/Worlds).
4. **Warm the caches** with `/rtp scan start region=<name>` for each reasonably-sized region - see [Scan and spatial memory](https://github.com/DailyStruggle/RTP/wiki/Scan-and-Spatial-Memory).
5. Let players run a plain **`/rtp`**. Their command resolves to whichever region their current world (or a named world) points at.

!!! tip "Plain `/rtp` is the supported path"
    The everyday command players, signs, and portals should fire is a bare `/rtp` (optionally `/rtp <world>`). That path is fully cached, safety-checked, and remembers past failures. Parameterized commands are a different story - see the warning below.

---

## A typical use case, worked end to end

Here is the most common scenario, with the exact steps you would actually run.

**Goal:** On a survival server, you want players to type `/rtp` and be scattered somewhere safe within 10,000 blocks of spawn in the overworld, instantly and without lagging the server.

1. **Install and start once.** Drop the jar in, start the server, and let LeafRTP write its default config tree. Stop the server (or use `/rtp reload` after editing).

2. **Define the region.** In the overworld region's config, give it a circular shape centered on spawn with a 10,000-block radius:

    ```yaml
    # in the region's configuration (see the Regions page for the exact file)
    shape: CIRCLE
    radius: 10000
    centerX: 0
    centerZ: 0
    ```

3. **Point the world at the region.** In the overworld's world config, set its region to the one you just defined so a plain `/rtp` from that world resolves to it (see [Worlds](https://github.com/DailyStruggle/RTP/wiki/Worlds)).

4. **Warm the cache before players arrive.** Run the scan so the region pre-generates and safety-checks destinations in the background:

    ```text
    /rtp scan start region=overworld
    ```

    Let it finish (check progress with `/rtp scan info`). Now the region has a cache of ready, pre-verified spots.

5. **Players use it.** A player simply types:

    ```text
    /rtp
    ```

    LeafRTP looks at the player's current world, finds the region it points at, and hands out a cached safe coordinate - the teleport is instant.

!!! note "That is the whole loop"
    Configure a region -> point a world at it -> scan to warm it -> players run plain `/rtp`. Everything else on this page is explaining *why* those steps are the right ones and what happens if you deviate from them.

---

## Why it scans the world ahead of time

Finding a *safe* random spot is expensive. To know whether some `(x, z)` is a good destination, the engine has to load the chunk there and inspect it - is the surface solid, is it lava or a cactus, is it inside a claim, is it under the void? On a large world most chunks are not even generated yet, so the first look may force the server to **generate terrain from scratch**. Doing that work the instant a player types `/rtp` is exactly what makes legacy random-teleport plugins freeze the main thread: the player waits, and so does everyone else on the server.

LeafRTP refuses to pay that cost on the hot path. Instead it does the expensive part **ahead of time and off the main thread**:

- A background process pre-generates candidate coordinates, loads their chunks asynchronously, runs the safety checks, and stores the winners in the region's **cache**.
- Spots that fail are recorded in the region's **failure map** so the engine never wastes time re-checking them.

By the time a player runs `/rtp`, the answer is already sitting in the cache - the teleport just hands out a ready, pre-verified coordinate. That is why the teleport feels instant and never stalls the server.

!!! tip "`/rtp scan` is how you fill the cache deliberately"
    You do not have to wait for organic traffic to warm a region. Running `/rtp scan start region=<name>` walks the region's coordinate space up front, generating and safety-checking it in the background, so the cache and failure map are populated before the first player ever teleports. See [Scan and spatial memory](https://github.com/DailyStruggle/RTP/wiki/Scan-and-Spatial-Memory).

This pre-scanned, remembered data **is** the region's memory - and that is exactly why a shape change is disruptive, as the next section explains.

---

## Regions are the unit of everything

A region owns its parameters **and** its memory. That coupling is deliberate and has two practical consequences:

- **You can add and remove regions freely.** Treat them as the knobs you tune.
- **Changing a region's shape clears that region's memory.** (See below for why a shape and a region's memory are tied together.)

### What a shape is, and why it owns the memory

A region's **shape** is the parameter that defines its *geometry* - the boundary in which destinations may be picked (for example a circle or a square) together with its size and center. It is the single most fundamental property of a region: it answers "which coordinates are even eligible to land in?"

LeafRTP does not roll fresh random coordinates on every teleport. Instead, each region keeps **memory** about its own coordinate space:

- a **cache** of pre-generated, already-verified safe destinations, and
- a **failure map** (spatial memory) recording which spots were already found unsafe so they are never retried.

Both of those are indexed against the exact set of coordinates the shape produces. The engine's coordinate selector maps the shape's 2D area onto a 1D sequence (an Archimedean-spiral mapping), and every cached location and every "this spot is bad" mark is recorded as a position in *that* sequence.

The moment you change the shape, that mapping changes: the same index now points at a different physical location, a smaller shape no longer contains spots the old map flagged, a larger one has spots the map never saw. The stored cache and failure map are now describing an area that no longer exists, so reusing them would teleport players to wrong or unsafe coordinates. To stay correct, LeafRTP **discards a region's memory whenever its shape changes** and rebuilds from scratch.

!!! note "This is why shape changes are special"
    Most region parameters can be nudged cheaply. A shape change is the one edit that necessarily throws away everything the region has learned, because the shape *defines* the coordinate space that the cache and failure map are built on top of. That is the whole reason the warning below exists.

!!! warning "Set/update commands rebuild the region"
    The commands that set or update region parameters work by **removing and re-adding** the region. That is expected behavior, not a bug - but it means an update resets that region's cache and memory. Tune deliberately, not repeatedly.

---

## Defaults make it work out of the box

To run with minimal effort, LeafRTP uses **default region and world data** as the template for any new world or region created at runtime.

- These defaults are **configurable**, not hard-coded - you can change what a freshly-created world or region inherits.
- They are also **required**: the plugin will not behave correctly if the default configuration is missing. Do not delete the default entries.

!!! note "New worlds inherit, they don't break"
    When a world appears that you never configured, LeafRTP creates a region for it from your defaults rather than failing. Set your defaults to something sane and new worlds just work.

---

## How a command resolves to a region

When a player runs `/rtp` (or `/rtp <world>`), LeafRTP looks at the world in question and uses **whatever region that world's configuration specifies**. You do not address regions directly in the common case - the world-to-region mapping does it for you.

| Player runs | LeafRTP teleports them using |
|---|---|
| `/rtp` | The region configured for the player's **current** world |
| `/rtp <world>` | The region configured for the **named** world |

---

## Teleport parameters are for testing, not production

LeafRTP lets you pass parameters in a command (a custom shape, radius, center, and so on). This exists, but it is **not** the intended everyday path.

When you specify parameters, LeafRTP builds a **temporary region** cloned from an existing one to satisfy them. That temporary region:

- is **deleted after use**, so nothing it generates is reused;
- **does not retain** which selections failed, so it cannot learn or skip bad spots;
- is therefore **uncached** - every call pays full generation cost.

!!! warning "Do not wire teleport parameters into player commands, signs, or portals"
    Because parameterized teleports skip caching and spatial memory, they are far more expensive and can stall under load. Use them for **testing** a region's settings, then bake those settings into a real, named region. For anything players trigger, use a plain `/rtp` pointed at a configured region. See [What NOT to do!](https://github.com/DailyStruggle/RTP/wiki/What-NOT-to-do!).

---

## Key takeaways

| If you want to... | Do this |
|---|---|
| Give players a fast, safe random teleport | Configure a region, point the world at it, let players run plain `/rtp` |
| Avoid first-teleport lag | Run `/rtp scan start region=<name>` after configuring |
| Change where/how a region lands players | Edit the region (knowing it rebuilds and clears that region's memory) |
| Have new worlds "just work" | Keep sane, complete **default** region/world config |
| Test a one-off shape or radius | Use teleport parameters - but never bind them to player commands/signs/portals |

---

## Where to go next

- [Regions](https://github.com/DailyStruggle/RTP/wiki/Regions) and [Worlds](https://github.com/DailyStruggle/RTP/wiki/Worlds) - configure the model this page describes.
- [Typical configuration order](https://github.com/DailyStruggle/RTP/wiki/Typical-Configuration-Order) - the recommended setup sequence.
- [Scan and spatial memory](https://github.com/DailyStruggle/RTP/wiki/Scan-and-Spatial-Memory) - warm the caches and persist failure maps.
- [What NOT to do!](https://github.com/DailyStruggle/RTP/wiki/What-NOT-to-do!) - the anti-patterns, including parameterized player teleports.
- [Behavior](https://github.com/DailyStruggle/RTP/wiki/Behavior) - the runtime story in more depth.
