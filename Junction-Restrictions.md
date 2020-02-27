> This documentation is under construction

## Overview

Use this tool to customise various features of road junctions.

## Usage

This tool can be applied to junctions of:

* Roads
* Tram tracks
* Level crossings

### Activate

Choose **Junction Restrictions** on the [[Toolbar]]:

![Junction restrictions](https://imgur.com/KDDmUbj.png)
 
Button missing? Enable **Junction Restrictions** in [[Maintenance]] [[Settings]].

You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[Settings]].

### Overlays

While the tool is active, summary overlays are displayed on the map. To reduce clutter, these overlays only show where changes have been made:

(todo: image)

To see the restrictions for more distant roads and rails, scroll the camera towards them. Depending on camera position, you might need to zoom in a little.

You can set the transparency of overlays in [[General]] [[settings]].

When the tool is deactivated overlays will be removed. You can enable a persistent summary overlay, which is visible whenever the [[Toolbar]] is visible, in [[Overlays]] [[settings]].

### Customise

[[Select a junction]] you want to customise; a detailed overlay will show available options and their current state:

(todo: screenshot)

**Click an icon** to toggle its current state (on or off).

### Shortcuts

The following shortcuts are applicable when the Junction Restrictions tool is active...

Camera / Overlays:

* **Mouse wheel** - zoom in or out
    * If you zoom out too far, overlays may disappear
* **PageDown** - underground view
    * This also activates a simplified version of the [[Traffic Info View]]!
* **PageUp** - overground view

Selection:

* **Click junction** - select the junction
    * Any previously selected junction will be deselected
    * You can now use basic applicators
* **Right-click anywhere** - deselect current junction
* **Esc** - exit Junction Restrictions tool

Basic applicators:

> These change junction restrictions for the selected junction

* **Click a restriction icon** - toggle it on/off

Bulk applicators:

* [[Priority Signs]] bulk applicators can set/override junction restrictions

### Icons

(todo: describe icons in table)

### Refresh

When you make changes, only vehicles spawned _after_ that point will be aware of them.

To make existing vehicles aware of changes, enable **Customisations come in to effect immediately** in [[General]] [[settings]]. This may add some momentary lag on old potato computers or on big cities.

Alternatively, you can use the [[Clear Traffic]] tool to remove all existing traffic from the map, leaving only newly spawned traffic that is aware of your changes.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

## FAQ

**Does it affect frame rate or cause lag?**
> Not usually. However, if you start disabling pedestrian crossings, it can cause more work for the pathfinder which may cause performance issues on larger cities.

**I clicked on a rail junction but no icons appear?**
> Currently, only **Level Crossings** (a junction where rail tracks intersect a road) are supported.

## See Also

[[Toolbar]]:

* [[Lane Arrows]]
* [[Lane Connectors]]
* [[Priority Signs]]
* [[Traffic Lights]]

[[Settings]]:

* [[Policies]] - set default junction restrictions

Advanced:

* [[Reckless Drivers]] - they ignore junction restrictions

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/JUNCTION RESTRICTIONS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/JUNCTION RESTRICTIONS?label=JUNCTION RESTRICTIONS&logo=github" /></a>