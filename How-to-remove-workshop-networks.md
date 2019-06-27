> Article verified: June 2019

By "workshop networks" we mean any road, rail, metro, tram or monorail, or any specialised networks derived from them, that you have subscribed to in the Steam Workshop - either as an _asset_ or a _mod containing the assets_. These things are often awesome, and I can't imagine playing the game without them, but if you improperly remove them your saves will break.

# Symptom

* After unsubscribing a workshop network, save games no longer load

# Cause

The game breaks when trying to load a save with missing networks.

> The same happens with missing cims and vehicle assets too. You can use similar process to the solution below for dealing with those. Specifically, you must eradicate them from the map ([AVO mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) allows you to do that) before saving game, and only then can you unsubscribe them.

# Solution

You have to eradicate the unwanted workshop networks from your save before you unsubscribe them...

* Subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) (LSM) and _enable its reporting options_ in the mod options.
   * When you load a save, LSM will report which assets are missing in its report.
* Try loading your game...

If the game fails to load, look in the LSM report to see what road / rail / etc. assets are missing - find them in the workshop and resubscribe them. Then try loading your game again.

If it's still not loading, you might be missing some 'Required Items' that are necessary for your other mods/assets to work. The required items are listed in the sidebar on workshop mod and asset pages. To work out which workshop mod or asset might be affected, look in your [log file](./Share-your-Cities-Skylines-log-fil) for `netinfo` errors like the following:

> If you see this, look for an asset name on the preceding lines in the log file then check its workshop page
> ```
> NullReferenceException: Object reference not set to an instance of an object
> at PrefabCollection`1[NetInfo] ...
> ```

> If you see something like this, the number before the asset name is the workshop id:
> ```
> Custom Assets: 800515680.Lindblum International Airport_Data: NetInfo missing
>   at BuildingInfo.InitializePrefab () [0x00000] in <filename unknown>:0
> ```
> In the example above, you could navigate to https://steamcommunity.com/sharedfiles/filedetails/?id=800515680 to view the workshop page

> If you see this, it's not a problem and you can ignore it:
> ```
> Custom Assets: 1213488864.Pedestrian Slope2: Duplicate prefab name
>   at PrefabCollection`1[NetInfo].InitializePrefabImpl
> ```
> LSM detects and removes duplicates to reduce RAM consumption so this is actually a good thing.

Still not loading? Do these extra steps:

* Subscribe [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636) mod which will try and recover from some of the most common errors caused by missing workshop networks.
    * Specifically, it tries to fix: [[Simulation error: Object reference not set]] (the `RoadBaseAI.CanEnableTrafficLights` error)
* Subscribe and enable [Save our Saves](https://steamcommunity.com/sharedfiles/filedetails/?id=529129546) which will try and fix some other errors

If the game loads, you must eradicate any remaining unwanted workshop networks.

You can use the [Road Removal Tool](https://steamcommunity.com/sharedfiles/filedetails/?id=1243740191) to quickly replace roads of the following mods with similar vanilla roads:

* Network Extensions 2
    - adds huge number of networks, but you can get most of them as normal workshop assets
    - known to cause huge lag when loading save games
* New Roads for Network Extensions
    - this mod known to cause [[Zoning not working on roads]] error
    - there is a [backwards compatibility](https://steamcommunity.com/sharedfiles/filedetails/?id=1737575423) mod which might be of interest (never tried it, no idea how it works...)
* Metro Overhaul Mod
    - remember to use the **Ghost Mode** (see [mod description](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433))

Once the workshop networks are removed from the map, save under a new name (don't overwrite the original save) and exit to main menu.

> Note: If exiting to main menu takes you back to desktop, it's likely due to [Electric Roads](https://steamcommunity.com/sharedfiles/filedetails/?id=1689984220) mod.

Now, go in to Content Manager and unsubscribe the unwanted workshop networks (under Assets or Mods section in Content Manager).

Next, exit the game to desktop to flush out any lingering mod code or settings. Then relaunch the game.

# Fixed?

If not, your save is probably lost. You should complain to Collossal Order / Paradox as this issue really needs dealing with in the base game already.

Other issues? See: [[Troubleshooting]]