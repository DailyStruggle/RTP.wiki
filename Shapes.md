RTP regions select shapes based on their names in code, provided by [Shape](https://github.com/DailyStruggle/RTP/blob/V3/rtp-core/src/main/java/io/github/dailystruggle/rtp/common/selection/region/selectors/shapes/Shape.java). Shapes can be added at runtime, such as with [chunky shapes](https://github.com/DailyStruggle/RTP/blob/V3/rtp-core/src/main/java/io/github/dailystruggle/rtp/common/tools/ChunkyRTPShape.java)

Each shape operates with its own parameters, e.g. a circle uses a radius but a rectangle uses width and height. Shape configuration in region files will update with each shape change to show each shape's configuration. Most users will not need to know each shape's configuration keys ahead of time, only the name of the shape desired.

There is a subclass of shape that I call a "memory shape" in code, which can contain and reference lookup tables built from prior selections. I use it for all shapes provided by RTP but custom shapes may or may not behave in the same ways.

The shape is configured in the region file (`regions/<name>.yml`) under `shape:`. Set `shape.name` to one of the names below and the block rewrites itself to expose that shape's keys.

RTP provides a few common shapes to work with:
* CIRCLE
* ELLIPSE (a circle with separate x/z radii)
* SQUARE
* RECTANGLE
* CIRCLE_NORMAL (gaussian distribution in a circle)
* SQUARE_NORMAL (gaussian distribution in a square)
* POLYGON (an admin-authored polygon - see below)

Chunky also uses a shape system. If chunky is installed, RTP will construct additional shapes using Chunky's shape names and location verification within a rectangle (rejection sampling with memory).

## Shared inputs

These keys appear on most of the built-in memory shapes. Each shape section below lists exactly which of these it uses.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | enum | `ACCUMULATE` | Biome / bad-location handling (see table below). |
| `radius` | integer | `256` | Outer radius - maximum extent from the center. |
| `centerRadius` | integer | `64` | Inner hollow radius - no teleports occur inside it. |
| `centerX` | coordinate | `0` | X coordinate of the shape's center. |
| `centerZ` | coordinate | `0` | Z coordinate of the shape's center. |
| `weight` | float | `1.0` | Distribution bias. `>1.0` biases toward the outer edge, `<1.0` toward the center. |
| `uniquePlacements` | integer | `0` | Chunk radius cleared around each used spot so it is never reused. `0` = off, `1` = the landing chunk only, `N` = a `(2N-1)x(2N-1)` chunk square. |
| `expand` | boolean | `false` | If true, the searchable area grows to compensate for discovered bad locations, keeping roughly the original number of valid spots. |

### `mode` values

| Value | Behavior |
|---|---|
| `ACCUMULATE` | Remember which areas map to which biomes and reuse that data to speed up future selections. The default. |
| `NEAREST` | When a pick is in the wrong biome, search for the nearest valid biome location. Most accurate, most expensive. |
| `REROLL` | When a pick is in the wrong biome, re-roll and try again. Simple and usually fast. |
| `NONE` | No biome handling - use the first selected location regardless of biome. |

## CIRCLE

A disc centered on (`centerX`, `centerZ`), bounded by `radius`, with an optional hollow center of `centerRadius`.

| Key | Default |
|---|---|
| `mode` | `ACCUMULATE` |
| `radius` | `256` |
| `centerRadius` | `64` |
| `centerX` / `centerZ` | `0` / `0` |
| `weight` | `1.0` |
| `uniquePlacements` | `0` |
| `expand` | `false` |

```yaml
shape:
  name: "CIRCLE"
  mode: "ACCUMULATE"
  radius: 256
  centerRadius: 64
  centerX: 0
  centerZ: 0
  weight: 1.0
  uniquePlacements: 0
  expand: false
```

## SQUARE

A square centered on (`centerX`, `centerZ`). It takes the **same keys as `CIRCLE`**; `radius` is interpreted as the distance from the center to an edge (half the side length), and `centerRadius` is the half-extent of a square hollow center.

| Key | Default |
|---|---|
| `mode` | `ACCUMULATE` |
| `radius` | `256` |
| `centerRadius` | `64` |
| `centerX` / `centerZ` | `0` / `0` |
| `weight` | `1.0` |
| `uniquePlacements` | `0` |
| `expand` | `false` |

```yaml
shape:
  name: "SQUARE"
  mode: "ACCUMULATE"
  radius: 256
  centerRadius: 64
  centerX: 0
  centerZ: 0
  weight: 1.0
  uniquePlacements: 0
  expand: false
```

## ELLIPSE

A circle with a separate radius per axis, plus rotation. `radius` / `centerRadius` are the first axis; `radius2` / `centerRadius2` are the second axis. The wider of each pair sets the bounding extent.

| Key | Default | Notes |
|---|---|---|
| `mode` | `ACCUMULATE` | |
| `radius` | `256` | First axis outer radius. |
| `radius2` | `256` | Second axis outer radius. |
| `centerRadius` | `64` | First axis inner (hollow) radius. |
| `centerRadius2` | `64` | Second axis inner radius. |
| `rotation` | `0` | Rotation of both ellipses in degrees, around (`centerX`, `centerZ`). |
| `centerX` / `centerZ` | `0` / `0` | |
| `weight` | `1.0` | |
| `uniquePlacements` | `0` | |
| `expand` | `false` | |

```yaml
shape:
  name: "ELLIPSE"
  mode: "ACCUMULATE"
  radius: 512
  radius2: 256
  centerRadius: 64
  centerRadius2: 64
  rotation: 0
  centerX: 0
  centerZ: 0
  weight: 1.0
  uniquePlacements: 0
  expand: false
```

## RECTANGLE

An axis-independent box defined by `width` and `height` (not radius), with optional rotation. It has **no** `radius`, `centerRadius`, `weight`, or `expand`.

| Key | Default | Notes |
|---|---|---|
| `mode` | `ACCUMULATE` | |
| `width` | `256` | Box width (x extent). |
| `height` | `256` | Box height (z extent). |
| `rotation` | `0` | Rotation in degrees, around (`centerX`, `centerZ`). |
| `centerX` / `centerZ` | `0` / `0` | |
| `uniquePlacements` | `0` | |

```yaml
shape:
  name: "RECTANGLE"
  mode: "ACCUMULATE"
  width: 512
  height: 256
  rotation: 0
  centerX: 0
  centerZ: 0
  uniquePlacements: 0
```

## CIRCLE_NORMAL and SQUARE_NORMAL

The same disc / square as `CIRCLE` / `SQUARE`, but selections follow a gaussian (normal) distribution instead of a uniform one. They replace `weight` with `mean` and `deviation`, and default `mode` to `REROLL`.

| Key | Default | Notes |
|---|---|---|
| `mode` | `REROLL` | |
| `radius` | `256` | |
| `centerRadius` | `64` | |
| `centerX` / `centerZ` | `0` / `0` | |
| `mean` | `0.5` | Center of the distribution as a fraction from `0.0` (center) to `1.0` (outer edge). |
| `deviation` | `1.0` | Standard deviation - how tightly selections cluster around `mean`. |
| `uniquePlacements` | `0` | |
| `expand` | `false` | |

```yaml
shape:
  name: "CIRCLE_NORMAL"
  mode: "REROLL"
  radius: 256
  centerRadius: 64
  centerX: 0
  centerZ: 0
  mean: 0.5
  deviation: 1.0
  uniquePlacements: 0
  expand: false
```

`SQUARE_NORMAL` takes the identical keys; only the bounding shape differs.

## POLYGON

`POLYGON` lets you draw an arbitrary closed boundary instead of a circle or square. A triangle is just a 3-vertex polygon and a diamond is a rotated square, so both - and any other straight-edged region - are expressed directly through the vertex list, with no dedicated shape type. The bounded spiral selector fills the polygon the same way it fills the built-in shapes.

Set the region's `shape.name` to `POLYGON` and supply a `vertices` list. The vertex format is Chunky-compatible: you can paste the same `[[x,z],[x,z],...]` list you would use with `/chunky shape polygon`.

| Key | Default | Notes |
|---|---|---|
| `mode` | `ACCUMULATE` | |
| `vertices` | (required) | At least 3 `[x, z]` vertices in traversal order; the polygon is implicitly closed. |
| `centerX` / `centerZ` | centroid of bounding box | Center used for the `weight` bias. |
| `weight` | `1.0` | `>1.0` biases toward the outer edge of the bounding box, `<1.0` toward the center. |
| `uniquePlacements` | `0` | |

```yaml
shape:
  name: "POLYGON"
  mode: "ACCUMULATE"
  # At least 3 [x, z] vertices, in traversal order. The polygon is implicitly
  # closed (last vertex back to the first).
  vertices:
    - [ -512,  -512 ]
    - [  512,  -512 ]
    - [    0,   512 ]
  # Optional. Defaults to the centroid of the polygon's bounding box when unset.
  centerX: 0
  centerZ: 0
  # >1.0 biases selections toward the outer edge of the bounding box, <1.0 toward the center.
  weight: 1.0
  uniquePlacements: 0
```

Notes:

* **At least 3 vertices** are required. Self-intersecting vertex lists are rejected at config load; concave polygons are accepted.
* **`expand` does not apply.** A polygon's boundary is admin-authored, so it never grows to compensate for bad locations - any `expand` value in the data is forced to `false`.
* **`radius` / `centerRadius` do not apply.** The bounding box is derived from the vertices at load time. `centerX` / `centerZ` (center bias), `weight`, `mode`, and `uniquePlacements` work as on the other memory shapes.
