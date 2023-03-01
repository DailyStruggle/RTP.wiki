RTP regions select shapes based on their names in code, provided by [Shape.name](https://github.com/DailyStruggle/RTP/blob/V2/src/main/java/io/github/dailystruggle/rtp/common/selection/region/selectors/shapes/Shape.java#L14). Shapes can be added at runtime, such as with [chunky shapes](https://github.com/DailyStruggle/RTP/blob/V2/src/main/java/io/github/dailystruggle/rtp/common/tools/ChunkyRTPShape.java)

Each shape operates with its own parameters, e.g. a circle uses a radius but a rectangle uses width and height. Shape configuration in region files will update with each shape change to show each shape's configuration. Most users will not need to know each shape's configuration keys ahead of time, only the name of the shape desired.

There is a subclass of shape that I call a "memory shape" in code, which can contain and reference lookup tables built from prior selections. I use it for all shapes provided by RTP but custom shapes may or may not behave in the same ways.

RTP provides a few common shapes to work with:
* CIRCLE
* SQUARE
* CIRCLE_NORMAL (gaussian distribution in a circle)
* SQUARE_NORMAL (gaussian distribution in a square)
* RECTANGLE

Chunky also uses a shape system. If chunky is installed, RTP will construct additional shapes using Chunky's shape names and location verification within a rectangle (rejection sampling with memory).