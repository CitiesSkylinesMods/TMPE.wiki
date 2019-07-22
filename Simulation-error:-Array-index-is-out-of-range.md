> Article verified: June 2019

# Symptoms

You will see this error on-screen - either while a savegame is loading, or in-game:

* `Simulation error: Array index is out of range.`

There are several variants, each caused by a different mod. You can determine which one you have by searching for the above error message in your [**log file**](./Share-your-Cities-Skylines-log-file) and then checking what is on the next line...

> Note: `...` in the text below just means "there's a bunch of other stuff after the preceding text".

### ~~Symptom 1:~~

* ~~`at WG_PopOnly.CommercialBuildingAIMod ...`~~
* ~~or something similar starting with `at WG_`~~

### Symptom 2:

* `at PassengerTrainAI.SimulationStep ...`
* or `at PassengerTrainAI.StartPathFind ...`
* or something similar starting with `at PassengerTrainAI`

### Symptom 3:

* `at TransportLine.GetNextStop ...`
* followed by `at BusAI.ArriveAtTarget ...`

### Symptom 4:

One or both of these appear in log:

* `at WaterSimulation.LockWaterSource ...`
* `at ImprovedPublicTransport2.Detour.VehicleManagerMod.ReleaseWaterSource ...`

### Symptom 5:

* `at BuildingThemes.Detour.ZoneBlockDetour ...`

### Symptom 6:

* `at BuildingAI.EnsureCitizenUnits ...`

### Different symptom?

If none of the symptoms above apply, then it's something we've not seen before; please [[Report a bug]] (TM:PE users only, please - we can't help debug other mods, sorry) and we'll investigate.

# Causes

The symptoms described above are caused by other mods, not TM:PE.

> Jump to **Solutions** section below if you just want the fixes.

### Symptom 1

> Note: Mod author states this issue has since been resolved.

~~This is caused by the [WG Configurable Population Modifiers](https://steamcommunity.com/sharedfiles/filedetails/?id=652921941) mod, or one of the other WG population mods. For background information, see [Issue #268](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/268).~~

### Symptom 2

This appears to be caused by the [Metro Overhaul Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433).

> WARNING: Don't just unsubscribe it; go through procedure in the Solution section below first.

It appears that MOM is not correctly handling deletion of metro assets or routes (we don't know enough about MOM to say for sure). For background information, see [Issue #82](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/82).

> Your log file might also include something like this:
>  
> * `  at TrafficManager.Custom.AI.CustomTrainAI.CustomSimulationStep`
>  
> While `TrafficManager` is mentioned in the extended error message, it's not the cause of the error, just affected by it.

### Symptom 3

This appears to be caused by [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod. For background information, see [this topic](https://steamcommunity.com/app/255710/discussions/0/1333474229067283692/).

### Symptom 4

> Your log file might also include something like this:
>  
> * `  at TrafficManager.Custom.AI.CustomCommonBuildingAI.CustomSimulationStep`
>  
> While `TrafficManager` is mentioned in the extended error message, it's not the cause of the error, just affected by it. 

Two known causes of this error:

* [Climate Control](https://steamcommunity.com/sharedfiles/filedetails/?id=629713122) conflicts with IPT2
    * For background information, see [this topic](https://steamcommunity.com/app/255710/discussions/0/1649919326320915422/) or [this topic](https://steamcommunity.com/app/255710/discussions/0/1643166649094694336/).
* [More Vehicles](https://steamcommunity.com/sharedfiles/filedetails/?id=1764208250) conflicts with IPT2
    * For background information, see [Issue #450](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/450)

### Symptom 5:

This is caused by either the Building Themes mod or a mod that alters the way zoning works (we do not yet know which mod causes it).

### Symptom 6:

Cause is currently unknown.

# Solutions

### Symptom 1:

> Make sure you are using the latest version of the WG mod - this bug should now be fixed.

### Symptom 2:

> Do NOT just unsubscribe MOM, as that will cause loads of other errors. The bullet points below suggest a way to recover from the error without unsubscribing. However, if you want to unsubscribe MOM, do it properly - see: [[How to remove workshop networks]]. Note that unsubscribing probably won't fix the error.

First, try this:

* Enable **Ghost Mode** in MOM mod options
* Load the save that has the problem
    * All MOM stuff will be disabled due to Ghost Mode
* Save the game under new name
* Exit to desktop
* Re-launch the game and load the newly created save

If that doesn't work:

* Exit to desktop
* Launch Cities: Skylines again
* Load a savegame that was created _before_ you encountered the error

If it still doesn't work, you'll have to ask the developers of MOM mod for help.

### Symptom 3:

* Unsubscribe TLM mod
* Exit to desktop, then relaunch the game

### Symptom 4:

If you were using Climate Control mod:

* Unsubscribe Climate Control mod
* Exit to desktop, then relaunch the game

If you were using More Vehicles mod:

* The save will not work without More Vehicles mod as it has already changed to the new vehicle limit
* You'll have to unsubscribe IPT2 and any other mods that can't handle larger vehicle limit

### Symptom 5:

We do not yet have a confirmed solution to this issue, but you could try:

* Disable Building Themes mod, or
* Disable any mods that alter zoning

### Symptom 6:

No solution currently :(

# Fixed?

If not, please post details of your error on the relevant mods' workshop page.

Other problems? See: [[Troubleshooting]]