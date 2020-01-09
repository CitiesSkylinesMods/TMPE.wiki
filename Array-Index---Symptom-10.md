> Article verified: January 2020

> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error, or similar, on screen and in the log file:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file) search to find the error above. On the line after that error, you should see something starting with:

* `at TerrainModify.ApplyQuad ...`

or

* `at TerrainModify.UpdateAreaImplementation ...`

## Cause

We suspect this is caused by the outdated and game-breaking mod **[Terraform Tool 0.9](https://steamcommunity.com/sharedfiles/filedetails/?id=411095553)**.

Other possible causes (not verified but worth conisdering):

* It could also be due to one or more mods not being compatible with 81 Tiles mod. Many older mods assume that your whole city will be within the central 25 tiles.
* There is also a possibility that it could be the game-breaking [Building Anarchy](https://steamcommunity.com/sharedfiles/filedetails/?id=912329352) mod. Consider unsubscribing that mod and replace with a combination of "Plop the Growables" and "Find It" mods.
* Old mods that alter zoning around roads -- see also: [[Array Index - Symptom 5]]

## Solution

* Completely unsubscribe the **[Terraform Tool 0.9](https://steamcommunity.com/sharedfiles/filedetails/?id=411095553)** mod
* Exit game to desktop
* Relaunch game and see if the error has gone

> You can use [Extra Landscaping Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=502750307) mod as a reliable alternative. Note also that most terraform tools are now part of the vanilla game so you might not even need a mod any more.

There might be some left-over side-effects due to faulty terrain glitches on the map in your save game. If that is the case:

* If you haven't already done so, subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) (LSM)
* In it's mod options, enable the Safe Mode options
* Load your save game
* Assuming it works, paint over any terrain glitches with the "Smooth" tool or "Flatten Terrain" tool (you can find those tools in the Landscaping menu in-game).
* Save the game _under a new file name_
* Exit to desktop, relaunch then load the new save file - should now hopefully work properly :)

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]