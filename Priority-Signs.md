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

**Clicking a spot** will cycle through the signs, starting with Prioty, then Yield, then Stop, then back to Priority and so on.

> ProTip: Start with a side road - click its spot twice to give it a **Yield** sign and all other roads at the junction will get **Priority** signs. 

If you're not familiar with the various signs, see **Notes** section below which explains each one in more detail.

### Removing signs

**Click the red X icon** in the middle of the junction to clear signs for that junction.

### Shortcuts

Whith the tool active:

* (todo)

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

## Notes

When traffic from multiple roads is entering a junction, there can be confusion over who gets to enter the junction first.

> **Confusion** causes hesitation. **Hesitation** causes delays. **Delays** cause traffic jams.

To reduce confusion, standard road rules apply to all junctions. From the perspective of a driver:

If vehicles drive on the **right**:

(todo: need to find a clear way to explain this)

If vehicles drive on the **left**:

(todo: need to find a clear way to explain this)

## FAQ

#### Does this affect frame rate or cause lag?
> Yes, especially on large cities or slow potato computers. Managing traffic at junctions is computationally expensive.

#### Some vehicles seem to ignore the rules!
> * [[Reckless Drivers]] ignore priority rules
> * Emergency vehicles, while responding to emergencies, can ignore the rules
> * If a road or rail segment entering the junction is too short, there isn't enough room for vehicles to slow down properly

## See Also

[[Toolbar]]:

* [[Traffic Lights]]
* [[Junction Restrictions]]