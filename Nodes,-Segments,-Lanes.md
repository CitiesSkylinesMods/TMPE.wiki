> This is a work in progress

## Overview

> todo: brief summary of segments, lanes (incoming, outgoing), nodes

## Nodes

A node is a point on a route connected to one or more segments.

### Orphan nodes

Nodes should always be connected to at least one segment. However, due to issues with some mods (usually anarchy mods), it's possible to get nodes that aren't connected to anything. These are known as "orphan nodes".

Orphan nodes can cause problems with the game.

> todo: create troubleshooting guide showing how to detect and/or remove orphan nodes

### Terminal nodes

A node connected to only one segment:

> todo: image

Roads:

* Roads between a terminal node and a junction are referred to as 'dead-ends' or 'cul-de-sacs'
* When cars reach the dead-end, they will perform a u-turn
* They can choose any outgoing lane at the u-turn, regardless of the lane they entered from

Tracks:

* Trains cannot currently navigate tracks between a junction (or station) and a dead-end
* Any train on a dead-end track will eventually despawn
* This also applies to monorail, tram, and metro

### Seamless nodes

The game splits long lengths of road or track in to multiple segments, where each segment is connected to the next one by a node:

> todo: image

> Note: It's possible for mods to create long stretches of road or track that don't get split in to segments, however this can cause problems. For example, a long stretch of road that's not split in to segments might have zoning issues.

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