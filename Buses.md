> Article Verified: February 2020

This guide covers **passenger, sightseeing tour, and evacuation bus** services in your city, and looks at how to optimise them using a mixture of TM:PE, vanilla game and DLC features.

## Overview

Busses are an important component of any public transport system becuase they are extremely flexible, both in terms of capacity and routing.

In Cities: Skylines, there are three main types of bus:

* **Passenger bus** - used by cims and tourists to travel around the city
    * A biofuel bus is just a normal bus that's quieter and more efficient
    * The "School bus" is just a normal passenger bus with a distinctive design
* **Sightseeing bus** - used by tourists to travel to city attractions (requires Park Life DLC)
* **Evacuation bus** - used by cims and tourists to travel to emergency shelters (requires Natural Diasters DLC)

All busses share some common features:

* They spawn from a depot and then travel to their bus route
* They visit each stop on the route in turn, and keep doing that until the end of their shift
* Then they return to their depot and despawn

## Depots

Depots are special buildings which spawn busses. There are three main types, corresponding to the three types of bus:

* **Bus and biofuel bus depots** spawn passenger busses
    * The biofuel depot is just a normal depot that's quieter and more efficient
* **Sightseeing bus depots** spawn sightseeing busses
* **Emergency shelters** spawn evacuation busses
    * The shelter is treated as the first stop on the evacuation bus route

Busses will always spawn from the depot nearest the first stop on their route.

## Routes

Busses loop around a predefined bus route consisting of two or more bus stops, visiting each stop in turn.

The route is defined by the order in which you define stops on that route. The last stop must always connect back to the first stop, to ensure the route is a loop. Between each stop the pathfinder finds the best route to the next stop. You can drag stops to move them, or right-click to delete them.

Routes have several settings which you can customise:

* **Line color** - Most bus vehicles will change color to match the line color
* **Type of bus** - The model of bus to use; only one can be chosen per route
* **Number of busses** - Determined by number of stops, line budget and day/night budgets
* **Day vs. Night** - A route can operate during daytime, nighttime or both

