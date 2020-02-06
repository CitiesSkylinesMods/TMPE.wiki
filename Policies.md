> Verified: February 2020 - TM:PE 11.0

[[Settings]]: [[General]] | [[Gameplay]] | **Policies** | [[Overlays]] | [[Maintenance]] | [[Keybinds]]

## Overview

Use these [[settings]] to set transport policies in your city.

> Looking for list of traffic-affecting city policies? See: [[City and District policies]]

Most of the policies can be overridden in-game using the [[Toolbar]], so essentially these policies set _what happens by default_ but you can change for specific junctions and roads if desired.

## Settings

### At Junctions

#### Busses may ignore lane arrows

* Sometimes lane arrows causes overly complex bus routes
* Enable this option to allow more flexible routing of busses
* For more information, see: [[Buses]]

#### Vehicles may enter blocked junctions

* Determines whether vehicles can enter blocked junctions
* You can override the setting for each junction via [[Junction Restrictions]]
* See: [[Enter Blocked Junctions]]

#### Vehicles may do U-turns at junctions

* Determines whether vehicles can do U-turns at junctions
* You can override the setting for each junction via [[Junction Restrictions]]
* See: [[U-Turns at Junctions]]

#### Vehicles may turn at red traffic lights

* Commonly known as "Turn on Red"
* Determines if vehicles can make near-side turns at red traffic lights
   * A near-side turn does not cut across traffic coming in the opposite direction
   * If trafifc drives on the right, it's a right turn
   * If traffic drives on the left, it's a left turn
* You can override the setting for each junction via [[Junction Restrictions]]

#### Also apply to left & right turns between one-way streets

* Allows traffic to make far-side turns on red light, between one-way roads
* If enabled:
    * Cars can cut across oncoming traffic to turn on to a one-way street
    * They must stop and wait for clear path before making the turn
* This policy cannot be directly overriden in-game; it will apply to any junction that allows "Turn on Red"

#### Vehicles going straight on may change lanes at junctions

* If enabled, vehicles driving straight on at a junction can change their lane during the maneuver
* You can override this setting for each junction via [[Junction Restrictions]] or the [[Lane Connector]]
* See: [[Lane Change at Junctions]]

#### Vehicles follow priority rules at junctions with timed traffic lights

* This can be used to make vehicles yield at unprotected turning lights.
* See: [[Priority, Yield, Stop]] and [[Unprotected Turns]]

#### Automatically add traffic lights if applicable

* Enable or disable automatic traffic light creation at big junctions
* You can override this setting for each junction using [[Traffic Lights]] tools.

### On Roads

#### Vehicle restrictions aggression

* Determines the pathfinding penalty incurred by [[Vehicle Restrictions]]
* See: [[Vehicle Restriction Aggression]]

#### Ban private cars and trucks on bus lanes

* When enabled, automatically restricts (deters) cars and vans from using bus lanes
* You can override this setting for individual lanes using [[Vehicle Restrictions]]
* For more information, see: [[Buses]]

#### Enable highway-specific lane merging/splitting rules

* Applies correct lane changing rules to traffic joining or leaving highways
* You can override individual junctions using the [[Lane Connector]]
* See: [[Highway Junction Rules]]

#### Heavy trucks prefer outer lanes on highways

* Enable this to encourage large trucks to stay in the outside lane on highways
* See: [[Heavy Truck Highway Rules]]

### In Case of Emergency

#### Evacuation busses may ignore traffic rules

* Allows evacuation busses to ignore the rules and possibly save more people
* For more information, see: [[Buses]]

### Roundabouts

> Experimental options likely to appear in v11.1 or v11.2; subject to change!

These options configure the bulk applicator tool when applied to roundabouts.

#### Pedestrians shall not cross to the center of roundabout

* If enabled, removes pedestrian crossings that connect to center of roundabout
* You can override individual crossings using the [[Junction Restrictions]] tool

#### Pedestrians shall not cross the roads approaching the roundabout

* If enabled, removes pedestrian crossings that cross roads entering or leaving the roundabout
* You can override individual crossings using the [[Junction Restrictions]] tool

#### Stay in lane inside the roundabout

* If enabled, forces traffic to not make lane changes inside the roundabout
* TBC

#### Stay in lane on the roads approaching the roundabout

* If enabled, lane changes are restricted on roads entering the roundabout
    * This forces traffic to get in lane sooner, as it won't be able to change lane near the roundabout
* TBC

#### Allocate dedicated exit lanes

* If enabled, the outer lane of the roundabout is dedicated to leaving at the next exit
    * This improves lane utilisation and flow inside the roundabout
* TBC

#### Add priority signs on the roundabout junction

* TBC

## FAQ

#### Do these settings affect frame rate or cause lag?

> * Not really. These policies just change default values of the various tools on the [[Toolbar]].
> * For more information, see the FAQ section in the documentation for the tool associated with the option.

#### What happens if I change the policies later in the game?

> * If you have customised a road or junction in-game, then those specific customisations will remain in place.
> * All other settings for the road or junction will change to reflect your new policy decisions.

## See Also

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki):

* [Policies & Restrictions options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#Policies_.26_Restrictions)