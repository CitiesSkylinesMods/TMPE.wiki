> Verified: February 2020

Use these techniques to make bus routing more flexible.

## Overview

Busses, like all traffic, will follow your road rules and customisations. However, this can lead to cumbersome routes if they are unable to make the required lane changes to directly approach their next stop; they might need to drive round the block to reach it.

> ![Cumbersome bus route](https://i.imgur.com/3Boqd3y.png)
> Busses going from A to B have to take detours because there is no lane changing point between A and the following junction. Since they are not allowed to ignore lane arrows, they have to approach B via a more complex, inconvient path.

## Customise

Enable **Busses may ignore lane arrows** in [[Policies]] settings. This gives normal busses more lane changing opportunities at junctions (where three or more roads meet) and transitions (where two different types of road meet).

> Tip: For evacuation busses, see: [[Evacuation Bus Rules]]

If busses are still having to drive around the block, you'll have to provide more lane changing opportunities by adding more nodes:

* Add a junction by connecting a road to an existing road; this creates a junction node. Then delete the newly added road; the junction node turns in to a normal node.
* Alternatively, and more easily, install [Elektrix's Road Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1645781000) mod which includes a tool for adding nodes.
* For more information on nodes, see: [[Nodes, Segments, Lanes]]

Each node provides additional lane changing opportunities for your busses.

## FAQ

**Does this affect frame rate or cause lag?**
> No. In fact, facilitating shorter routes will _reduce_ CPU workload and make bus routes more effective (less wait time) which in turn will encourage more cims to use the bus route.

**Will they ignore [[Lane Connector]] customisations?**
> No. If you use lane connectors, busses must always adhere to those regardless of policy settings.

**Are there any side effects?**
> If you add more nodes, that can alter nearby RICO zoning and might cause some growable buildings to despawn.

## See Also

[[Settings]]:

* [[Policies]] - set policies for busses and junctions

[[Toolbar]]:

* [[Vehicle Restrictions]]
* [[Lane Arrows]]
* [[Lane Connector]]
* [[Junction Restrictions]] - enable lane changes at junctions

Advanced:

* [[Bus Lane Restrictions]] - prevent trucks and cars from using bus lanes
* [[Evacuation Bus Rules]]
* [[Vehicle Restriction Aggression]]
* [[Nodes, Segments, Lanes]]

[[Troubleshooting]]:

* [[Busses are using weird routes]]
* [[Cims not using public transport]]