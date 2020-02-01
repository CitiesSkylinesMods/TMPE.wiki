> This is a work in progress

## Overview

> todo: brief summary of segments, lanes (incoming, outgoing), nodes

## Segments

Segments are pieces of road or track. Each segment has a node at both ends, and may curve and/or elevate between those two nodes.

![Segment with node either end](https://imgur.com/gXKfyae.png)

Depending on the road or track asset used, there will be several styles of segment available:

* **Ground** (G) - segment follows or flattens the terrain
* **Elevated** (E) - small raised section or short bridge
* **Bridge** (B) - robust bridge, can span long distances
* **Slope** (S) - transition between ground and tunnel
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

A node is a point on a route connected to one or more segments.

### Ghost nodes

Nodes should always be connected to at least one segment. However, due to issues with some mods (usually anarchy mods), it's possible to get nodes that aren't connected to anything. These are known as "orphan nodes" or "ghost nodes".

![Ghost node](https://imgur.com/1KcJ8Vo.png)

Ghost nodes are problematic because most mods don't expect them to exist, so they'll crash the game (or spam annoying `Array index` erors) if they encounter one.

Use [Broken Nodes Detector](https://steamcommunity.com/sharedfiles/filedetails/?id=1777173984) mod to find and automatically remove ghost nodes.

### Terminal nodes

A node connected to only one segment:

![Terminal node](https://i.imgur.com/PqesVmW.png)

Roads:

* Roads between a terminal node and a junction are referred to as 'dead-ends' or 'cul-de-sacs'
* When cars reach the dead-end, they will perform a u-turn
* Cars can choose any outgoing lane at the u-turn, regardless of the lane they entered from
* Pedestrians can cross the road at terminal nodes

Tracks:

* Trains cannot currently navigate tracks between a junction (or station) and a dead-end
* Any train on a dead-end track will eventually despawn
* This also applies to monorail, tram, and metro

### Segment/Seamless nodes

The game splits long lengths of road or track in to multiple segments, where each segment is connected to the next one by a node:

> todo: image

These segment nodes allow traffic to change lane, and for roads determine where zone block breaks can occur. They also reduce the likelihood of terrain tearing issues if the road/track is on uneven terrain.

Roads:

* Vehicles can change lanes at these nodes
* By default, they can change in to any lane going in the same direction
* Use the [[Lane Arrows]] or [[Lane Connector]] tool to modify this behaviour
* todo: check if pedestrians can cross

Tracks:

* Tracked vehicles must go straight-ahead at these nodes

### Bend nodes

These are nodes on a sharp bend.

> todo: image, also work out what angle determines a sharp bend (likely prefab-specific?)

Roads:

* todo: check lane change situation (and determine if current defaults are suitable or not)
* Pedestrians can cross at these nodes by default
    * See [[Pedestrian Crossings]] for more details

Tracks:

* todo

### Asymetric nodes

These occur where an asymmetric road changes direction:

> todo: image

Roads:

* Vehicles in the lane that ends must merge in to the remaining lane(s)
* Vehicles going in the other direction may choose to move in to the extra lane.
* Pedestrian crossings are disabled by default, but can be enabled
* U-turns are disabled by default, but can be enabled (maybe a bug?)

### Transition nodes

These occur when one type of road transitions to a different type of road. Generally, if there are different number of lanes, or the other road is different size or elevation, it will result in a transition node:

> todo: image

Transition nodes are _usually_ easy to spot due to the presence of a pedestrian crossing. However, some roads won't display the striped lines (it depends on the road being used).

* Pedestrians can cross at these nodes by default
* Vehicles can change lanes at these roads by default
* U-turns are disabled by default, unless one of the segments is 1-way

### Junction nodes

Junction nodes occur at the confluence of three or more segments of road or track (not both):

> todo: image

Roads:

* todo

Tracks:

* todo

### Level crossing nodes

Level crossing nodes are similar to junction nodes, however they only occur at ground level and must include both road and track segments:

> todo: image

Level crossings get a special traffic light that is combined with a barrier. Only one type of traffic can flow at a time, either the road vehicles or the tracked vehicles. When tracked vehicles are given right of way, the barriers close and road traffic must stop.

## See also

* [[Lane changes]]
* [[Pedestrian Crossings]]
* [[U-turns]]