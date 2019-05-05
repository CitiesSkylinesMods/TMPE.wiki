# Symptom

Both of these must be true:

* While loading a savegame, an error message appears:
    * `Simulation error: Object reference not set`
* On reviewing your [log file](./Share-your-Cities-Skylines-log-file), the stack trace mentions:
    * `RoadBaseAI.CanEnableTrafficLights`

> ⚠️ _`RoadBaseAI.CanEnableTrafficLights` not in log file? Try:_
>  
> * [[Broken Building Assets]]

# Cause

This is a bug in the game itself, not TM:PE.

This problem occurs when your savegame includes a road asset which is no longer available, usually a result of one of the following:

* You unsubscribed a road asset
* You unsubscribed a mod that provided the road asset (such as Network Extensions)
* The author of a road asset (or mod that provided one) deletes their workshop item, which also removes it from your game

# Solution

It depends on whether you wanted that road anymore...

If you want to keep the road, re-subscribe the asset or mod from the workshop.

Otherwise, see: [[How to remove workshop networks]] - you must use this correct procedure to avoid save game breaking.

# Fixed?

If not, it's likely your save game is lost, sorry.

Something else? See: [[Troubleshooting]]