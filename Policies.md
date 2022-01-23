> Verified: Janyary 2022 - TM:PE 11.5.2 STABLE / 11.6.1 TEST

[[Settings]]: [[General]] | [[Gameplay]] | **Policies** | [[Overlays]] | [[Maintenance]] | [[Keybinds]]

## Overview

Use these [[settings]] to set transport and road customisation policies in your city.

Most policies can be overriden for individual lanes, junctions and roads using the features of the [[Toolbar]].

## Settings

### At Junctions

#### Busses may ignore lane arrows

* Allow more flexible routing of [[Buses]]

#### Vehicles may enter blocked junctions

* Reduce vehicle hesistation at all junctions
    * See: [[Enter Blocked Junctions]]
* Override any junction with [[Junction Restrictions]] tool

#### Vehicles may do U-turns at junctions

* Allow vehicles to do [[U-Turns]] at all junctions
* Override any junction with [[Junction Restrictions]] tool

#### Vehicles may turn at red traffic lights

> Enable **Turn on Red** option in [[Maintenance]] [[settings]] to use this feature.

* Allow vehicles to [[Turn on Red]] in to a _near-side_ road:
    * Depending on which side traffic drives on, it can turn in that direction
    * Example: If traffic drives on the left, it's a left turn
* Override any junction with [[Junction Restrictions]] tool

#### Also apply to left & right turns between one-way streets

> Enable **Turn on Red** option in [[Maintenance]] [[settings]] to use this feature.

* Allows vehicles to [[Turn on Red]] in to a _far-side_ road:
    * Depending on which side traffic drives on, it can turn in the opposite direction
    * Example: If traffic drives on the left, it's a right turn
    * Only allowed if the destination is a **one-way road**
    * They must stop and wait for clear path before making the turn
* Requires the incoming road to have **Turn on Red** enabled

#### Vehicles going straight on may change lanes at junctions

* Allows vehicles going straight ahead at a junction to make [[Lane Changes]]
* Override any junction with [[Junction Restrictions]] or [[Lane Connectors]] tools

#### Vehicles follow priority rules at junctions with timed traffic lights

* Makes vehicles yield at unprotected turning lights.
* See: [[Priority Signs]] and [[Unprotected Turns]]

#### Automatically add traffic lights if applicable

* If enabled, traffic lights will automatically be added to big junctions
* Override any junction with [[Traffic Lights]] tools

#### Dedicated turning lanes

> We decided not to update existing vehicles when this policy changes as it caused too much lag, so it may take a few minutes before you notice traffic respecting the rule changes.

* If enabled, roads entering junctions will be given dedicated turning lanes, where feasible
    * See: [[Dedicated Turning Lanes]]
* Override any junction with [[Lane Arrows]] or [[Lane Connectors]] tools

### On Roads

#### Vehicle restrictions aggression

* Set the pathfinding penalty incurred by [[Vehicle Restrictions]]
    * Setting it too high can cause problems for traffic routing
* See: [[Vehicle Restriction Aggression]]

#### Ban private cars and trucks on bus lanes

* Prevent cars and trucks from using bus lanes (even at junctions)
    * See: [[Buses]]
* If disabled: Override any bus lanes with [[Vehicle Restrictions]] tool

#### Enable highway-specific lane merging/splitting rules

* Enforce correct merging/splitting rules on all highway roads
    * See: [[Highway Junction Rules]]
* Override any junction with [[Lane Connectors]] tool

#### Heavy vehicles prefer outer lanes on highways

* Encourage large vehicles to use outside lane on highways
    * See: [[Heavy Truck Highway Rules]]

#### At a segment to segment transition, only the smaller segment gets crossings

* Normally **transition nodes** will get two pedestrian crossings, one for each segment
* If enabled, this option removes the crossing from the larger road
* If both roads at the same size neither crossing is removed

### In Case of Emergency

_These settings apply during an evacuation. Fire, ambulance and police vehicles can always ingore traffic rules when responding to emergencies._

#### Evacuation busses may ignore traffic rules

> This option is only shown if you have Natural Disasters DLC.

* Allows evacuation busses to ignore the rules and possibly save more people
* For more information, see: [[Buses]]

