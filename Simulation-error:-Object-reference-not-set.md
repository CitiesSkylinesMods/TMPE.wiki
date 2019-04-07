# Symptom

Both of these must be true:

* While loading a savegame, an error message appears:
    * `Simulation error: Object reference not set`
* On reviewing your [log file](./Share-your-Cities-Skylines-log-file), the stack trace mentions:
    * `RoadBaseAI.CanEnableTrafficLights`

> ⚠️ _If `RoadBaseAI.CanEnableTrafficLights` isn't mentioned in the log file, this guide does not apply._
>  
> See also: [[Broken Building Assets]]

# Cause

This problem occurs when your savegame includes a road asset which is no longer available, usually a result of one of the following:

* You unsubscribed a road asset
* You unsubscribed a mod that provided the road asset (such as Network Extensions)
* The author of a road asset (or mod that provided one) deletes their workshop item, which also removes it from your game

# Solution

It depends on whether you wanted that road anymore...

If you want to keep the road, re-subscribe the asset or mod from the workshop.

If the workshop item no longer exists, or you don't want to re-subscribe it, there are a few things you can do to try and revive your savegame:

* Subscribe and enable the **[Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636)** mod
    * This adds better error checking to the load cycle and tries to recover from the error
    * It is not guaranteed to work, but it is worth trying as it can quickly revive your savegame
* If still available, re-subscribe the workshop item, enable it and then load your save
    * Assuming the save now loads correctly, you can delete any instances of that road on the map

> **Tip:** Use [Road Removal Tool](https://steamcommunity.com/sharedfiles/filedetails/?id=1243740191) mod to automatically replace or delete roads from: 
>  
> * Network Extensions 2
> * New Roads For Network Extension 2
> * Metro Overhaul Mod

# Fixed?

If not, it's likely your save game is lost, sorry.

Something else? See: [[Troubleshooting]]