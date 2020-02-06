## Overview

Use priority signs to define who has right of way at a junction.

## Usage

This tool can be applied to junctions on:

* Roads
* Tram tracks
* Metro tracks
* Rail tracks
* Monorail tracks

### Activate

Choose **Priority Signs** on the [[Toolbar]]:

![Priority Signs tool](https://imgur.com/Txc7Oqd.png)

Button missing? Enable **Priority Signs** in [[Maintenance]] settings.

You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[settings]].

### Overlays

While the tool is active, summary overlays show the what customisations have been made to junctions on the map:

(todo: screenshot)

To see customisations for more distant roads and tracks, scroll the camera towards them. Depending on camera position, you might need to zoom in a little.

You can set the transparency of overlays in [[General]] [[settings]].

When the tool is deactivated, overlays will be removed. You can enable a persistent summary overlay, which is visible whenever the Toolbar is visible, in [[Overlays]] [[settings]].

### Customise

[[Select a Junction]] to customise. You'll see a spot over each road entering the junction:

|Spot|Priority / Main Road|Yield / Give Way|Stop|
|:---:|:---:|:---:|:---:|
|![Empty spot](https://imgur.com/xLNF3ZD.png)|![Priority](https://imgur.com/P6OJc3b.png)|![Yield](https://imgur.com/97UNtLt.png)|![Stop](https://imgur.com/QfXBx82.png)|

* **Clicking a spot** will cycle through the signs, starting with Prioty, then Yield, then Stop, then back to Priority and so on.
* **Click the red X icon** in the middle of the junction to clear signs for that junction.

> ProTip: Start with a side road and set it to **Yield**; all empty spots will get **Priority** signs. 

If you're not familiar with the various signs, see **Notes** section below which explains each one in more detail.

### Shortcuts

> Note: Some of these shortcuts are being added in v11.1

The following shortcuts are applicable when the Priority Signs tool is activated...

Camera / Overlays:

* **Mouse wheel** zooms in or out of the map
    * If you zoom out too far, overlay icons may disappear
* **PageDown** switches to underground view
* **PageUp** switches to overground view
* **Shift** highlights route that the mouse is over
* **Control** displays [[Junction Restriction]] persistent summary overlay
    * Note: Clicking while **Control** key is pressed will apply a bulk applicator

Basic applicators:

> You must select a junction first for these to work

* **Click a spot/sign** to cycle through priority signs (Priority > Yield > Stop > back to Priority...)
* **Shift + Click a spot/sign** to replicate the change to all junctions along the route

Bulk applicators:

> These automatically apply priority signs, junction restrictions and lane arrows when:
>  
> * small road joins a bigger road
> * two-way road splits in to two one-way roads
> * semi-roundabout (a road forms a T-junction with a one way road)
>  
> You can customise the rules in [[Policies]] [[settings]]. Also, where applicable, Yield signs will automatically be removed to improve traffic flow.

* **Control + Click a junction** to automatically apply configure
* **Control + Shift + Click a junction/route** to automatically configure all junctions on the route

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

## Notes

> **Confusion** causes hesitation. **Hesitation** causes delays. **Delays** cause traffic jams.

When traffic from multiple roads is entering a junction, there can be confusion over who gets to enter the junction first. On low-volume junctions, it's usually not a problem. But as junctions get busier, that uncertainty starts to cause traffic jams. Priority signs are designed to remove the uncertainty and thus improve traffic flow.

If vehicles drive on the **right**:

(todo: need to find a clear way to explain this)

If vehicles drive on the **left**:

(todo: need to find a clear way to explain this)

## FAQ

#### Does this affect frame rate or cause lag?
> Yes, especially on large cities or slow potato computers. Managing traffic at junctions is computationally expensive.

#### I Control + Clicked but nothing happened
> If the tool can't identify an obvious priority road, it won't make any changes.

#### Some vehicles seem to ignore the rules!
> * [[Reckless Drivers]] ignore priority rules
> * Emergency vehicles, while responding to emergencies, can ignore the rules
> * If a road or rail segment entering the junction is too short, there isn't enough room for vehicles to slow down properly

## See Also

[[Settings]]:

* [[Policies]] - customise what the bulk applicator does, and also set how traffic lights interact with priority signs

[[Toolbar]]:

* [[Traffic Lights]]
* [[Junction Restrictions]]