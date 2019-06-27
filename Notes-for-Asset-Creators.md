> Article verified: June 2019

## CSL Modding Info

A great source of information for asset creators: https://cslmodding.info/

The guidance below, mostly about vehicles and roads, is general-purpose; it also applies to unmodded vanilla game.

## Vehicle capacities

Do not make vehicles with stupidly large capacities. They should be in the same 'ball park' as [[Vanilla capacities]].

For example, say you have a hearse with a capacity of 10 (vanilla) and there are 100 dead people: The AI will send out 10 hearses, and each will visit 10 buildings. Now, imagine a hearse with capacity 100: The game sends out 1 hearse, and it has to visit 100 buildings.

Excessively large capacities on public transport vehicles can cause them to get "stuck" in the boarding phase. This also happens in base game, but seems to be exacerbated by mods such as IPT2, TLM and potentially also TM:PE.

## Vehicle speeds

Don't make crazy fast or slow vehicles as it can confuse the AIs. Try and keep their speeds similar to their vanilla vehicle counterparts.

Boats in particular are very fussy:

* Boats that are too fast might clog shipping lanes, which in turn can somehow use up the vehicle limit and prevent other vehicles spawning (see: [Issue #317](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/317))
* Also, if too fast, the boat can struggle to make turns as it keeps 'overshooting' where it's trying to get to; it can end up going round in circles!
* If a boat is too slow, it can struggle against strong water currents (the grey arrows you see in water info view).

## Flashing Vehicle LODs

This is a common problem with vehicle assets, and people often ask if it's TM:PE that's causing the problem.

It's not. See: [[Vehicle LODs are flashing]]

Make sure your [**Illumination** (```_i```) and/or **Color** (```_c```) maps](https://cslmodding.info/asset/vehicle/) include indicators, brake lights, etc.

## Vehicles driving over road medians

It was assumed that the ```NetInfo.m_CanCrossLanes``` setting was something to do with vehicles and road medians, however [this does not appear to be the case](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/192). That property seems to be more about small roads (no medians) and determines whether vehicles can cross oncoming traffic to reach a destination (eg. a parking space) on the other side of the road.

Currently the only known way to prevent vehicles crossing medians is to use TM:PE lane arrows or lane connector tools to force vehicles to stay in lane at junctions, and relay this information to end-users via screenshots depicting what it should look like ([example 1](https://steamcommunity.com/sharedfiles/filedetails/?id=1327917624), [example 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1718180429)).

We are attempting to implement something in TM:PE that will do this automatically; see: [PR #243](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/pull/243)

If you know a better way to solve this issue, ideally in a way that works in unmodded games, please let us know!

## Roads with inverted lane directions

It's possible to create roads with inverted lane directions, however these can pose a challenge to pathfinding and some of the advanced features of TM:PE.

If you're creating such roads, let us know if you run in to problems.