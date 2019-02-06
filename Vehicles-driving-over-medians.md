> Want to stop vehicles doing u-turns at junctions? See: [[Junction Restrictions]]

### Symptom

* Vehicles are driving over medians or central barriers
* This can also apply to bus routes

### Cause

This is almost certainly caused by the road asset itself.

### Solution

* Unsubscribe any [[Broken Road Assets]]
* Use [[Lane Connectors]] to control lane changes at nodes and/or junctions.
* At junctions you can also use [[Lane Arrows]] to get the same effect.

> **Asset authors:** You should test with different values of the **```NetInfo.m_CanCrossLane```** setting:
> * ```true```: Allow vehicles to cross medians
> * ```false```: Vehicles unable to cross medians
>  
> See also: [CLS Modding Guide](https://cslmodding.info/asset/network/)