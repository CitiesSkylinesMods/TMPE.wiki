> Verified: January 2022 - TM:PE 11.6.4.4

[[Settings]]: [[General]] | [[Gameplay]] | [[Policies]] | [[Overlays]] | **Maintenance** | [[Keybinds]]

## Overview

Use these [[settings]] to perform some maintenance tasks, and also to enable or disable [[Toolbar]] features.

## Settings

### Maintenance

#### Reset stuck cims and vehicles

* Finds then removes any 'stuck' cims and vehicles, and gives them a straight "ignore everything" path to their destination so they can safely reach it
* A less-destructive alternative to the [[Clear Traffic]] tool

#### Remove parked vehicles

> This option was moved in to the **Despawn** section (see later) in TM:PE 11.6.4.4.

* Instantly despawns all parked vehicles on the map

#### Remove all existing traffic lights

* Removes all traffic lights on the map
* To prevent more being automatically added, _disable_ **Automatically add traffic lights if applicable** in [[Policies]]

#### Reload global configuration

* Reloads [[Global Configuration]] file from disk
* Useful if you make changes while the game is running

#### Reset global configuration

* Reset [[Global Configuration]] file to default values
* Deleting the config file has the same effect

### Activated features

Use these settings to enable or disable TM:PE features that appear on the main [[Toolbar]].

> If you are struggling with low frame rate or lag, disabling unused features could help improve performance. But first, check out the [Performance Tuning Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=465790009).

* [[Priority signs]]
* [[Timed traffic lights]]
* [[Speed limits]]
* [[Vehicle restrictions]]
* [[Parking restrictions]]
* [[Junction restrictions]]
* [[Lane connectors]]

### Despawn

> This group of options only appears in-game. It won't appear if you access the options screen from Main Menu or from within Asset Editors.

* Despawn selected categories of vehicles. Select what you want to despawn, then click the `Despawn` button.
* There is some overlap between categories; for example `Road Vehicles` includes `Service vehicles` and some `Public Transport vehicles`, etc.
* See also: [[Clear Traffic]] and [[Disable Despawning]]

## FAQ

#### Do these settings affect frame rate or cause lag?
> * The **Maintenance** buttons do not cause any problems.
> * The **Activated features** can cause some lag, as each tool adds a little extra workload to the game; see the documentation pages of the tools for more details.

### Does disabling a feature remove settings of that feature?
> No. The settings will be retained and will still be stored in save games. If you later re-enable the tool, it's previous settings will continue to work as before.

#### Some features can't be disabled?
> Correct, the following features are always enabled (they don't affect frame rate or cause lag):
> * [[Toggle traffic lights]]
> * [[Lane arrows]]
> * [[Toggle despawn]]
> * [[Clear traffic]]

## See also

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki):

* [Maintenance options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#Maintenance)

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/SETTINGS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/SETTINGS?label=SETTINGS&logo=github" /></a>