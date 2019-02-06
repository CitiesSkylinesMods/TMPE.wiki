> Note: If you are looking for how to stop vehicles doing u-turns at junctions, see: [[Junction Restrictions]]

### Symptom

* Vehicles are driving over medians or central barriers
* This can also apply to bus routes

### Cause

This is almost certainly caused by the road asset itself.

### Solution

The main solution is to use [[Lane Connectors]] to control lane changes at nodes and/or junctions. At junctions you can also use [[Lane Arrows]]] to get the same effect.

**Asset authors:** You should test with different values of the **```NetInfo.m_CanCrossLane```** setting. If ```true``` it allows vehicles to cross medians, if ```false``` it prevents that. See also: [CLS Modding Guide](https://cslmodding.info/asset/network/)