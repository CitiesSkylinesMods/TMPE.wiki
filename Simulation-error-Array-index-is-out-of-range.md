> Article verified: February 2020
>  
> **Notes:**
> * If the error is `IndexOutOfRangeException: Array index is out of range`, it might be caused by [[Broken road assets]] (see that link for solutions).
> * As of October 2019, all versions of Loading Screen Mod include "Safe Mode" options that can _sometimes_ help recover from the "Array index" errors. See section at bottom of this page for details.

## Symptoms

You will see this error on-screen - either while a savegame is loading, or in-game:

* `Simulation error: Array index is out of range.`

There are several variants, each caused by a different mod. You can determine which one you have by searching for the above error message in your [**log file**](./Share-your-Cities-Skylines-log-file) and then checking what is on the next line...

### Symptom 1:

* ~~`at WG_PopOnly.CommercialBuildingAIMod ...`~~
* ~~or something similar starting with `at WG_`~~

Symptom 1 has been fixed! Make sure you are using latest version of [WG Configurable Population Modifiers](https://steamcommunity.com/sharedfiles/filedetails/?id=652921941) mod.

### Symptom 2:

* `at PassengerTrainAI.SimulationStep ...`
* or `at PassengerTrainAI.StartPathFind ...`
* or something similar starting with `at PassengerTrainAI`
* or `at MetroOverhaul.Detours.PassengerTrainAIDetour.StartPathFind`

See: [[Array Index - Symptom 2]]

### Symptom 3:

* `at TransportLine.GetNextStop ...`
* followed by `at BusAI.ArriveAtTarget ...`

See: [[Array Index - Symptom 3]]

### Symptom 4:

One or both of these appear in log:

* `at WaterSimulation.LockWaterSource ...`
* `at ImprovedPublicTransport2.Detour.VehicleManagerMod.ReleaseWaterSource ...`

See: [[Array Index - Symptom 4]]

### Symptom 5:

* `at BuildingThemes.Detour.ZoneBlockDetour ...`

See: [[Array Index - Symptom 5]]

### Symptom 6:

* `at BuildingAI.EnsureCitizenUnits ...`

See: [[Array Index - Symptom 6]]

### Symptom 7:

* `at CargoInfoMod.CargoData.Count ...`

See: [[Array Index - Symptom 7]]

### Symptom 8:

* `at UnlockManager.Unlocked ...`

See: [[Array Index - Symptom 8]]

### Symptom 9:

> Note: Even if you don't find this error in your log (it will only occur if TM:PE detects a "ghost node" in your city) try the solution in the Symptom 9 link below regardless; it won't do any harm and may fix your game.

Search your entire log file for the string `Node is not connected to segment`  - if you find it and see an error like this (`#` denotes a number which isn't important):

* `Warning #: ExtSegmentEndManager.GetIndex(#, #): Node is not connected to segment.`

See: [[Array Index - Symptom 9]]

### Symptom 10:

* `at TerrainModify.ApplyQuad ...`

or

* `at TerrainModify.UpdateAreaImplementation ...`

See: [[Array Index - Symptom 10]]

### Symptom 11

* `at TerrainManager.GetSurfaceCell ...`

or

* `Parameter name: index` followed by `at System.Collections.Generic.List ...`

See: [[Array Index - Symptom 11]]

### Symptom 12

* `at GeneratedScrollPanel.IntializeUIAssetFilters`

See: [[Array Index - Symptom 12]]

### Symptom 13

* `at TransportLineAI.CheckNodePosition`

See: [[Array Index - Symptom 13]]

### Different symptom?

If none of the symptoms above apply, then it's something we've not seen before; please [[Report a bug]] (TM:PE users only, please - we can't help debug other mods, sorry) and we'll investigate.

If you use More Vehicles mod please note that lots of other mods aren't compatible as they generally hard-code the vehicle limit. TM:PE version 10.21.1 or above are compatible with More Vehicles.

## Loading Screen Mod: Safe Mode

Some array index errors can be fixed using the "Safe Mode" options in Loading Screen Mod:

1. Exit game to desktop
2. Subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) (LSM)
3. In it's mod options:
    * Enable the optimisation/sharing options to reduce RAM use (will make games load faster)
    * Enable the safe mode options
4. Now load your save - LSM will do everything it can to beat those errors

In some cases it might only work once, but the error will come back on the next load. If that happens, you'll have to try and track down what specifically is causing the error and fix it at source.

## Fixed?

If not, please post details of your error on the relevant mods' workshop page, or see if anyone can help on the official [Cities: Skylines Discord server](https://discordapp.com/channels/263634513861541888/513313798875119657).

Other problems? See: [[Troubleshooting]]