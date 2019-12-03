To save time, and deal with some common scenarios, TM:PE provides several bulk applicators that allow you to apply a tool, or combination of tools, to entire roads.

> Note: We need to standardise the keyboard shortcuts so some of these will change in later versions.

Some shortcut keys can be edited via the [[Keyboard]] tab in [[Settings]].

## Modifier keys

Most tools now support modifier keys (`Shift`, `Ctrl`, `Alt`) that change their behaviour.

#### [[Speed Limits]] tool

Direction vs. lane mode:

* Hold `Ctrl` key to temporarily change mode

Apply between junctions:

* Hold `Shift` while setting a speed

#### [[Priority, Yield, Stop]] tool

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