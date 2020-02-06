> Verified: February 2020 - TM:PE 11.0

## Overview

Use this tool to customise the lane arrows on roads entering junctions.

For a given incoming lane, the lane arrows allow you to restrict the choices of exit road for traffic entering the junction via the cusotmised lane.

Unlike [[Lane Connectors]], which explictitly link an incoming lane to one or more outgoing lanes, the lane arrows just set a _general direction_.

todo: image

You could think of this as an arc drawn around the edge of the junction, and depending on the lane arrow the arc will be mostly to the left, ahead, right, or a mixture of those. Any road containing outgoing lanes that is within the arc is seen as a valid exit from the junction.

## Usage

This tool can be applied at junctions of the following networks:

* Roads
* Tram
* Metro
* Rail
* Monorail
* Level crossings

### Activate

Choose **Lane Arrows** on the [[Toolbar]]:

![Lane arrows tool](https://imgur.com/y9KjHFD.png)

You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[settings]].

### Apply

**Click** a road segment next to a junction to select it.

Floating panels appear allowing you to edit the directions for each lane.

(todo: image)

**Click** the buttons to toggle their state:

* A **white arrow** means the direction is allowed.
* A **red arrow** means it's not allowed.

### Limitations

Lane arrows can not be changed if:

* [[Highway Junction Rules]] are applied to the junction (they override lane arrows)
    * See: **Enable highway-specific lane merging/splitting rules** in [[Policies]] [[settings]].
* [[Lane Connectors]] are applied to the junction (they override lane arrows)

> This might change in future, particularly for highway rules.

### Shortcuts

If a road has 2 or more lanes entering a junction, you can dedicate one of those lanes as a "near-side" turning lane. It's just a quick way to set up the lane arrows. A "near-side" turn is one that does not cut across traffic coming in the opposite direction.

Without selecting anything, but with the Lane Arrows tool active:

* **Control + Click a junction**: Apply turning lanes to all roads entering the junction
* **Alt + Click road entering junction**: Apply turning lane to that road

> Tip: To apply turning lanes (where applicable) to an entire route, or at roundabouts, see the **shortcuts** for [[Priority, Yield, Stop]].

### Refresh

When you make changes, only vehicles spawned _after_ that point will be aware of them.

To make existing vehicles aware of changes, enable **Customisations come in to effect immediately** in [[General]] [[settings]]. This may add some momentary lag on old potato computers or on big cities.

Alternatively, you can use the [[Clear Traffic]] tool to remove all existing traffic from the map, leaving only newly spawned traffic that is aware of your changes.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

## FAQ

#### Does it affect frame rate or cause lag?
> No. Vanilla game already has lane arrows, we just change where they point.

#### Vehicles are ignoring the changes I made
> * The changes will only affect vehicles spawned after you make the changes.
> * If you want existing vehicles to be updated, enable **Customisations come in to effect immediately** in [[General]] settings.
> * Emergency vehicles, when responding to emergencies, may ignore lane arrows.
> * [[Reckless Drivers]] will sometimes ignore lane arrows.

#### They are messing up my bus routes...
> To give buses more flexibility, in [[Policies]] [[settings]]:
> * For passenger and sightseeing buses, choose **Busses may ignore lane arrows**
> * For emergency evacuation buses, choose **Evacuation busses may ignore traffic rules**

## See Also

[[Toolbar]]:

* [[Lane Connectors]] -- a more powerful way to control traffic routes through junctions
* [[Junction Restrictions]] -- additional settings for junctions