> Article verified: December 2021 - TM:PE 11.5.2

## Symptom

* After unsubscribing a workshop network, save games no longer load

"Workshop networks" mean any road, rail, metro, tram or monorail, or any specialised networks derived from them, that you have subscribed to in the Steam Workshop - either as an _asset_ or a _mod containing the assets_.

## Cause

The game breaks when trying to load a save with missing networks if you manually placed them on the map in-game, or a building on the map contains the network (eg. some buildings have in-built roads or paths).

Unlike missing props and buildings, the game won't simply remove them from the map if it can't find the assets; with missing networks you'll get an error and the game will break.

> **Tip: After removing networks, or recovering a save that broke due to removed networks, use the [Broken Nodes Detector](https://steamcommunity.com/sharedfiles/filedetails/?id=1777173984) mod to check for side-effects of network removal (such as broken transport lines, stops, and ghost nodes).**

## Solution 1 - Replace them before removing them

If you can still load your save game successfully, it's best to remove the neworks from the map before you unsubscribe them...

* Subscribe and enable [RON, the network replacer](https://steamcommunity.com/sharedfiles/filedetails/?id=2405917899) (RON) mod.
    * If you want to replace **Network Extensions 2** (NExt2) mod with normal roads, read the Network Extensions section on RON workshop page.
    * If removing **Metro Overhaul Mod** (MOM) use its **Ghost Mode* as described on MOM workshop page.
* Load your save
* Use the RON mod to replace networks as necessary
    * Read the instructions on RON workshop page, or...
    * Watch [this youtube video tutorial](https://www.youtube.com/watch?v=tXdqPqvp7Uk)
* Save game under new file name
* Exit to desktop, unsubscribe the networks (mods or assets) you no longer use

## Solution 2 - Fix a save broken by missing networks

If your save game fails to load, due to missing networks...

* Subscribe and enable [RON, the network replacer](https://steamcommunity.com/sharedfiles/filedetails/?id=2405917899) (RON) mod:
    * If you want to replace Network Extensions 2 mod, subscribe [Network Extensions 2 Roads Replacements](https://steamcommunity.com/sharedfiles/filedetails/?id=2585558081) and set the RON mod option to replace on load, then load your city.
* Subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) (LSM):
    * In it's mod options, enable the **Safe Mode** options which help recover from errors during loading
    * For more details: [Finding Broken & Bloated Assets](https://steamcommunity.com/sharedfiles/filedetails/?id=1846793796)
* Subscribe and enable [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636) mod:
    * This will overcome most issues with missing networks
    * Specifically, it tries to fix: [[Simulation error Object reference not set]] (the `RoadBaseAI.CanEnableTrafficLights` error)
* Try loading your game...

If the save loads properly, save it under a new file name, then exit to desktop. It should work fine after that.

#### Missing networks?

If the save fails to load, enable the reporting options in LSM mod, then try again. The LSM report contains a section about "Nets" or "Networks" which lists any missing network assets. Clicking on the links will take you to the workshop page where you can subscribe the asset and that might get your game running again (if so, refer to Solution 1 to remove those networks from the map then you can try unsubscribing them again).

#### Required items missing?

If it's still not loading, you might be missing some 'Required Items' that are necessary for your other mods/assets to work. This is particularly common with things like train, metro and tram stations, but it can affect other buildings too. The required items are listed in the sidebar on workshop mod and asset pages...

To work out which workshop mod or asset might be affected, look in your [log file](./Share-your-Cities-Skylines-log-fil) for `netinfo` errors like the following:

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

Once you identify a building that has a missing network, you can either:

* Unsubscribe the building, or
* Look in its 'Required Items' list (on workshop page) and subscribe any networks you're missing

After doing that for all buildings, try loading the save again. If it works, save under new name and then it's up to you what you do with those buildings you just fixed/removed.

## Fixed?

If not, it's possible one of your mods is broken by missing networks. Most commonly it will be a mod that specifically deals with networks, such as MOM, Railway Replacer, Catenary Replacer, etc. Try disabling them, then exit to desktop, then relaunch game and try loading the save.

Other issues? See: [[Troubleshooting]]