> Tip: You can use [IPT](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [TLM](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod (only one, not both) if you need more advanced customisation options.

To customise a route:

* Open **Info Views > Transport Routes** and click the magnifying glass on the bus row
* Alternatively, click any bus on the road and choose **Line Details** from it's info panel

Note that on the line details screen, you can click individual stops to see more information about them and even rename them.

## Desirable routes

Differnet types of bus service have different definitions of "desirable route":

* Passenger busses should take cims to and from work and shops, and/or connect to other stations (train, metro, etc.)
    * The [[Public Transport Info View]] shows buildings that are difficult to reach via public transport
    * Click those buildings and open their [[Traffic Routes Info View]] to find out where cims were travelling from/to
* Sightseeing busses should help tourists travel between beauty spots in your city
    * Use the Tourism Info View to find beauty spots
    * Don't forget to link to some stations where tourists enter and leave the city
* Evacuation busses should stop near areas where there will be lots of cims
    * Cims near the shelter will just walk, so no need for stops near the shelter

Tips:

* For passenger busses, it's often advantageous to have two routes along the same path, but going in different directions.
* Encourage cims to use the bus (and other public transport) by creating shortcut pedestrian paths between bus stops and densely populated and/or often visited areas.

## Bus jams

> This issue does not apply to evacuation busses, because thier depot (the emergency shelter) only serves a single route.

Passenger and sightseeing bus depots can service multiple bus routes, and each route can have multiple busses on it, so there is a risk of "bus jams" if multiple busses are spawning (or returning) at the same time; the depot can become jammed with busses.

There are several ways to overcome such issues:

* Use bus lanes to prevent other road vehicles from delaying busses
* Build more depots so that differnet routes will use different depot
* Use mods like [Customize It Extended](https://steamcommunity.com/sharedfiles/filedetails/?id=1806759255) to limit the number of vehicles the depot can spawn, forcing routes to get busses from multiple depots
* Use [IPT](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [TLM](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod (only one, not both) to specify which depot each route should use

## Bus lanes

Bus lanes allow busses (and often taxis, emergency and service vehicles) to avoid getting stuck in traffic jams caused by other road vehicles. The vanilla game has several bus roads, and there are huge numbers of additional roads in the Steam Workshop.

You will sometimes find cars and trucks using bus lanes, particularly near junctions where they might use them as a turning lane; this can disrupt your bus services. To fix that, you can **Ban private cars and trucks on bus lanes** in [[Policies]] settings.

Routes between bus stops will generally prefer road-defined bus lanes over normal lanes, but will somtimes still use normal lanes if they provide a faster route. To fix that:

* Use the [[Vehicle Restrictions]] tool to 'ban' busses from the normal lanes
    * It doesn't actually ban them; it imposes a penalty that makes the lane look less desirable
* Use the [[Speed Limits]] tool; the pathfinder prefers faster lanes more than slower lanes

> Tip: You can use [[Vehicle Restrictions]] to turn any normal lane in to a pseudo bus lane by banning cars and trucks from that lane. Note, however, that the bus routes won't automatically be attracted to pseudo bus lanes like they would with real road-defined bus lanes.

## Lane changes

Busses will often need to change lanes several times to achieve the most direct route to their next stop. If there aren't enough opportunities for them to change lane, they could be forced to take a more complex (and slower) route.

> ![Cumbersome bus route](https://i.imgur.com/3Boqd3y.png)
> The bus travelling from A to B couldn't change lane, so it had to take a detour!

If [[Lane Arrows]] are preventing passenger and sightseeing busses from taking a more direct route, you can enable **Busses may ignore lane arrows** in [[Policies]] settings; it allows those busses to ignore lane arrows at junctions so they have more freedom to change lanes.

For evacuation busses, you can enable **Evacuation busses may ignore traffic rules** in [[Policies]] settings. This causes evacuation busses to behave like [[Reckless Drivers]] that ignore lane arrows, priority signs, speed limits and even traffic lights - they'll do whatever it takes to reach the next stop as quickly as possible, even if there's collapsing buildings and destroyed roads!

You can also provide more places where vehicles can change lanes by adding additional nodes to your road network:

* Add a junction by connecting a road to an existing road; this creates a junction node. Then delete the newly added road; the junction node turns in to a normal node.
* Alternatively, and more easily, install [Elektrix's Road Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1645781000) mod which includes a tool for adding nodes.
* For more information on nodes, see: [[Nodes, Segments, Lanes]]

## Turning points

Sometimes busses need to turn around and travel back in the opposite direction. There's three ways they can do that:

* At a junction that allows U-turns
* Driving round the block or roundabout (going through several junctions)
* At the end of a cul-de-sac (dead-end road)

If a bus finds itself on a long stretch of road that doesn't offer any of those turning points, it would potentially have to travel miles/kilometers until it finds one. So, if you notice your bus driving down a long road just to turn round and come back again, add a bit of extra road that allows it to turn around sooner and cut out that excessive journey.

## Waiting times

If cims are left waiting at a bus stop for too long, the bus route will become less popular and cims will start finding alternative routes (often in their cars). To fix that:

* Optimise your routes using bus lanes and make sure there are enough places to change lanes
* Delete any unnecessary stops along the route - you can use the Line Details screen to see how many cims are using each stop
* Add more busses to the route (increase budgets) to reduce waiting times
* Maybe the route is too crowded - busses with bigger passenger capacity might help?
* The [Real Time](https://steamcommunity.com/sharedfiles/filedetails/?id=1420955187) mod makes cims cancel their journey if the bus takes too long to arrive
* The [Stops & Stations](https://steamcommunity.com/sharedfiles/filedetails/?id=1776052533) mod can be used to discourage cims from using busy stops

Likewise, if the bus just takes too long to get the cim to their destination (for example, due to lack of turning points or big traffic jams), that too will make the route less popular.

## Bus stations, terminals and hubs

If you want to connect two or more bus routes, there's various ways you can achieve that...

The most obvious way is to simply make multiple routes have a bus stop at the exact same place. While the passenger doesn't need to do any walking, it makes it really difficult for you to see which bus they are waiting for - which, in turn, makes it difficult spot stops with long waiting times.

So, you could place several stops close to each other, but not directly on top of each other. This makes it much easier to see what bus cims are waiting for, but it adds some delay to their journeys and can get in the way of roadside parking or cycle lanes.

Alternatively, you could make a custom bus station - several bus-only roads in parallel, maybe with bridges so the cims don't get run over trying to cross the bus roads. This separates out the bus stops from the main road network, and it's great if you like detailing as you can customise it any way you want. However, it also takes up a lot of space!

If you want to shrink a bus station down to a smaller size, you can use bus terminals - buildings that contain several ready-made bus stops. The game has a strong prefernece for these buildings, as it allows cims to change between bus routes with minimal impact on the surrounding traffic.

But what if they want to change from a bus line to some other type of public transport? That's where transport hubs come in - they are similar to a bus terminal, but they include other types of transport too, such as a ferry stop or train stop. Again, the game prefers these hubs because they separate route transfers away from surrounding traffic.

## Other guides

We found these guides useful too:

* [Tips and How-To's: Buses](https://steamcommunity.com/sharedfiles/filedetails/?id=1186534752) (Steam Guide)
* [How to make realistic/good looking bus network](https://steamcommunity.com/sharedfiles/filedetails/?id=1262357386) (Steam Guide)

## FAQ

**Does this affect frame rate or cause lag?**
> No. If you optimise your bus routes (use bus lanes, ensure enough lane changes can be made, etc.) you can acutally _reduce_ CPU load by making pathfinding easier between stops.

**Can busses ignore [[Lane Connectors]]?**
> No. If you use lane connectors, busses must always adhere to those regardless of policy settings.

## Troubleshooting

Having problems? See these troubleshooting guides:

* [[Busses are using weird routes]]
* [[Busses not spawning from depots]]
* [[Cims not using public transport]]
* [[Transport vehicles stuck on boarding]]

> Tip: You can find and remove broken routes and stops with the [Broken Nodes Detector](https://steamcommunity.com/sharedfiles/filedetails/?id=1777173984) mod.

## See Also

[[Settings]]:

* [[Policies]] - set policies for busses and junctions

[[Toolbar]]:

* [[Vehicle Restrictions]]
* [[Lane Arrows]]
* [[Lane Connector]]
* [[Junction Restrictions]] - enable lane changes at junctions

Advanced:

* [[Vehicle Restriction Aggression]]
* [[Nodes, Segments, Lanes]]