## CSL Modding Info

A great source of information for asset creators: https://cslmodding.info/

The guidance below, mostly about vehicles and roads, is general-purpose; it also applies to unmodded vanilla game.

## Vehicle capacities

Do not make vehicles with stupidly large capacities. They should be in the same 'ball park' as [[Vanilla capacities]].

For example, say you have a hearse with a capacity of 10 (vanilla) and there are 100 dead people: The AI will send out 10 hearses, and each will visit 10 buildings. Now, imagine a hearse with capacity 100: The game sends out 1 hearse, and it has to visit 100 buildings.

Excessively large capacities on public transport vehicles can cause them to get "stuck" in the boarding phase. This also happens in base game, but seems to be exacerbated by mods such as IPT2, TLM and potentially also TM:PE.

## Vehicle speeds

Likewise, don't make crazy fast vehicles as it can confuse the AIs. Try and keep their speeds similar to their vanilla vehicle counterparts.

Boats in particular are very fussy about their speeds. For example, we identified a broken fishing boat (cargo ship) asset which was breaking vehicle spawning. It's speed was much too fast which, unexpectedly, causes it to stall and block shipping lanes. As an additional side effect, it was also somehow hogging the full vehicle limit of the city, even on small cities, which in turn prevented other vehicles from spawning.

## Flashing Vehicle LODs

This is a common problem with vehicle assets, and people often ask if it's TM:PE that's causing the problem.

It's not. See: [[Vehicle LODs are flashing]]

## Vehicles driving over road medians

It was assumed that the ```NetInfo.m_CanCrossLanes``` setting was something to do with vehicles and road medians, however [this does not appear to be the case](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/192). That property seems to be more about small roads (no medians) and determines whether vehicles can cross oncoming traffic to reach a destination (eg. a parking space) on the other side of the road.

Currently the only known way to prevent vehicles crossing medians is to use TM:PE lane arrows or lane connector tools to force vehicles to stay in lane at junctions, and relay this information to end-users via screenshots depicting what it should look like ([example 1](https://steamcommunity.com/sharedfiles/filedetails/?id=1327917624), [example 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1718180429)).

We are attempting to implement something in TM:PE that will do this automatically; see: [PR #243](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/pull/243)

If you know a better way to solve this issue, ideally in a way that works in unmodded games, please let us know!

## Roads with inverted lane directions

It's possible to create roads with inverted lane directions, however these can pose a challenge to pathfinding and some of the advanced features of TM:PE.

If you're creating such roads, let us know if you run in to problems.