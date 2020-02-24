> Verified: February 2020 - TM:PE 11.0

> UNDER CONSTRUCTION:
> * **Some of the shortcuts listed here are for features being developed for v11.1 and v11.2**
> * We need to standardise the keyboard shortcuts so some shortcuts will change in later versions

## Overview

This article hopes to collate in one place all the mouse and keyboard interactions of the various TM:PE tools (those on the [[Toolbar]]).

## The list

### [[Toolbar]]

Choose your own shortcuts in [[Keybinds]] [[settings]].

### General

> Almost all tools support these shortcuts while the tool is active

Camera / Overlays:

* **Shift** - highlight route the mouse is over
    * Some tools require mouse to be over a sign/icon first
* **Mouse wheel** - zoom in or out
    * If you zoom out too far, icons may disappear
* **PageDown** - underground view
    * This also activates a simplified version of the [[Traffic Info View]]!
* **PageUp** - overground view
* **Esc** - exit tool

### [[Parking Restrictions]]

Basic applictators:

* **Click a parking icon** - toggle it on/off
* **Shift + Click a parking icon** - toggle it on/off and apply that change along the route

### [[Speed Limits]]

Selection:

* **Ctrl** (or **Cmd** on Macs) - toggle between direction and lane-wise mode

Basic applicators:

* **Click a speed sign** - change speed (to whatever you selected on speed palette)
* **Shift + Click a speed sign** - change speed and apply that change along the route
* **Click a speed sign + Drag along road** - change speed for multiple segments
* **Click overlap of adjacent speed signs** - change speed of both at same time
    * Zooming out a bit often makes icons overlap ;)
    * You can combine this with the other shorcuts above

### [[Vehicle Restrictions]]

Selection:

* **Click a segment of road/rail** - choose segment to customise
    * Any previously selected segment will be deselected
    * You can now use basic applicators
* **Right-click anywhere** - deselect current segment

Basic applicators:

* **Click a vehicle icon** - toggle the restriction on/off
* **Shift + Click a vehicle icon** - toggle restriction on/off and apply that change along the route

### [[Junction Restrictions]]

Selection:

* **Click a junction** - select the junction
    * Any previously selected junction will be deselected
    * You can now use basic applicators
* **Right-click anywhere** - deselect current junction

Basic applicators:

* **Click a restriction icon** - toggle it on/off
* **Delete** or **Backspace** - reset junction to default

### [[Lane Arrows]]

Selection:

* **Click a segment at a junction** - select the segment for editing
    * Any previously selected segment wil be deselected
    * You can now use basic applicators
* **Esc** - exit Lane Arrows tool

Basic Applicators:

* **Click an arrow button** - toggle the direction on/off
* **Click Reset button** - reset all arrows for the segment to default values
* **Delete** or **Backspace** - reset all arrows for the segment to default values

Bulk selectors:

* **Control + Click a junction** - Give all roads at the junction a turning lane
* **Alt + Click road entering junction** - Give that specific road a turning lane

### [[Lane Connectors]]

Selection:

* **Click a node** - select node to customise
    * Any previously selected node will be deselected
    * You can now use basic and bulk applicators
* **Right click anywhere** - deselects currently selected lane or node
* **Esc** - exit Lane Connectors tool

Basic applicators:

* **Click an incoming lane** - select the incoming lane
    * You can now click outgoing lanes
* **Click an outgoing lane** - add or remove connector to/from current incoming lane
* **Del** or **Backspace** - remove all lane connectors

Bulk applicators:

> Note: We will soon be changing `Shift + S` to `Ctrl + S`

* **Shift + S** - cycles through **Stay on lane** configurations (only on non-junction nodes):
    1. All lanes in both directions can go directly ahead only
    2. Lanes in one direction go directly ahead, the other direction has it's connectors removed
    3. Like 2 above, but with the opposite direction

### [[Priority Signs]]

Camera / Overlays:

> ⚠️ If you click with **Shift** and/or **Control** pressed, applicators will be applied

* **Control** - show [[Junction Restrictions]] persistent summary overlay

Selection:

* **Click a junction** - select the junction
    * Any previously selected junction will be deselected
    * You can now apply basic applicators
* **Esc** - exit Priority Signs tool

Basic applicators:

* **Click a spot/sign** - change sign (Priority > Yield > Stop > back to Priority...)
* **Shift + Click a spot/sign** - change sign and apply that change along the route
* **Click red "X" icon** - reset priority signs to default (no signs)

Bulk applicators:

* **Control + Click a junction** - auto-configure junction
* **Control + Shift + Click a junction/route** - auto-configure all junctions along the route

### [[Timed Traffic Lights]]

> This section is incomplete

Bulk applicators:

* **Ctrl + Click a junction node** - apply default timed traffic light sequence
    * Junction must have at least 3 exit roads for this to work
    * The generated sequence is editable, just like all timed traffic lights