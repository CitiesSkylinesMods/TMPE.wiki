> Verified: February 2020 - TM:PE 11.0

> UNDER CONSTRUCTION

## Overview

To save time, and deal with some common scenarios, TM:PE provides several bulk applicators that allow you to apply a tool, or combination of tools, to entire roads.

> Note: We need to standardise the keyboard shortcuts so some of these will change in later versions.

Some shortcut keys can be customised in [[Keybinds]] [[settings]].

## Usage

Most tools now support modifier keys (`Shift`, `Ctrl`, `Alt`) that change their behaviour.

### [[Toolbar]]

The toolbar and most tools can be accessed via keyboard shortcuts which are defined in [[Keybinds]] [[settings]].

### [[Speed Limits]]

While the tool is active:

* **Shift + Click a speed sign** to set its speed and propagate that speed to nearest junctions/dead-ends
* **Ctrl** temporarily toggles between direction and lane mode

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

#### [[Parking Restrictions]] Tool

Apply between junctions:

* Hold `Shift` while setting a restriction

#### [[Vehicle Restrictions]] Tool

Apply between junctions:

* Hold `Shift` while setting restrictions

#### [[Junction Restrictions]] Tool

No shortcuts at present.