> UNDER CONSTRUCTION

This guide covers **passenger, sightseeing tour, and evacuation bus** services in your city, and looks at how to optimise them using a mixture of TM:PE, vanilla game and DLC features.

## Overview

Busses are an important component of any public transport system becuase they are extremely flexible, both in terms of capacity and routing.

## Bus types

In Cities: Skylines, there are three main types of bus:

* Passenger bus - used by cims and tourists to travel around the city
    * A biofuel bus is just a normal bus that's quieter and more efficient
    * The "School bus" is just a normal passenger bus with a distinctive design
* Sightseeing bus - used by tourists to travel to city attractions (requires Park Life DLC)
* Evacuation bus - used by cims and tourists to travel to emergency shelters (requires Natural Diasters DLC)

All busses share some common features:

* They spawn from a depot and then travel to their bus route
* They visit each stop on the route in turn, and keep doing that until the end of their shift
* Then they return to their depot and despawn

## Depots

Depots are special buildings which spawn busses. There are three main types, corresponding to the three types of bus:

* Normal and biofuel depots spawn passenger busses
    * The biofuel depot is just a normal depot that's quieter and more efficient
* Sightseeing depots spawn sightseeing busses
* Emergency shelters spawn evacuation busses

Busses will always spawn from the depot nearest the first stop on their route. As depots can service multiple bus routes, and each route can have multiple busses on it, there is a risk of "bus jams" if multiple busses are spawning (or returning) at the same time. There are several ways to overcome such issues:

* Simple: Build more depots so that differnet routes will use different depot
* Intermediate: Use mods like [Customize It Extended](https://steamcommunity.com/sharedfiles/filedetails/?id=1806759255) to limit the number of vehicles the depot can spawn, forcing routes to get busses from multiple depots
* Advanced: Use [IPT](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [TLM](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod (only one, not both) to specify which depot each route should use

## Routes

Busses loop around a predefined bus route consisting of two or more bus stops, visiting each stop in turn.

The route is defined by the order in which you define stops on that route. Between each stop the pathfinder finds the best route to the next stop.

Bus routes will generally prefer to use road-defined bus lanes over normal lanes, but will somtimes still use normal lanes if they provide a faster route. To fix that, you can use the [[Vehicle Restrictions]] tool to 'ban' busses from the normal lanes; it doesn't acutally ban them, it just imposes a pathfinder penalty and as such can encourage them to stay on a bus lane. Also, using the [[Vehicle Restricions]] tool, you can effectively turn any normal lane in to a bus lane by banning cars and trucks.


## Route settings

Routes have several settings, including:

* Line colour
    * Most bus vehicles will change colour to match the line colour
* Type of bus
    * The model of bus to use; only one can be chosen per route
    * Use [IPT](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [TLM](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod (only one, not both) for more flexibility
* Number of busses
    * Based on a combination of line budget and also day/night budget (as set on main Budget panel)
    * Use [IPT](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [TLM](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod (only one, not both) for more flexibility
* Day vs. Night
    * A route can operate during day, night or both.

To customise a route, either go in to **Info Views > Transport Routes** and click the magnifying glass on the bus row, or click any bus on the road and choose **Line Details** from it's info panel. Note that on the line details screen, you can click individual stops to see more information about them and even rename them.

If cims are left waiting at a bus stop for too long, the bus route will become less popular and they'll start looking for other ways to travel around the city. To solve that, just add more busses to the route.

## Bus lanes

Bus lanes allow busses (and often taxis, emergency and service vehicles) to avoid getting stuck in traffic jams. The vanilla game has several bus roads, and there are huge numbers of additional roads in the Steam Workshop.

You will often find cars and trucks using bus lanes, particularly near junctions where they might use them as a turning lane; this can disrupt your bus services. To fix that, you can **Ban private cars and trucks on bus lanes** in [[Policies]] settings.

## Optimising routes

Busses, like all traffic, will follow your road rules and customisations. However, this can lead to cumbersome routes if they are unable to make the required lane changes to directly approach their next stop; they might need to drive round the block to reach it.

> ![Cumbersome bus route](https://i.imgur.com/3Boqd3y.png)
> Busses going from A to B have to take detours because there is no lane changing point between A and the following junction. Since they are not allowed to ignore lane arrows, they have to approach B via a more complex, inconvient path.

To fix that, enable **Busses may ignore lane arrows** in [[Policies]] settings. This allows busses to ignore lane arrows at junctions so they have more freedom to change lanes.

If they still can't perform enough lane changes, you'll have to add more nodes; each node provides additional lane changes opportunities:

* Add a junction by connecting a road to an existing road; this creates a junction node. Then delete the newly added road; the junction node turns in to a normal node.
* Alternatively, and more easily, install [Elektrix's Road Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1645781000) mod which includes a tool for adding nodes.
* For more information on nodes, see: [[Nodes, Segments, Lanes]]


## Customise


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