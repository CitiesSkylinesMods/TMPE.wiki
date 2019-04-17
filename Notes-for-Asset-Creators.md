## CSL Modding Info

A great source of information for asset creators: https://cslmodding.info/

## Vehicle capacities

Do not make vehicles with stupidly large capacities. They should be in the same 'ball park' as [[Vanilla capacities]].

For example, say you have a hearse with a capacity of 10 (vanilla) and there are 100 dead people: The AI will send out 10 hearses, and each will visit 10 buildings. Now, imagine a hearse with capacity 100: The game sends out 1 hearse, and it has to visit 100 buildings.

Excessively large capacities on public transport vehicles can cause them to get "stuck" in the boarding phase. This also happens in base game, but seems to be exacerbated by mods such as IPT2, TLM and potentially also TM:PE.

## Flashing Vehicle LODs

This is a common problem with vehicle assets, and people often ask if it's TM:PE that's causing the problem.

It's not.

See: [[Vehicle LODs are flashing]]

## Vehicles driving over medians

We are investigating this issue.

In the vanilla game, the ```NetInfo.m_CanCrossLanes``` setting should determine whether a vehicle can cross oncoming traffic, but it [doesn't seem to work](https://github.com/VictorPhilipp/Cities-Skylines-Traffic-Manager-President-Edition/issues/196) - either in the vanilla game or TM:PE.

Currently the only solution is to use TMPE lane routing (lane arrows or connectors) to prevent vehicles crossing the median ([example road description](https://steamcommunity.com/sharedfiles/filedetails/?id=1327917624)).

If you know how to solve this issue, ideally in a way that works in unmodded games, please let us know!

## Roads with inverted lane directions

It's possible to create roads with inverted lane directions, however these can pose a challenge to pathfinding and some of the advanced features of TM:PE.

If you're creating such roads, let us know if you run in to problems.