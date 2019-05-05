> By "workshop networks" we mean any road, rail, metro, tram or monorail, or any specialised networks derived from them, that you have subscribed to in the Steam Workshop - either as an _asset_ or a _mod containing the assets_. These things are often awesome, and I can't imagine playing the game without them, but if you improperly remove them your saves will break.

# Symptom

You disable or unsubscribe a workshop network, or it is deleted from Steam Workshop (which also deletes it from your game), and your save starts breaking.

# Cause

The game does not handle missing workshop networks - at all - in save games (and sometimes even in assets). It just breaks. This is something that should be fixed by CO, but it's clear by now they are not going to do that.

These issues are _not_ caused by TM:PE (TM:PE does not contain network assets).

_There is a specific process to follow before you can safely remove the workshop network._

# Solution

* Load the savegame
    * Resubscribe and enable the missing network(s).
    * If the workshop networks used no longer exist (eg. author deleted them from workshop), try the [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636) mod which will attempt to revive your save.
* Eradicate all instances of the networks from the mod/asset you wish to unsubscribe
    * There are **Useful Mods** that help you do this; see list at bottom of page
* Save the game _under a new name!_
    * You want to keep the old save unchanged just in case things go wrong
* Exit to Main Menu
    > If you are using [Electric Roads](https://steamcommunity.com/sharedfiles/filedetails/?id=1689984220) mod, the game will exit to desktop rather than to main menu
* Disable or unsubscribe the unwanted network assets/mods in Content Manager
* Exit to desktop
    > Always do this after changing your mods!
* Re-launch Cities.exe
* Load the new save to see if it is working
   * If not, you failed to eradicate all instances of the networks in those assets/mods

## Useful mods

### 1. [Road Removal Tool](https://steamcommunity.com/sharedfiles/filedetails/?id=1243740191)

It will try and replace the roads with comparable vanilla roads, thus minimising the damage to your city. It can help you remove the following mods:

* Network Extensions 2
    - adds huge number of networks, but you can get most of them as normal workshop assets
    - known to cause huge lag when loading save games
* New Roads for Network Extensions
    - this mod known to cause [[Zoning not working on roads]] error
* Metro Overhaul Mod
    - remember to use the **Ghost Mode** (see [mod description](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433))

### 2. [Safenets](https://steamcommunity.com/sharedfiles/filedetails/?id=1620588636)

This mod helps fix some causes of the [[Simulation error: Object reference not set]] error that can result from broken or removed workshop networks.

### 3. [Save our Saves](https://steamcommunity.com/sharedfiles/filedetails/?id=529129546)

This mod can fix some errors and might possibly revive a savegame. It is probably not compatible with Loading Screen Mod, although that's just a guess. Speaking of which...

### 4. [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976)

This can generate reports of missing assets (you need to enable the reporting in its mod options). It is a good way to find out if you are missing workshop networks, particularly those from the "Roads" asset category in the workshop (which include tracked networks such as tram and train). It also outputs some decent information in to log files which can help you track down missing workshop networks from mods.

# Fixed?

If not, your save is probably lost. You should complain to Collossal Order / Paradox as this issue really needs dealing with in the base game already.

Other issues? See: [[Troubleshooting]]