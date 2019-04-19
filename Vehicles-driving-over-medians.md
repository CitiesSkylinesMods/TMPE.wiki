> Want to stop vehicles doing u-turns at junctions? See: [[Junction Restrictions]]

# Symptom

* Vehicles are driving over medians or central barriers
* This can also apply to bus routes

# Cause

This is mostly caused by a bug in the vanilla game, where it ignores some settings of the road.

In some cases it can also be caused by broken road assets.

> **Asset authors:** The [**```NetInfo.m_CanCrossLane```**](https://cslmodding.info/asset/network/) does not prevent vehicles crossing medians; it's primarily designed for small roads and determines whether vehicles can cross lanes in the opposite direction to reach a destination:
> * ```true```: Allow vehicles to cross on-coming traffic
> * ```false```: Vehicles unable to cross on-coming traffic  

# Solution

* First, unsubscribe any [[Broken Road Assets]]
* Use [[Lane Connectors]] or [[Lane Arrows]] to precisely control where vehicles can go
    * The **Straight Ahead** feature  of the lane connector is often useful for this

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]