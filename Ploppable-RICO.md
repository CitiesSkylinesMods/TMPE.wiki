## Symptom

On-screen or in the log file, you'll see errors like one of the following:

* `Object reference not set to an instance of an object [System.NullReferenceException]`
* `Simulation error: Object reference not set to an instance of an object`
* `NullReferenceException: Object reference not set to an instance of an object`

In the log file, where full error details are shown, look for one or more of these errors in the stack traces:

* `at BuildingAI.CheckUnlocking ....`
* `at PloppableRICO ....`
* `at ToolBase.OnEnable ....`
* `PloppableRICO.PloppableTool ....`

If you see any of those, then the issue is caused by Ploppable RICO assets.

If you don't see those, then it will be some other cause - see: [[Object reference not set to an instance of an object]]

## Cause

The error is caused by Ploppable RICO assets that are missing some required item - usually a prop or a road.

Most commonly, the asset author used something form a DLC such as Mass Transit or After Dark, and if you don't have the DLC you'll get the error. But it could be any other asset, not just DLC stuff. If you don't have the required asset, the error will occur.

Unfortunately, Ploppable RICO doesn't do a very good job of filtering out missing items; it throws errors instead. The only way to solve the issue is to remove the asset that's not loading properly.

Note that the asset will work fine for any users that have all the props/roads/etc required for the asset. Also, the asset author probably won't even realise that they're using a custom or DLC asset because the asset editor doesn't give any warnings about non-vanilla assets. So they publish the building, that works for them, and it works for anyone who has the required assets... doesn't mean it will work for everyone, including you. Missing asset = it will break.

## Solution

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

## Fixed?

If not, it's likely a different cause of the error, see: [[Object reference not set to an instance of an object]]

Other issues? See: [[Troubleshooting]]