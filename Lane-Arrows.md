> Verified: February 2020 - TM:PE 11.0

## Overview

Lane arrows can be used to organise traffic flow across road junctions and level crossings.

> Arrows only affect normal road traffic. To customise tracked junctions, use [[Lane Connectors]] instead.

## Usage

Choose **Lane Arrows** on the [[Toolbar]]:

![Lane arrows tool](https://imgur.com/y9KjHFD.png)

You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[settings]].

### Applicators

**Click a road segment next to a junction** to select it. A panel appears showing arrows for each lane:

(todo: image)
> In the image above, traffic in the first lane must turn left, while the second lane can go straight ahead or right.

**Click the arrows** to toggle their state. Lit (white with blue background) arrows indicate allowed directions.

> The arrows painted on the road surface are determined by the road asset; some roads have missing arrows, or don't show arrows at all. 

### Limitations

Lane arrows can not be changed if:

* [[Highway Junction Rules]] are applied to the junction (they override lane arrows)
    * See: **Enable highway-specific lane merging/splitting rules** in [[Policies]] [[settings]]
    * If you need to override a junction, use [[Lane Connectors]] instead
* [[Lane Connectors]] are applied to the junction (they override lane arrows)

### Vehicle Routing

Vehicles calculate their route _before_ starting their journey. As a result, when you change lane arrows, only vehicles spawned _after_ that point will be aware of your changes.

To force existing vehicles to calculate new routes when you make changes, enable **Apply AI changes right away** in [[General]] [[settings]].

### Shortcuts

The following shortcuts are applicable when the Lane Arrows tool is active...

Selection:

* `Click a segment entering a junction` - choose segment to customise
    * Any previously selected segment wil be deselected
* `Right-click anywhere` - deselect current segment
    * If no segment selected: Exit the **Lane Arrows** tool as if you pressed `Esc`
* `Esc` - exit **Lane Arrows** tool
    * Returns focus to the [[Toolbar]] and enables its [[Adjust Roads]] mode.

Basic Applicators:

> These are applied to the currently selected segment.

* `Click an arrow button` - toggle the direction on/off
* `Delete` or `Backspace` - reset selected segment arrows to default state

Bulk applicators:

> See [[Dedicated Turning Lanes]] guide for more information.

* `Alt`+`Click segment entering a junction` - Automatially configure turning lanes for that segment
    * Repeat the shortcut to cycle through alternate configurations
* `Control`+`Click a junction` - Give all roads at the junction a turning lane
    * Same as `Alt`+`Click`, but configures all segments entering the junction
    * Repeat the shortcut to cycle through alternate configurations
* [[Priority Signs]] bulk applicators can add turning lanes for an entire route

Camera / Overlays:

* `Mouse wheel` - zoom in or out
    * If you zoom out too far, icons may disappear
* `PageDown` - underground view
    * This activates a simplified version of the [[Traffic Info View]]
* `PageUp` - overground view

### Overlays

The Lane Arrows tool does not currently have any custom overlays, however most roads and tram tracks have arrow decals which will update to reflect your customisations.

(todo: image)

## Notes

Unlike [[Lane Connectors]], which explictitly link an incoming lane to one or more outgoing lanes, the lane arrows just set a _general direction_.

(todo: image)

You could think of this as an arc drawn around the edge of the junction, and depending on the lane arrow the arc will be mostly to the left, ahead, right, or a mixture of those. Any road containing outgoing lanes that is within the arc is seen as a valid exit from the junction.

## FAQ

#### Does it affect frame rate or cause lag?
> No. Vanilla game already has lane arrows, we just change where they point.

#### Vehicles are ignoring the changes I made
> * Vehicles responding to emergencies ignore lane arrows
> * [[Reckless Drivers]] will sometimes ignore lane arrows
> * Passenger, sightseeing and evacuation buses can ignore lane arrows, if enabled to do so...

#### Can I allow buses to ignore lane arrows to avoid them taking detours?
> Buses often need extra flexibility to reach their next stop. In [[Policies]] [[settings]]:
> * Enable **Busses may ignore lane arrows** for passenger and sightseeing buses
> * Enable **Evacuation busses may ignore traffic rules** for emergency evacuation buses

## See Also

[[Toolbar]]:

* [[Priority Signs]] -- bulk applicators can set lane arrows
* [[Lane Connectors]] -- a more powerful way to control traffic routes through junctions
* [[Junction Restrictions]] -- additional settings for junctions

[[Settings]]:

* [[Policies]] - allow buses to ignore lane arrows

Guides:

* [[Nodes, Segments, Lanes]]
* [[Dedicated Turning Lanes]]

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/LANE ROUTING"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/LANE ROUTING?label=LANE ROUTING&logo=github" /></a>