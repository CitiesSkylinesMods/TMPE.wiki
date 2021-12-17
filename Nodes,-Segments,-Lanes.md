> Under construction

## Overview

In Cities: Skylines, vehicles and cims travel along routes (roads, tracks, etc.) which have been placed on the map:

* Routes consist of one or more **Segments**
* Segments contain one or more **Lanes**
* Segments are joined togehter by **Nodes**

This article explains some of the nuances and terminology relating to them.

## Segments

Each route consists of one or more segments, joined by nodes. Each segment has a node at both ends, even if not joined to other segments, and may curve and/or elevate between those two nodes.

> Mods such as [Node Controller](https://steamcommunity.com/sharedfiles/filedetails/?id=2085403475) and [Node Controller Renewal](https://steamcommunity.com/sharedfiles/filedetails/?id=2472062376) also allow the ends of segments to be _twisted_ and _stretched_.

![Segment with node either end](https://imgur.com/gXKfyae.png)

Depending on the asset, there will be several segment styles ("elevations" / "prefabs") available:

* **Ground** (G) - segment follows or flattens the terrain
* **Elevated** (E) - small raised section or short bridge
* **Bridge** (B) - robust bridge, can span long distances
* **Slope** (S) - transition between tunnel and other elevations (ie. it's the tunnel entrance)
* **Tunnel** (T) - fully underground

> Tip: For great looking bridges, try this sequence of segments: GEBEG (depends on the particular road as to how well it works)

## Lanes

Segments contain one or more lanes, on which vehicles can travel.

![Lanes](https://imgur.com/b3c9bC9.png)

There are three configurations for lanes:

* **One-way** - all lanes travel in one direction
* **Two-way** - equal number of lanes in each direction
* **Asymmetric** - different number of lanes in each direction

## Nodes

A node is a point on a route between one or more segments.

### Ghost nodes

Nodes should always be connected to at least one segment. However, due to issues with some mods (usually outdated anarchy mods), it's possible to get nodes that aren't connected to anything. These are known as "orphan nodes" or "ghost nodes".

![Ghost node](https://imgur.com/1KcJ8Vo.png)

Ghost nodes are problematic because mods assume there will always be a segment attached; this can cause crashes or annoying `Array index` errors. Use [Broken Nodes Detector](https://steamcommunity.com/sharedfiles/filedetails/?id=1777173984) mod to remove ghost nodes.

### Terminal nodes

A flat end-node connected to only one segment:

![Terminal node](https://i.imgur.com/PqesVmW.png)

Routes which end in a terminal node are called '[dead-ends](https://en.wikipedia.org/wiki/Dead_end_(street))' or 'cul-de-sacs'.

Roads:

* [[U-Turns]] can always be performed on terminal nodes
* Pedestrians can cross the road at terminal nodes

Tracks:

* Trains can't use dead-end tracks
* Any train on a dead-end track will ultimately despawn
* This also applies to monorail, tram, trolleybus, and metro

> You could use "empty" or "blank" station assets, which contain a station but no building, to give appearance of tracked vehicles using dead-end tracks.

### Middle / Segment nodes

Middle nodes (sometimes called "Segment nodes") seamlessly connect two segments together, with no visible break in the road.

![Seamless node](https://imgur.com/dLPpayd.png)

Roads:

* Vehicles can [[Change Lanes]] at these nodes
    * [[Lane Connectors]] can control which lanes
* Pedestrians can easily join nearby paths from these nodes

Tracks:

* Tracked vehicles must go straight-ahead at these nodes

### Bend nodes

When two segments join at sharp angles, they sometimes create a **bend node** (depends on settings of the road asset).

![Bend node](https://imgur.com/s9eXb9m.png)

At first glance, a **bend node** is similar to a **middle node**. However, on closer inspection, you will see that the node is visually replaced by a _virtual segment_ of the road or track:

* To accommodate the virtual segment, the two real segments are shortened slightly to make room
* The virtual segment is not selectable (as it's just a node pretending to be a segment)
* The virtual segment is flat, and it copies the style of one of the adjacent segments

Roads:

* Bend nodes behave like middle nodes
* However, they allow (unmarked) pedestrian crossings

Tracks:

* AVOID!!
* Bend nodes are likely to break the vehicle AIs

### Transition nodes

These occur when one type of road transitions to a different type of road. Generally, if there are different number of lanes, or the other road is different size or elevation, it will result in a transition node:

> todo: image

Transition nodes are _usually_ easy to spot due to the presence of a pedestrian crossing. However, some roads won't display the striped lines (it depends on the road being used).

Roads:

* Pedestrians can cross at these nodes by default
* Vehicles can change lanes at these roads by default
* U-turns are disabled by default, unless one of the segments is 1-way

Transitions:

* Tracked transition nodes behave just like seamless nodes

### Asymetric nodes

Asymetric nodes occure where asymmetric roads change direction (basically a stylised middle node):

> todo: image

Roads:

* Vehicles in the lane that ends must merge in to the remaining lane(s)
* Vehicles going in the other direction may choose to move in to the extra lane.
* Pedestrian crossings are disabled by default, but can be enabled
* U-turns are disabled by default, but can be enabled (maybe a bug?)

Tracks:

* Currently there are no asymmetric tracks available

### Junction nodes

Junction nodes occur at the confluence of three or more segments of road or track (not both):

> todo: image

Roads:

* Vehicles entering the junction can leave by any outgoing lane
    * Except those on the road it entered from (unless [[U-turns]] are enabled)
* Pedestrians can cross each road at the junction
    * Customise with [[Junction Restrictions]]
* Traffic Lights and Stop Signs can be used for additional control

Tracks:

* todo

### Level crossing nodes

Level crossing nodes are similar to junction nodes, however they only occur at ground level and must include both road and track segments:

> todo: image

Level crossings get a special traffic light that is combined with a barrier. Only one type of traffic can flow at a time, either the road vehicles or the tracked vehicles. When tracked vehicles are given right of way, the barriers close and road traffic must stop.

### Nodeless junctions

These are special junctions which are only available with Steam Workshop assets. Their primary benefit is that they don't try and distort (stretch, blend, etc) segments connected to the junction; it's as if the junction is a seamless node. That opens up lots of possibilities for determined asset creators and users alike.

The [RWY](https://steamcommunity.com/sharedfiles/filedetails/?id=1569088356) project uses nodeless tracks to achieve much nicer-looking junctions (top is normal junction, bottom is nodeless):

![Nodeless train tracks](https://imgur.com/QiattUe.png)

The [LRT](https://steamcommunity.com/workshop/filedetails/?id=1560202570) project includes a sinking tram track, achieved by having two roads (an avenue road and a tram road) on top of each other:

![Nodeless tram tracks](https://imgur.com/ybiEesx.png)

The [CSUR](https://steamcommunity.com/workshop/filedetails/?id=1959216109) project offers pick-and-mix road nodeless networks to achieve extremely flexible urban roads:

[![Nodeless CSUR roads](http://img.youtube.com/vi/C_QHwUnh430/0.jpg)](http://www.youtube.com/watch?v=C_QHwUnh430 "Watch on Youtube")

## See also

* [[Lane changes]]
* [[Pedestrian Crossings]]
* [[U-turns]]