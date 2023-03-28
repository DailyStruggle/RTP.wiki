I took up this project as a challenge to solve a single problem with random teleportation that often gets brushed over - nondeterministic search time due to duplicate selections and the time each selection takes when loading chunks.

The model I used to solve this problem seemed difficult to work into a pre-existing plugin, so I put together my own plugin with some programming know-how. I wanted to represent that plugin as a foundation for random teleportation, so I chose a simple name, `RTP`.

The other plugins that I consider rivals are mainly BetterRTP and JakesRTP.

BetterRTP because I'm envious of its popularity despite its lack of novelty, and it has some level of documentation.
JakesRTP because of its flexible configuration system, location caching, and interesting selection models.

### Selection
The selection mechanisms for each of these encapsulates easy mathematical models for selection followed almost immediately by chunk loading and placement testing.

BetterRTP uses a basic width/height geometric calculation, sometimes splitting up a shape to avoid rejection sampling before chunk loading.
JakesRTP offers more flexible configuration and adds gaussian distributions to the x-z coordinate selection via `Random.nextGaussian()` calls, using rejection sampling to exclude selections outside the selected range

RTP uses more complex mathematical concepts to map and recall bad selections in a 2D plane, which helps prevent duplicate selections and reduces chunk loading as region usage increases.

RTP also approximates both exponential distributions and gaussian distributions.

### Background Processing and memory
BetterRTP currently (as of early 2023) has some difficulty with an attempted queue system. It also has quite a few extraneous time costs between command and teleportation, which I personally notice often. The dev seems to prefer file interactions to memory allocation, but I prefer the opposite. This is reflected by some differences in timings and memory usage.

Like JakesRTP, I've added a location cache system to RTP, which operates at a configurable rate defined in performance.yml and capped per-region.

Unlike JakesRTP, selected chunks are forceloaded until used in order to achieve millisecond response times on commands. The cost of 10-100 extra chunks is equivalent to less than 1 online player, so I consider the cost acceptable.

To resolve the possibility of changes to the chunk between selection and usage, a second safety check runs when the location is picked up from the cache.

RTP also adds player queues, operating at cache rate, to prevent overlapping selection tasks by default. That means that `/rtp` cannot easily be used to ddos the server via chunk loading.