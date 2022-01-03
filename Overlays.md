> Verified: December 2021 - TM:PE 11.5.2

[[Settings]]: [[General]] | [[Gameplay]] | [[Policies]] | **Overlays** | [[Maintenance]] | [[Keybinds]]

## Overview

Use these [[settings]] to create persistent overlays:

* They will be visible whenever the [[Toolbar]] is visible
* To reduce clutter, only non-default customisations are shown
* They are not interactive, unless the associated tool is active

## Settings

#### Tool overlays:

> The corresponding tool must be enabled in [[Maintenance]] settings for the overlay to work!

* [[Priority Signs]]
* [[Timed Traffic Lights]]
* [[Speed Limits]]
* [[Vehicle Restrictions]]
* [[Parking Restrictions]]
* [[Junction Restrictions]]
* Connected Lanes = [[Lane Connectors]]

#### Debug overlays:

> These are only used for mod development and debugging. They show information about [[Nodes, Segments, Lanes]].

* Nodes and Segments - displays IDs of nodes and segments on the map
* Lanes - displays IDs and other details of lanes on the map

## FAQ

**Do they affect framerate or cause lag?**
> Yes, but only while the [[Toolbar]] is visible. The debug overlays, in particular, are extremely slow.

**An enabled overlay doesn't show**
> * Ensure corresponding features are enabled in [[Maintenance]].
> * The [[Toolbar]] must be visible to see the overlays.
> * Distant overlays are hidden; move camera closer to reveal them.

**Some icons disappear from overlays if associated tool is not active**
> Only non-default customisations are shown, to reduce clutter and reduce lag. Anything using default values is hidden.

## See also

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki):

* [Overlays options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#Overlays)

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/SETTINGS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/SETTINGS?label=SETTINGS&logo=github" /></a>