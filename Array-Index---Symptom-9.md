> Article verified: December 2019

> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file) search to see if you find this error:

* `Node is not connected to segment`

The full error might look like this (`#` just denotes a number which isn't important):

* `Warning #: ExtSegmentEndManager.GetIndex(#, #): Node is not connected to segment.`

## Cause

This is due to "Ghost nodes" that aren't connected to anything. Usually these should not exist, however sometimes they occur due to reasons such as:

* Corrupted save game
* Missing network asset
* Mods that replace network assets
* Mods that alter road placement
* Mods that provide non-standard bulldozer tools

## Solution

* Exit game to desktop
* Subscribe and enable the [**Move It!**](https://steamcommunity.com/sharedfiles/filedetails/?id=1619685021) mod
* Relaunch the game and load your save
* From **Pause Menu**, choose **Options**
* In **Move It** mod options, click the **Remove ghost nodes** button

That should clear away any ghost nodes.

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]