This page explains why this plugin was made and various solutions to random selection.

I noticed some problems with other RTP plugins. Most of them are overcooked and aren't uniformly random.

### Method 1
A simplistic approach to picking a spot in a circle is to pick a random radius and a random angle. However, the result ends up looking a little like this: 

![](https://i.imgur.com/xd8eNog.png)
![](https://i.imgur.com/n6Ie5tH.png)

It might look random enough at first glance, but selection seems to tend towards the middle

![](https://i.imgur.com/wSnd0yO.png)

### Method 2
A slightly more nuanced approach ([used in BetterRTP](https://github.com/SuperRonanCraft/BetterRTP/blob/db14e688b9ec1de129db6eef86308e9f915e51a8/src/main/java/me/SuperRonanCraft/BetterRTP/references/worlds/WorldPlayer.java#L166-L177)) is to take a square root of the random result to account for the inverse square law and shift all values out some, getting a result like this:

![](https://i.imgur.com/AyzjXSy.png)
![](https://i.imgur.com/7ORYnXN.png)

Looks great, but I seem to consistently get large untouched areas closer to the center. Even if I triple the number of attempts, it's a rough edge. 

![](https://i.imgur.com/RJ0rzPj.png)

This happens because smaller values get shifted farther from the circle's origin before the circle is stretched into a donut.

### Method 3
However, it's entirely possible and frustratingly simple to create a uniform pattern, using one random location on a space-filling curve.

![](https://i.imgur.com/Ci212ad.png)
![](https://i.imgur.com/gqHujNp.png)

When I take it from 5000 points to 15000 again, the graph is as smooth as a baby's bottom

![](https://i.imgur.com/Lr0nsOm.png)

To ensure that each location has an equal chance of selection and to reduce the number of random calls needed for it, a space-filling curve is currently my best option