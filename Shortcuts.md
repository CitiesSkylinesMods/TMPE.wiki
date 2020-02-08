> Verified: February 2020 - TM:PE 11.0

> UNDER CONSTRUCTION:
> * Some of the shortcuts listed here are for features being developed for v11.1 and v11.2
> * We need to standardise the keyboard shortcuts so some of these will change in later versions

## Overview

This article hopes to collate in one place all the mouse and keyboard interactions of the various TM:PE tools (those on the [[Toolbar]]).

## The list

### [[Toolbar]]

Choose your own shortcuts in [[Keybinds]] [[settings]].

### General

> Almost all tools support these shortcuts while the tool is active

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

The following shortcuts are applicable when the Speed Limits tool is active...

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
    * You can now use basic applicators
* **Right-click anywhere** - deselect current segment

Basic applicators:

> These change vehicle restrictions to the selected road/rail segment or route its on

* **Click a vehicle icon** - toggle the restriction on/off
* **Shift + Click a vehicle icon** - toggle restriction on/off and apply that change along the route

### [[Priority Signs]]

Apply to entire route:

* Hold `Shift` while changing priority signs

#### [[Lane Arrows]] tool

Create a dedicated turning lane:

> This feature was introduced in v11-alpha10

* Hold `Alt` then click a segment entering a junction
    * Only works if the road has 2 or more lanes entering junction
    * If segment has junction at both ends, only one end will be updated (determined by mouse position)
* Hold `Ctrl` then click a junction
    * It's like Alt-clicking each road entering the junction

#### [[Lane Connector]] Tool

To delete all connections at a junction:

* Select the junction, then press `Delete` key

#### [[Timed Traffic Lights]] tool

To apply a decent timed traffic light script with a single click:

> This feature was introduced in v11-alpha11

* Hold `Ctrl` and click a junction node
    * Junction must have at least 3 exit roads for this to work
    * The generated sequence is editable, just like all timed traffic lights

#### [[Vehicle Restrictions]] Tool

Apply between junctions:

* Hold `Shift` while setting restrictions

#### [[Junction Restrictions]] Tool

No shortcuts at present.