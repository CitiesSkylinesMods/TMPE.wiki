> Article verified: June 2019

# Symptoms

You see an error on-screen like the following:

* `Object reference not set to an instance of an object [System.NullReferenceException]`

Or, you might see either on-screen or in your log file an error like:

* `Simulation error: Object reference not set to an instance of an object`

# Cause

Currently, TM:PE is not reported to cause this error.

This is caused when a mod tries to access a game object (usually) that no longer exists. It's very common error, but we'll try and document some solutions to known causes below...

# Solutions

First:

* Open the games' [log file](./Share-your-Cities-Skylines-log-file) in notepad or some other text editor
* Search for `Object reference not set`

What we're interested in is the stuff that appears on the next few lines after the error message. That stuff will _usually_ be several lines starting with `  at`. Look for any of the following strings in that text: 

* `RoadBaseAI.CanEnableTrafficLights`
    * Can often be fixed with [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636) mod
    * More info and fixes: [[Simulation error: Object reference not set]]
* `MaZy.AutobulldozeMod`
    * Unsubscribe [Automatic Bulldoze Simple Edition](https://steamcommunity.com/sharedfiles/filedetails/?id=1393966192)
    * A better alternative is [Bulldoze It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1627986403)
* `BuildingAI.CheckUnlocking`
    * [Seems this is caused](https://steamcommunity.com/app/255710/discussions/0/1639789306556401437/?ctp=4) by the [Ploppable RICO mod](https://steamcommunity.com/sharedfiles/filedetails/?id=586012417) or maybe building assets that require that mod (see below).
    * It is possible the issue is exacerbated by **Building Anarchy** mod.

**Ploppabe RICO** buildings that include content from a DLC you don't own (or have installed) can cause the error:

1. Look at the lines _above_ the error in your log file
2. See if there are any assets mentioned
3. Check if they are Ploppable RICO and if so do they mention needing DLC?
    * Sometimes they don't mention DLC but still need it
    * Most commonly it's either **After Dark** or **Mass Transit** DLCs (their network prefabs are commonly used in RICO buildings)
    * Those we currently know of are listed in [[Broken Building Assets]] (let us know if you find more!!)
4. Either unsubscribe that building, or buy/enable the DLC it needs :/ 
5. If all else fails, disable the Ploppable RICO mod and those buildings will revert to whatever their base AI class is (usually a unique building, monument, or something like that)

There are reports that **Service Vehicles Manager** also causes the error, although we haven't seen a log file to confirm.

# Fixed?

If TM:PE is causing the error, please let us know: [[Report a bug]]

Otherwise, ask for help in [Steam discussion forums](https://steamcommunity.com/app/255710/discussions/). If we see any topics about this issue in there we try and investigate _if we have time_ and will update this guide accordingly. Remember to [share your log file](./Share-your-Cities-Skylines-log-file)!

Other issues? See: [[Troubleshooting]]