### Roundabouts

> These settings affect bulk applicators for [[Roundabout Policies]]. Also, if [[High Priority Roads]] bulk applicators encounter a roundabout, they'll use these settings at that junction.

#### Pedestrians shall not cross to the center of roundabout

* Removes pedestrian crossings that connect to center of roundabout
* Override any junction with [[Junction Restrictions]] tool

#### Pedestrians shall not cross the roads approaching the roundabout

* Removes pedestrian crossings that cross roads entering/leaving the roundabout
* Override any junction with [[Junction Restrictions]] tool

#### Stay in lane inside the roundabout

* Discourage vehicles from changing lanes in the roundabout
* Override any junction/node with [[Lane Connectors]] tool

#### Stay in lane on the roads approaching the roundabout

* Prevent lane changes at nodes close to the roundabout
* Forces traffic to get in correct lane sooner
* Override any junction/node with [[Lane Connectors]] tool

#### Allocate dedicated exit lanes

* Dedicate outer lane of roundabout to traffic leaving at next exit
    * This improves lane utilisation and flow inside the roundabout
* Override any junction/node with [[Lane Connectors]] tool

#### Add priority signs on the roundabout junction

* Vehicles in the roundabout have priority over vehicles entering the roundabout
* Override any junction with [[Priority Signs]] tool

#### Yielding vehicles keep clear of blocked roundabout

> New in TM:PE 11.6.1

* If priority signs are added, traffic entering via **Yield** sign will not be able to enter blocked junctions
* See: [[Enter Blocked Junctions]], [[Priority Signs]]

#### Assign realistic speed limits to roundabouts

> New in TM:PE 11.6.1

* If enabled, the speed limits on roundabouts will be adjusted based on road curvature
    * This is just to make roundabout traffic look more realistic

#### Put parking ban inside roundabouts

> New in TM:PE 11.6.1

* If enabled, any parking lanes on the roundabout itself (1-way roads) will be disabled
* Override any segment with [[Parking Restrictions]] tool

#### Put parking bans on roundabout branches

> New in TM:PE 11.6.1

* If enabled, parking lanes on roads at junctions on the roundabout will be disabled
* Override any segment with [[Parking Restrictions]] tool

### High priority roads

> These settings affect bulk applicators for [[High Priority Roads]]. You will likely require [[Collector Roads]] to enable cims and vehicles to reach the other side of the high priority road.

#### Allow pedestrian crossings on main road

* Determines whether pedestrian crosswalks are allowed or not on the priority road
* If disabled, cims will need another way to cross (bridge, traffic lights...)
* You can use [[Junction Restrictions]] to modify individual crossings

#### Allow cars to take far turn from/into main road (not recommended)

* Determines whether vehicles can cut across oncoming traffic on the priority road
* If disabled, vehicles will need another way to reach the other side (traffic lights, [[collector roads]]...)
* You can use [[Lane Arrows]] or [[Lane Connectors]] to modify individual junctions

#### Allow cars on yield road to enter blocked main road

> This option is ignored if you enable **Use stop signs when entering main road**.

* Determines whether traffic entering via **Yield** sign can enter a blocked junction
* If enabled, reduces congestion on side-roads, but disrupts priority road traffic
* _Note: Vehicles on the priority road can always enter blocked junctions_
* You can use [[Junction Restrictions]] to modify individual junctions

#### Use stop signs when entering main road

* Determines whether side-roads use **Stop** signs instead of **Yield** signs
* If enabled, reduces disruption of priority road traffic, but increases congestion on side-roads
* You can use [[Junction Restrictions]] to modify individual junctions

## FAQ

#### Do these settings affect frame rate or cause lag?

> * Not directly; policies just change global defaults for the [[Toolbar]] tools.
> * See documentation of each tool for specific details.

#### What happens if I change the policies later in the game?

> * Roads, lanes and junctions that are using default values will be updated to the new policies
> * However, custom settings (via [[Toolbar]]) will be retained

## See Also

Guides:

* [[City and District policies]]

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki) (old documentation):

* [Policies & Restrictions options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#Policies_.26_Restrictions)

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/SETTINGS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/SETTINGS?label=SETTINGS&logo=github" /></a>