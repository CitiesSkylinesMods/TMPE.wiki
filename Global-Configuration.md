> This section is going to take a while to port across from old docs. For now see [old docs](https://tmpe.viathinksoft.com/wiki/index.php?title=Global_configuration)

> Default values shown are correct as of TM:PE v11.0-alpha6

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

| Parameter                           | Range <br /> <sup>Type</sup> <br /> `Default` | Notes  |
| :---                                | :---:                                         | :----- |
| `LaneRandomizationJunctionSel`      | 1..+∞  <br /> <sup>integer</sup> <br /> `3`   | At every `n`<sup>th</sup> junction (where `n` is the parameter value), the AI randomly selects a favorite lane for the vehicle that a path-calculation is being performed for. |
| `LaneRandomizationCostFactor`       | 0..+∞  <br /> <sup>float  </sup> <br /> `1`   | During lane selection randomization, the AI assigns this cost value to a lane with a probability of 50%. In the remaining 50%, a lane is not assigned any additional costs. |
| `LaneChangingBaseMinCost`           | 1..+∞  <br /> <sup>float  </sup> <br /> `1.1` | Minimum cost factor, applied to path costs for every considered lane change. |
| `LaneChangingBaseMaxCost`           | 1..+∞  <br /> <sup>float  </sup> <br /> `1.5` | Maximum cost factor, applied to path costs for every considered lane change. |
| `LaneChangingJunctionBaseCost`      | 1..+∞  <br /> <sup>float  </sup> <br /> `2`   | Cost factor, applied to path costs for every considered lane change in front of junctions. |
| `JunctionBaseCost`                  | 0..+∞  <br /> <sup>float  </sup> <br /> `0.1` | Cost factor, applied to path costs for every highway interchange considered during path-finding. |
| `MoreThanOneLaneChangingCostFactor` | 1..+∞  <br /> <sup>float  </sup> <br /> `2`   | Cost factor, applied to path costs for every considered multi-lane change. |
| `TrafficCostFactor`                 | 0..+∞  <br /> <sup>float  </sup> <br /> `4`   | At every junction considered during path-finding, this cost factor is multiplied with the inverted (slightly randomized) mean speed of the current segment. |
| `LaneDensityRandInterval`           | 0..100 <br /> <sup>integer</sup> <br /> `20`  | Segment mean speeds that are queried during path-finding are randomized before multiplying with the set `TrafficCostFactor`. This value defines the zero-centered randomization interval (e.g. if the value is set to `20`, it is equally likely that _10%_ are _added to_ or _subtracted from_ the current segment's relative mean speed). |
| `MaxTrafficBuffer`                  | 1..+∞  <br /> <sup>integer</sup> <br /> `10`  | Real-time traffic measurements collects [mean](https://en.wikipedia.org/wiki/Mean) speeds of up to `n` vehicles (where `n` is the parameter value). If the threshold is reached, collected mean speeds are forgotten and a fresh measurement cycle begins. |