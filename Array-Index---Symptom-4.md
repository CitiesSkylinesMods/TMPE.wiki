> Article verified: August 2019

> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file), you'll see one or both of the following below the error:

* `at WaterSimulation.LockWaterSource ...`
* `at ImprovedPublicTransport2.Detour.VehicleManagerMod.ReleaseWaterSource ...`

## Cause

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

## Solution

If you were using Climate Control mod:

* Unsubscribe Climate Control mod
* Exit to desktop, then relaunch the game

If you were using More Vehicles mod:

* The save will not work without More Vehicles mod as it has already changed to the new vehicle limit
* You'll have to unsubscribe IPT2 and any other mods that can't handle larger vehicle limit

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]