> currently under construction

## Overview

U-turns occur when a road vehicle does a 180° turn at a junction in order to travel back the way it came.

In the vanilla game, this manoeuvre will only occur at the end of "dead end" cul-de-sac roads. TM:PE allows you to extend this functionality to any or all junctions if desired.

If used wisely, U-turns can greatly reduce travel times by facilitating much shorter routes.

## Enable

To enable U-turns, activate either **Junction Restrictions** and/or **Lane Connector** in [[Maintenance]] [[Settings]].

## Customise

If you want to customise individual junctions, use either the [[Junction Restrictions]] or [[Lane Connector]] tool.

If you want to set the default for all junctions, use the **Vehicles may do U-turns at junctions** option in [[Policies and Restrictions]] [[Settings]].

## Technical

The vanilla game allows U-turns at **terminal nodes**. TM:PE allows you to extend that functionality to **transition nodes** and **junction nodes**.

If TM:PE is presented with multiple ways to turn a vehicle round, for example a u-turn vs. a cul-de-sac, it makes a decision based on the number of lane changes involved, favouring the options with the fewest lane changes.

Although U-turn is technically always `1` lane change, drivers perceive them to be generally cumbersome and sometimes dangerous. Therefore, to mimic more natural driving behaviour, TM:PE treats them as `2` lane changes when performed at transition or junction nodes.

The `UTurnLaneDistance` setting in [[Global Configuration]] defines the lane change count for making a U-turn, and thus how likely vehicles are to perform U-turns:

* `0` - 

# FAQ

**Does this affect frame rate or cause lag?**
> No, it merely makes additional paths available to the path finder. As it will often enable vehicles to take shorter paths, it might actually yield a small performance improvement in some cases.

**My city is a grid layout, should I use U-turns?**
> Grid layout provides lots of opportunities for vehicles to turn round, however U-turns might still be useful on some arterial routes - particularly in locations where there might be few alternate opportunities for vehicles to turn around.

# See also

* [[Lane Changes]]
* [[Nodes, Segments, Lanes]]