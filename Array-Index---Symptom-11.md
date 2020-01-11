> Article verified: January 2020

> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error, or similar, on screen and in the log file:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file) search to find the error above. On the line after that error, you should see something starting with one of the following:

* `at TerrainManager.GetSurfaceCell ...` (usually occurs when exiting game)

or

* `Parameter name: index` followed by `at System.Collections.Generic.List ...` (usually occurs when loading a game)

## Cause

These errors are _not_ caused by TM:PE.

They seem to be caused by using the "Unlock All Tiles" button in the options screen of **81 Tiles** mod.

_We recommend manually unlocking tiles (ie. purchasing them one by one) in-game to avoid these errors._

## Solution

If the log file contains the following line:

* `at TerrainManager.GetSurfaceCell ...`

...then you _should_ be able to just exit to desktop, relaunch the game and load your save normally.

However, if the log file contains the line below:

* `Parameter name: index` followed by `at System.Collections.Generic.List ...`

...it's your save game is corrupt and as far as we know there's no way to recover it, sorry. See if there is an earlier save or autosave that you can use instead?

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]