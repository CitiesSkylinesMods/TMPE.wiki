## Overview

U-turns occur when a road vehicle does a 180° turn at a junction node in order to travel back the way it came.

By default, you'll only see vehicles make U-turns at the end of cul-de-sac roads (dead ends). TM:PE allows you to extend the U-turn functionality to any or all junctions if desired, and this can greatly reduce travel times - if used wisely.

## Enable

To enable U-turns, activate either **Junction Restrictions** and/or **Lane Connector** in [[Maintenance]] [[Settings]].

## Customise

If you want to customise individual junctions, use either the [[Junction Restrictions]] or [[Lane Connector]] tool.

If you want to set the default for all junctions, use the **Vehicles may do U-turns at junctions** option in [[Policies and Restrictions]] [[Settings]].

## Fine-tune

If TM:PE is presented with multiple ways to turn a vehicle round, for example a u-turn vs. a cul-de-sac, it makes a decision based on the number of lane changes involved. To facilitate more realistic driving behaviour, TM:PE treats a U-turn as _two_ lane changes by default.

You can fine-tune this behaviour using the `UTurnLaneDistance` setting in [[Global Configuration]]. The higher the value, the less attractive U-turns will be compared to alternatives. A value of 1 or less will make U-turns far more desirable.

# FAQ

**Does this affect frame rate or cause lag?**
> No, it merely makes additional paths available to the path finder. As it will often enable vehicles to take shorter paths, it might actually yield a small performance improvement in some cases.

# See also

* [[Lane Changes]]
* [[Nodes, Segments, Lanes]]