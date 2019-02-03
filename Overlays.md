Use these [[settings]] to create persistent overlays.

(todo: mod options image)

### Overview

By default, overlays are only shown while a tool is active:

(todo: screenshot w & w/o overlay)

You can make overlays persistent so they remain visible, albeit in simplified form (default values are hidden to reduce clutter), and even have multiple overlays visible regardless of which tool is active:

(todo: image showing multiple overlays)

Persistent overlays are not interactive (unless the corresponding tool is active) and are only shown while the [[toolbar]] is visible.

### Options

Tool overlays:

> The corresponding tool must be enabled in [[Maintenance]]!

* Priority Signs = [[Stop, Yield, Priority]]
* Timed [[Traffic Lights]]
* [[Speed Limits]]
* [[Vehicle Restrictions]]
* [[Parking Restrictions]]
* [[Junction Restrictions]]
* Connected Lanes = [[Lane Connector]]

Debug overlays:

* Nodes and Segments
* Lanes

### FAQ

**Do they affect framerate or cause lag?**
> Yes, sometimes severely. In addition to rendering potentially thousands of icons on the map, they have to check the associated customisations to know which icons to display. If that's a problem, disable the overlays.

**An enabled overlay doesn't show**
> Ensure corresponding features are enabled in [[Maintenance]]. Also, the [[toolbar]] must be visible to see the overlays.

**Some icons disappear from overlays if associated tool is not active**
> Only customisations are shown, to reduce clutter and reduce lag. Anything using default values is hidden.