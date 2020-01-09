> Article verified: January 2020  
> **This article needs updating. New version of "Broken Nodes Detector" mod is much better at detecting and removing ghost nodes and several related problems.**

> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error, or similar, on screen and in the log file:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file) search to see if you find this error (it could be anywhere in the log):

> Note: This error will only appear if you have TM:PE subscribed and it detected a ghost node. Even if you don't see the error, try the solution below regardless ;)

* `Node is not connected to segment`

The full error might look like this (`#` just denotes a number which isn't important):

* `Warning #: ExtSegmentEndManager.GetIndex(#, #): Node is not connected to segment.`

## Cause

This is due to **Ghost nodes** that aren't connected to any road/rail/path segments.

Usually these should not exist, however sometimes they occur due to reasons such as:

* Corrupted save game
* Missing network asset
* Mods that replace network assets
* Mods that alter road placement
* Mods that provide non-standard bulldozer tools

As long as the ghost node exists, you will likely get array index errors as the game and other mods break due to the faulty node.

## Solution

* If you haven't already done so, install **Move It** mod:
    * Exit game to desktop
    * Subscribe [**Move It!**](https://steamcommunity.com/sharedfiles/filedetails/?id=1619685021) mod
    * Relaunch the game and enable Move It (Content Manager > Mods > Move It! > Enable)
    * Reload your save
* From **Pause Menu** in-game, choose **Options**
* Select **Move It** in the sidebar, then click the **Remove ghost nodes** button
    * You will need to scroll down through the options to see the button ![Move It button](https://i.imgur.com/uQ9A1Uh.png)

That should clear away any ghost nodes.

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]