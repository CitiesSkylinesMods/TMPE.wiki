## Overview

Use priority signs to define who has right of way at a junction.

## Usage

This tool can be applied to junctions on:

* Roads
* Tram tracks
* Metro tracks
* Rail tracks
* Monorail tracks
* Level Crossings

### Activate

Choose **Priority Signs** on the [[Toolbar]]:

![Priority Signs tool](https://imgur.com/Txc7Oqd.png)

Button missing? Enable **Priority Signs** in [[Maintenance]] settings.

You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[settings]].

### Overlays

While the tool is active, summary overlays show which junctions have been customised:

(todo: screenshot)

To see customisations for more distant roads and tracks, move the camera towards them. Depending on camera position, you might need to zoom in a little. You can set the **Overlay Transparency** in [[General]] [[settings]].

When the tool is deactivated, overlays will be removed. You can enable a persistent summary overlay, which is visible whenever the Toolbar is visible, in [[Overlays]] [[settings]].

### Customise

[[Select a Junction]] to customise. You'll see a spot over each road entering the junction:

|Spot|Priority / Main Road|Yield / Give Way|Stop|
|:---:|:---:|:---:|:---:|
|![Empty spot](https://imgur.com/xLNF3ZD.png)|![Priority](https://imgur.com/P6OJc3b.png)|![Yield](https://imgur.com/97UNtLt.png)|![Stop](https://imgur.com/QfXBx82.png)|

> If the icons don't appear, try moving/zooming the camera closer to selected junction

* **Clicking a spot** cycles the signs (Priority > Yield > Stop > back to Priority...)
* **Click the red X icon** in the middle of the junction to clear signs for that junction

> ProTip: Start with a side road and set it to **Yield**; all empty spots will get **Priority** signs

If you're not familiar with the signs, see **Notes** section later to learn more.

### Shortcuts

> Note: Some of these shortcuts are being added in v11.1

The following shortcuts are applicable when the Priority Signs tool is active...

Camera / Overlays:

> ⚠️ If you click with **Shift** and/or **Control** pressed, applicators will be applied

* **Mouse wheel** - zoom in or out
    * If you zoom out too far, icons may disappear
* **PageDown** - underground view
* **PageUp** - overground view
* **Shift** - highlight route the mouse is over
* **Control** - show [[Junction Restrictions]] persistent summary overlay

Selection:

* **Click a junction** - select the junction
    * Any previously selected junction will be deselected
    * You can now apply basic applicators
* **Esc** - exit Priority Signs tool

Basic applicators:

* **Click a spot/sign** - change sign (Priority > Yield > Stop > back to Priority...)
* **Shift + Click a spot/sign** - change sign and apply to whole route

[[High priority road ]] Bulk applicators:

> These automatically apply priority signs, junction restrictions and lane arrows where:
>  
> * small road joins a bigger road (regardless of junction angle)
> * two-way road splits in to two one-way roads (Y-junction or "fork")
> * a road forms a T-junction with a one way road (like a roundabout junction)
>  
> You can customise the rules in [[Policies]] [[settings]]. Also, where applicable, Yield signs will automatically be removed to improve traffic flow.

* **Control + Click a junction** - auto-configure junction
* **Control + Shift + Click a junction/route** - auto-configure all junctions along the route

### Refresh

When you make changes, only vehicles spawned _after_ that point will be aware of them.

To make existing vehicles aware of changes, enable **Customisations come in to effect immediately** in [[General]] [[settings]]. This may add some momentary lag on old potato computers or on big cities.

Alternatively, use the [[Clear Traffic]] tool to delete all existing vehicles; it puts less strain on CPU so it's faster than the option above if you have potato computer or big city.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

## Notes

> **Confusion** causes hesitation. **Hesitation** causes delays. **Delays** cause traffic jams.

When traffic from multiple roads is entering a junction, there can be confusion over who gets to enter the junction first. On low-volume junctions, it's usually not a problem. But as junctions get busier, that uncertainty starts to cause traffic jams.

To overcome this issue, there is a general priority rule even when no priority signs are used. It depends on which side of the road traffic drives on:

* Vehicles drive on Left? Traffic approaching from the right has priority.
* Vehicles drive on the Right? Traffic approaching from the left has priority.

However, these basic traffic rules aren't always sufficient. For exmaple, consider this junction:

(todo: image)

If there's vehiles waiting to enter from each road at the same time, who gets to go first? If _Jim Street_ is a busier route than _Bob Street_, how do we ensure that _Jim_ gets priority over _Bob_? Priority signs remove the confusion:

(todo: image)

Now, taffic can flow much more freely along _Jim Street_ because it knows it has priority. And while _Bob Street_ has to wait a bit longer, there's less traffic on that road so it's not causing any major problems.

## FAQ

#### Does this affect frame rate or cause lag?
> Yes, especially on large cities or slow potato computers. Managing traffic at junctions is computationally expensive.

#### I Control + Clicked but nothing happened
> If the tool can't determine which is the main road vs. side roads, it won't do anything

#### What happens if Yield or Stop traffic waits too long?
> If traffic on a Yield or Stop road is sat waiting too long, they'll eventually get annoyed and just drive in to the junction. If you notice this happening a lot, first try reconfiguring your priority signs to see if that hepls. If it's still not working, it's time to invest in some [[Traffic Lights]]!

#### I altered my roads but customisations didn't update
> If you make changes to your roads, it's difficult for TM:PE to determine what to do, so it does nothing. It's why we highlight junctions and routes when using the tools - you're actually deciding what to do and the highligts are just visual encouragement for you to do that work ;)

#### Some vehicles seem to ignore the rules!
> * [[Reckless Drivers]] ignore priority rules
> * Emergency vehicles, while responding to emergencies, can ignore the rules
> * Evacuation busses can ignore priority signs if **Evacuation busses may ignore traffic rules** is enabled in [[Policies]] [[settings]]
> * Traffic lights cause priority signs to be ignored unless **Vehicles follow priority rules at junctions with timed traffic lights** is enabled in [[Policies]] [[settings]]
> * If a road or rail segment entering the junction is too short, there isn't enough room for vehicles to slow down properly and they will drive in to the junction before AI has time to stop them

## See Also

[[Settings]]:

* [[Policies]] - basic settings for priority signs
* [[Global Configuration]] - contains fine-tuning parameters for priority signs

[[Toolbar]]:

* [[Traffic Lights]]
* [[Junction Restrictions]]

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/PRIORITY SIGNS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/PRIORITY SIGNS?label=PRIORITY SIGNS&logo=github" /></a>