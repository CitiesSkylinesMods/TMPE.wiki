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

The vanilla game allows U-turns at **terminal nodes**. TM:PE allows you to extend that functionality to **transition nodes** and **junction nodes**:

* U-turns can only happen if there is a left-pointing (RHD) / right-pointing (LHD) lane arrow
* Cars must be able to reach the turn lane.
* Check whether there are sufficient lane changing points in front of the turn lane.

If TM:PE is presented with multiple ways to turn a vehicle round - for example driving round the block vs. U-turn at a terminal node vs. U-turn at a junction - it will favour the option with the fewest number of lane changes.

As a U-turn is technically always `1` lane change, vehicles would always U-turn at junctions and transitions. However, this doesn't happen in real life; U-turns are cumbersome and sometimes dangerous, so drivers generally prefer a slightly longer (easier and safer) route. To mimic this behaviour in game, TM:PE treats U-turns at transition and junction nodes as `2` lane changes; drivers will look for a nearby alternative before doing a U-turn. This value is defined by the `UTurnLaneDistance` setting in [[Global Configuration]]. A lower value makes U-turns more desirable, a higher value makes them less desirable.

# FAQ

**Does this affect frame rate or cause lag?**
> No, it merely makes additional paths available to the path finder. As it will often enable vehicles to take shorter paths, it might actually yield a small performance improvement in some cases.

**My city is a grid layout, should I use U-turns?**
> Grid layout provides lots of opportunities for vehicles to turn round, however U-turns might still be useful on some arterial routes - particularly in locations where there might be few alternate opportunities for vehicles to turn around.

# See also

* [[Lane Changes]]
* [[Nodes, Segments, Lanes]]