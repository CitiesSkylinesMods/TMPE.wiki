# Symptom

One or more of the following may occur:

* Vehicles aren't using all lanes on the highway
* I activated **Enable highway-specific lane merging/splitting rules** but nothing changed
* I made changes to my highway but vehicles are ignoring it
* Traffic jams due to merging at last node before a junction

# Causes

> Note:
>  
> **For performance reasons, changes to highways do not update existing vehicles. Only vehicles spawned after the change will be aware of it.**
> 
> The **Customisations come in to effect immediately** option in [[General]] settings **does not apply to highways!**
>  
> You have to wait for newly spawned vehicles to see the effect of changes. You can use [[Clear Traffic]] tool to remove old vehicles.

These symptoms are usually caused by incorrect mod settings, or not realising that highway traffic doesn't update until new vehicles spawn.

# Solution

If traffic is not using all lanes:

* **Enable Advanced AI** in [[Gameplay]] settings - this makes all traffic use more lanes
* Additionally, you can enable **Dynamic lane selection** in [[Gameplay]] settings for even more lane changes

If, with **Dynamic Lane Selection** enabled, traffic jams are occurring at the last node before junctions:

* Try changing the DLS value to one of the following: ~30%, ~60%, ~90%
* We are working on improving DLS to avoid this issue (see [#263](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/263))

If traffic is not behaving properly at highway junctions:

* **Enable highway-specific lane merging/splitting rules** in [[Policies and Restrictions]] settings

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]