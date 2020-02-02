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

A flat node connected to only one segment:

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

### Segment nodes

Segment nodes seamlessly connect two segments together, with no visible break in the road.

![Seamless node](https://imgur.com/dLPpayd.png)

Roads:

* Vehicles can change lanes at these nodes
* By default, they can change in to any lane going in the same direction
* Use the [[Lane Arrows]] or [[Lane Connector]] tool to modify this behaviour
* todo: check if pedestrians can cross

Tracks:

* Tracked vehicles must go straight-ahead at these nodes

### Bend nodes

When two segments join at sharp angles, they can form either a junction node (see later) or a bend node. The choice is pre-defined by the particular road or track asset being constructed.

![Bend node](https://imgur.com/s9eXb9m.png)

At first glance, a bend node is similar to a seamless node. However, on closer inspection, you will see that the node is replaced by a virtual segment of the road or track (rather than a seamless transition between the two original segments):

* To accommodate the virtual segment, the two real segments are shortened slightly to make room
* The virtual segment is not selectable (as it's just a node pretending to be a segment)
* The style of the virtual segment is based on the display order of roads in the roads menu

Roads:

* Bend nodes are treated much like seamless nodes
* Some [[Junction Restrictions]] can be applied at bend nodes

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