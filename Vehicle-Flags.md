## Overview

This article contains some info on what the various `Vehicle.Flags` do.

> Please edit more info in if you have it.

| Flag               | Value  | Purpose |
| :---               | :---   | :---    |
| `Created`          | `0x1`  | |
| `Spawned`          | `0x2`  | |
| `Deleted`          | `0x4`  | |
| `Inverted`         | `0x8`  | |
| `TransferToTarget` | `0x10` | |
| `TransferToSource` | `0x20` | |
| `Emergency1` | `0x40` | [Emergency vehicle lights flashing](https://github.com/CitiesSkylinesMods/TMPE/issues/1229#issuecomment-996881397). |
| `Emergency2` | `0x80` | [Emergency vehicle on-scene](https://github.com/CitiesSkylinesMods/TMPE/issues/1229#issuecomment-996881397) (eg. collecting corpse, tackling fire, pumping water, etc).|
| `WaitingPath` | `0x100` | |
| `Stopped` | `0x200` | |
| `Leaving` | `0x400` | |
| `Arriving` | `0x800` | |
| `Reversed` | `0x1000` | |
| `TakingOff` | `0x1000` | <ul><li>`TrolleybusAI`: Right Pole</li><li>`AircraftAI`, `HelicopterAI`: Taking off</li></ul> |
| `Flying` | `0x4000` | `AircraftAI`, `BalloonAI`, `BlimpAI`, `HelicopterAI`: Flying. |
| `Landing` | `0x8000` | <ul><li>`TrolleybusAI`: Left Pole</li><li>`AircraftAI`, `HelicopterAI`: Taking off</li></ul> |
| `WaitingSpace` | `0x10000` | |
| `WaitingCargo` | `0x20000` | `CargoShipAI`, `CargoTrainAI`, `CargoTruckAI`, `TaxiAI`: Waiting for cargo. |
| `GoingBack` | `0x40000` | Vehicle returning to place of origin. |
| `WaitingTarget` | `0x80000` | |
| `Importing` | `0x100000` | |
| `Exporting` | `0x200000` | |
| `Parking` | `0x400000` | Road vehicle is moving to a parking spot. |
| `CustomName` | `0x800000` | |
| `OnGravel` | `0x1000000` | Enables road vehicle dust effect. Set by segment `NetInfo.m_setvehicleflags` (see later). |
| `WaitingLoading` | `0x2000000` | |
| `Congestion` | `0x4000000` | [Force despawn to reduce traffic jams](https://github.com/CitiesSkylinesMods/TMPE/issues/1229#issuecomment-996881397). |
| `DummyTraffic` | `0x8000000` | The vehicle is dummy traffic. |
| `Underground` | `0x10000000` | |
| `Transition` | `0x20000000` | |
| `InsideBuilding` | `0x40000000` | |
| `LeftHandDrive` | `int.MinValue` | |

## `NetInfo.m_setvehicleflags`

The flags defined in this property (of network prefabs) are applied to vehicles travelling on the network. It's primarily used to set `OnGravel` flag to make vehicles on gravel roads show dust effect.