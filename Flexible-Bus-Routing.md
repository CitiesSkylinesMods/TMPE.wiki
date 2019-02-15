Use these techniques to make bus routing more flexible.

# Overview

Busses, like all traffic, will follow your road rules and customisations.

However, unlike most other road traffic, busses have to keep making stops at the edge (or middle, if using custom road assets) of the road.

This can lead to unusual situations where they have to drive around the block to do sufficient lane changes to reach a stop, like this:

(todo: image)

# Customise

First, if you use bus lane roads, enable **Ban private cars and trucks on bus lanes** in [[Policies and Restrictions]] settings to reduce traffic density and congestion on those lanes.

Next, if your busses are taking weird routes, enable **Busses may ignore lane arrows*** in [[Policies and Restrictions]] settings. This gives normal busses more lane changing opportunities at junctions (where three or more roads meet) and transitions (where two different types of road meet).

If you want the same for emergency evacuation busses, enable **Evacuation busses may ignore traffic rules** in [[Policies and Restrictions]] settings.

If busses are still having to drive around the block, you'll have to add more nodes (where two segments of the same type of road meet):

* Add a junction by connecting a road to an existing road; this creates a junction node. Then delete the newly added road; the junction node turns in to a normal node.
* Alternatively, and more easily, install [Elektrix's Road Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1645781000) mod, which includes a tool for adding nodes.

Each node provides additional lane changing opportunities for your busses.

# FAQ

**Does this affect frame rate or cause lag?**
> No.

**Are there any other side effects?**
> Adding nodes can alter nearby RICO zoning and might cause some growable buildings to despawn.

# Also

[[Tools]]:

* [[Vehicle Restrictions]]
* [[Lane Arrows]]
* [[Lane Connector]]
* [[Junction Restrictions]]

[[Advanced]]:

* [[Bus Lane Restrictions]]
* [[Vehicle Restriction Aggression]]

[[Troubleshooting]]:

* [[Busses are using weird routes]]
* [[Cims not using public transport]]