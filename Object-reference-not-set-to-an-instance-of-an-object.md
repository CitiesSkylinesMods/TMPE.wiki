> Verified: February 2020
>  
> Note: **Loading Screen Mod** "Safe Mode" options can sometimes recover from the error - see bottom of this page for details.

## Symptoms

You see an error on-screen like the following:

* `Object reference not set to an instance of an object [System.NullReferenceException]`

Or, you might see either on-screen or in your log file an error like:

* `Simulation error: Object reference not set to an instance of an object`

Or:

* `NullReferenceException: Object reference not set to an instance of an object`

## Cause

Currently, TM:PE is not reported to cause this error.

This is caused when a mod tries to access a game object (usually) that no longer exists. It's very common error, but we'll try and document some solutions to known causes below...

## Solutions

First:

* Open the **[log file](./Share-your-Cities-Skylines-log-file)** in notepad or some other text editor
* Search for `Object reference not set`

What we're interested in is the stuff that appears on the next few lines after the error message. That stuff will _usually_ be several lines starting with `  at`. Look for any of the following strings in that text: 

* `AssetIcons.IconModifier.PatchIcons`
    * Caused by game-breaking [Improved Asset Icons](https://steamcommunity.com/sharedfiles/filedetails/?id=508195208) or [Improved Asset Icons (alternative)](https://steamcommunity.com/sharedfiles/filedetails/?id=747836519) mod - completely unsubscribe it/them.
    * Related error: [[FormatException: Invalid Image Format]]
    * A good alternative is the reliable [Find It](https://steamcommunity.com/sharedfiles/filedetails/?id=837734529) mod.
* `BuildingAI.CheckUnlocking`
    * [Seems this is caused](https://steamcommunity.com/app/255710/discussions/0/1639789306556401437/?ctp=4) by the [Ploppable RICO mod](https://steamcommunity.com/sharedfiles/filedetails/?id=586012417) or maybe building assets that require that mod (see **Ploppable RICO** heading further down this page).
    * It is possible the issue is exacerbated by **Building Anarchy** mod.
    * See the "Ploppable RICO" section later on this page for details of how to track down and remove the broken RICO assets.
* `IINS.PROPFINETUNING.PropFineTuner.Done`
    * Unsubscribe [Prop Fine Tune](https://steamcommunity.com/sharedfiles/filedetails/?id=685747254)
    * You could use keyboard shortcuts in [Move It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1619685021) mod options to get similar functionality ;)
* `MaZy.AutobulldozeMod`
    * Unsubscribe [Automatic Bulldoze Simple Edition](https://steamcommunity.com/sharedfiles/filedetails/?id=1393966192)
    * A better alternative is [Bulldoze It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1627986403)
* `RoadBaseAI.CanEnableTrafficLights`
    * Can often be fixed with [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636) mod
    * More info and fixes: [[Simulation error: Object reference not set]]
* `WaterSimulation.ReleaseWaterWave`
    * Possibly caused by [Ragnarok](https://steamcommunity.com/sharedfiles/filedetails/?id=811352708), [Natural Disasters Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=1801953480) or some other mod that alters natural disasters (particularly the tsunami "tidal wave").
    * Solution: Launch a meteorite in to the water where the Tsunami was happening. This has to be the best bug fix ever found. Thanks to steam user Darky for the tip!
* `Rainfall.Hydraulics.updateDistrictAndDrainageGroup`
    * Caused by [Rainfall](https://steamcommunity.com/sharedfiles/filedetails/?id=698395457) mod, most likely due to missing [required assets](https://steamcommunity.com/workshop/filedetails/?id=698408622).
    * Could be due to conflicts between Rainfall and other mods (namely any that affect water, weather or disasters).
* `ColossalFramework.UI.UIComponent.RebuildComponentOrder`
    * If the stack trace in log mentions `at NetPicker`, it's the [Net Picker](https://steamcommunity.com/sharedfiles/filedetails/?id=1612012531) mod
* `VehicleEffects.VehicleEffectsMod`
    * If the error mentions `OnLevelUnloading` some other mod broke the loading process; not vehicle effects.
    * Otherwise, it's issue with [Vehicle Effects](https://steamcommunity.com/sharedfiles/filedetails/?id=780720853) or [Extra Vehicle Effects](https://steamcommunity.com/sharedfiles/filedetails/?id=815103125) mod(s) trying to apply effects to a vehicle that does not exist. Solution: Remove any unnecessary effects mods (eg. train sound effects or whatever) or find and resubscribe the missing asset. For vanilla or DLC vehicles, check they aren't in `skip.txt` of Loading Screen Mod.
* `VanillaGarbageBinBlocker.PropManagerDataPatch.Prefix`
    * This error occurs if you have [Garbage Bin Controller](https://steamcommunity.com/sharedfiles/filedetails/?id=1386697922) mod, but you skipped the `Garbage Bin` prefab with Loading Screen Mod's `skip.txt` file. Solution: Don't skip `Garbage Bin`.
* `at NetTool.TestNodeBuilding`
    * Possibly a network mod by Elektrix?

> There are reports that **Service Vehicles Manager** also causes object reference errors, although we haven't seen a log file to confirm.

## Ploppabe RICO

When you get `BuildingAI.CheckUnlocking` errors in your log file, it's almost certainly caused by Ploppable RICO assets that are missing some required item (usually a prop or road from a DLC such as After Dark or Mass Transit).

Unfortunately, Ploppable RICO doesn't do a very good job of filtering out missing items; it throws errors instead. The only way to solve the issue is to remove the asset that's not loading properly.

To find the breaking assets, look for errors like those shown below (ignore the `+` and `-` below, I'm just using them to highlight relevant lines):

Variant 1:

> ```diff
> + InitPrefab Failed920507824.Barn 04 - RICO_Data
>  
> (Filename: C:/buildslave/unity/build/artifacts/generated/common/runtime/DebugBindings.gen.cpp Line: 51)
> 
> - NullReferenceException: Object reference not set to an instance of an object
>   at ToolBase.OnEnable () [0x00000] in <filename unknown>:0 
> UnityEngine.GameObject:Internal_AddComponentWithType(Type)
> UnityEngine.GameObject:AddComponent(Type)
> UnityEngine.GameObject:AddComponent()
> PloppableRICO.PloppableTool:Initialize()
> PloppableRICO.Loading:OnLevelLoaded(LoadMode)
> LoadingWrapper:OnLevelLoaded(UpdateMode)
> <LoadLevelComplete>c__Iterator9:MoveNext()
> LoadingManager:Update()
> ```
>  
> We want the line that starts with **`InitPrefab Failed`**, for example:
>  
> `InitPrefab Failed920507824.Barn 04 - RICO_Data`

Variant 2:

> ```diff
> + 897729711.Savelovskiy_City_Davis_Data Button Destroyed
>  
> (Filename: C:/buildslave/unity/build/artifacts/generated/common/runtime/DebugBindings.gen.cpp Line: 51)
> 
> - NullReferenceException: Object reference not set to an instance of an object
>   at PloppableRICO.PloppableCommercial.GetConstructionCost () [0x00000] in <filename unknown>:0 
>   at BuildingAI.GetLocalizedTooltip () [0x00000] in <filename unknown>:0 
>   at PrefabInfo.GetLocalizedTooltip () [0x00000] in <filename unknown>:0 
>   at PloppableRICO.PloppableTool.DrawBuildingButton (.BuildingInfo BuildingPrefab, System.String type) [0x00000] in <filename unknown>:0 
> UnityEngine.DebugLogHandler:Internal_LogException(Exception, Object)
> UnityEngine.DebugLogHandler:LogException(Exception, Object)
> UnityEngine.Logger:LogException(Exception, Object)
> UnityEngine.Debug:LogException(Exception)
> PloppableRICO.PloppableTool:DrawBuildingButton(BuildingInfo, String)
> PloppableRICO.PloppableTool:PopulateAssets()
> PloppableRICO.PloppableTool:Initialize()
> PloppableRICO.Loading:OnLevelLoaded(LoadMode)
> LoadingWrapper:OnLevelLoaded(UpdateMode)
> <LoadLevelComplete>c__Iterator9:MoveNext()
> LoadingManager:Update()
> ```
>  
> We want the line that starts with a long number followed by **`.`**, for example:
>  
> `897729711.Savelovskiy_City_Davis_Data Button Destroyed`

So, as you can see, in both variants of the error, there's an asset mentioned a few lines before. We want the long number so we can construct a URL to the workshop page.

The base URL is: `https://steamcommunity.com/sharedfiles/filedetails/?id=`

The long number should be added to the end of that base URL.

Using the assets mentioned in the examples above, the URLs would be:

* `InitPrefab Failed920507824.Barn 04 - RICO_Data` becomes:
    > https://steamcommunity.com/sharedfiles/filedetails/?id=920507824
* `897729711.Savelovskiy_City_Davis_Data Button Destroyed` becomes:
    > https://steamcommunity.com/sharedfiles/filedetails/?id=897729711

The put the link in your browser and you'll find the broken asset. Unsubscribe it and it should fix the problem.

Note that the asset will work fine for any users that have all the props/roads/etc required for the asset. In most cases the asset author won't even realise that they're using a custom or DLC asset because the asset editor doesn't give any warnings about non-vanilla assets.

## Loading Screen Mod: Safe Mode

Sometimes the errors can be fixed using the "Safe Mode" options in Loading Screen Mod:

1. Exit game to desktop
2. Subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) (LSM)
3. In it's mod options:
    * Enable the optimisation/sharing options to reduce RAM use (will make games load faster)
    * Enable the safe mode options
4. Now load your save - LSM will do everything it can to beat those errors

Sometimes it just won't solve the problem, or it will only save it once but then the error comes back on subsequent loads. If that's the case, it's almost certainly a broken asset, missing asset or broken mod.

## Fixed?

If not:

* If you think it's TM:PE that causes the error, please let us know: [[Report a bug]] (we're crazy busy so it may take a while for us to investigate)
* You could check for broken assets - see: [Finding Broken and Bloated Assets](https://steamcommunity.com/sharedfiles/filedetails/?id=1846793796)
* Seek help in [Steam discussion forums](https://steamcommunity.com/app/255710/discussions/) or [Cities Skylines Discord Server](https://discordapp.com/channels/263634513861541888/513313798875119657). Remember to [share your log file](./Share-your-Cities-Skylines-log-file)!

Other issues? See: [[Troubleshooting]]