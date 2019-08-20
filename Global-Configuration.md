> This section is going to take a while to port across from old docs. For now see [old docs](https://tmpe.viathinksoft.com/wiki/index.php?title=Global_configuration)

## Sections

The log file is split in to several sections as shown below.

### `Debug`

> TODO: Update links

This section is only applicable to `DEBUG` builds of TM:PE and controls the output of debug logging to the [[TMPE.log]] file.

For more information, see:

* Build instructions
* Logging documentation

### `AdvancedVehicleAI`

This section describes configuration parameters that are used by the Advanced [[Vehicle AI]].

| Property | Range | Type  | Default | Notes |
| :---     | :---: | :---: | :---:   | :---  |
| **LaneRandomizationJunctionSel** | 1..+∞ | integer |  | At every nth junction (where n is the parmeter value), the AI randomly selects a favorite lane for the vehicle that a path-calculation is being performed for. |
| **LaneRandomizationCostFactor** | 0..+∞ | floating-point number |  | During lane selection randomization, the AI assigns this cost value to a lane with a probability of 50 %. In the remaining 50 %, a lane is not assigned any additional costs. |
| **LaneChangingBaseMinCost** | 1..+∞ | floating-point number |  | Minimum cost factor, applied to path costs for every considered lane change. |
| **LaneChangingBaseMaxCost** | 1..+∞ | floating-point number |  | Maximum cost factor, applied to path costs for every considered lane change. |
| **LaneChangingJunctionBaseCost** | 1..+∞ | floating-point number |  | Cost factor, applied to path costs for every considered lane change in front of junctions. |
| **JunctionBaseCost** | 0..+∞ | floating-point number |  | Cost factor, applied to path costs for every highway interchange considered during path-finding. |
| **MoreThanOneLaneChangingCostFactor** | 1..+∞ | floating-point number |  | Cost factor, applied to path costs for every considered multi-lane change. |
| **TrafficCostFactor** | 0..+∞ | floating-point number |  | At every junction considered during path-finding, this cost factor is multiplied with the inverted (slightly randomized) mean speed of the current segment. |
| **LaneDensityRandInterval** | 0..100 | integer |  | Segment mean speeds that are queried during path-finding are randomized before multiplying with the set TrafficCostFactor. This value defines the zero-centered randomization interval (e.g. if the value is set to 20, it is equally likely that 10 % are added to or substracted from the current segment's relative mean speed). |
| **MaxTrafficBuffer** | 1..+∞ | integer |  | Real-time traffic measurements collects means speeds of up to n vehicles (where n is the parameter value). If the threshold is reached, collected mean speeds are forgotten and a fresh measurement cycle begins. |