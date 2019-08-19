> Article is currently under construction and may contain errors.

## Overview

The **Snowfall DLC** introduced a new game mechanic: Road maintenance. Well maintained roads (or, on winter maps, roads free of snow) allow for faster driving.

However, neglecting maintenance does not yield negative effects. You can configure TM:PE to add this additional game mechanic.

## Vanilla game and DLC effects

Winter maps only:

* Speed is reduced if there is snow on the road
* You can reduce the effect using the **Studded tires** policy
* Snow ploughs, which clear the snow, will keep roads running normally
* Snow effect can be seen on the [Snow info view](https://skylines.paradoxwikis.com/Info_views#Snow)

Non-winter maps:

* Speed is increased on roads that are well maintained
* Boosted roads appear green on the [Road Maintenance info view](https://skylines.paradoxwikis.com/Info_views#Road_maintenance)

## TM:PE effects

In TM:PE [[settings]], enable **Road condition has a bigger impact on vehicle speed** on the [[Gameplay]] tab.

Maximum speeds are based on the [[Speed limits]] defined for roads, which are then modified by the following factors:

* Road "wetness":
    * Winter biome: Amount of snow on the road
    * Non-winter biome: Amount of water on the road
* Road maintenance condition
* Studded Tires policy (winter biome only)

### Non-winter biomes

| Road wetness | Road condition | Resulting speed modifier |
| :---:        | :---:          | :---                     |
| Dry          | Maintained     | ±0 %                     |
| Wet          | Maintained     | -25 %, max. 100 km/h     |
| Dry          | Unmaintained   | -25 %, max. 80 km/h      |
| Wet          | Unmaintained   | -43.75 %, max. 80 km/h   |

### Winter biome

| Snow coverage | Road condition |Studded Tires policy | Resulting speed modifier |
| :---:         | :---:          | :---:               | :---                     |
| None          | Maintained     | Enabled/Disabled    | ±0 %                     |
| Covered       | Maintained     | Enabled             | max. 40 km/h             |
| Covered       | Maintained     | Disabled            | max. 20 km/h             |
| None          | Unmaintained   | Enabled/Disabled    | -25%, max. 80 km/h       |
| Covered       | Unmaintained   | Enabled             | -43.75%, max. 40 km/h    |
| Covered       | Unmaintained   | Enabled             | -43.75%, max. 20 km/h    |

### Individual driving styles

> Note: This option was called **Realistic driving speeds** in TM:PE version 10.20 and earlier.

If the individual driving styles option is enabled, its speed calculations are applied after the road condition calculations above. However, at any time it is guaranteed that the resulting speed limit does not fall below 10 km/h.

## See also

Cities: Skylines official wiki:

* [Road maintenance](https://skylines.paradoxwikis.com/Roads#Maintenance)
* [Snow](https://skylines.paradoxwikis.com/Weather#Snow)