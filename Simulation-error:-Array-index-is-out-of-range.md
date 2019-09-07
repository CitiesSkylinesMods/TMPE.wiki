> Article verified: August 2019

> Note: If the error is `IndexOutOfRangeException: Array index is out of range`, it might be caused by [[Broken road assets]].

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

### Different symptom?

If none of the symptoms above apply, then it's something we've not seen before; please [[Report a bug]] (TM:PE users only, please - we can't help debug other mods, sorry) and we'll investigate.

If you use More Vehicles mod please note that lots of other mods aren't compatible as they generally hard-code the vehicle limit. TM:PE version 10.21.1 or above are compatible with More Vehicles.

## Fixed?

If not, please post details of your error on the relevant mods' workshop page.

Other problems? See: [[Troubleshooting]]