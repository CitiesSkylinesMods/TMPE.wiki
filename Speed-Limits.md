> This documentation is under construction

Use this tool to set the maximum speed for:

* Roads
* Tram tracks
* Monorail tracks
* Metro tracks
* Train tracks

You can set the speed for individual lanes, segments or even networks.

### Activate

Choose **Speed Limits** on the [[Toolbar]]:

(todo: image)

> Button missing? Enable **Speed Limits** in [[Maintenance]] settings.

### Customise

Current speed limits, for nearby roads and rails, are indicated on the map:

(todo: image)

> To see the speeds for more distant roads and rails, scroll the camera towards them. Depending on camera position, you might need to zoom in a little.

#### Choose a speed:

In the floating panel, **Click** to select the speed you want to use:

(todo: image)

> The white circle with black stripes means "maximum possible speed".

#### Apply the speed:

After choosing a speed, apply it to your roads and rails:

* **Click** icons on the map to change their speed
* **Click+Drag** along a series of segments to set their speed
* **Shift+Click** to set the speed of all segments between two junctions
* **Control+Click** to set the speed of individual lanes

> Tip: If you're doing a lot of lane-specific speed limits, enable **Show lane-wise speed limits** in the floating panel.

> Note: If setting the speed of a tram track that's part of a road, both the road and the tram track will be set to the same speed.

#### Default speeds:

> **Note: This is not how it currently works!!**
> * See [old documentation](https://tmpe.viathinksoft.com/wiki/index.php?title=Speed_limits#Default_speed_limits_per_road_type) for current implementation of default speeds
> * See [Issue #12](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/12) for discussions about the new approach depicted below

Each type of road or rail consists of several **prefabs** (ground, elevated, bridge, slope and tunnel). You can set default speeds for these prefabs, for each type of road or rail, so that every time they are used they will be set to the right speed automatically.

After choosing a speed, find an instance of the prefab on the map, then:

* **Alt+Click** to set the default speed for all lanes in that prefab
* **Alt+Control+Click** to set the default speed for a specific lane in that prefab

For example, if you **Alt+Click** the bridge of a small 2-lane road to set its speed to, say, 40, all future bridges of that type of road will have a speed of 40. In addition, any existing bridges of that road will have their speed set to 40, unless they have been individually customised.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

> The speed icons will disappear, unless you enabled persistent [[Overlays]].

# FAQ

**Does it affect framerate or cause lag?**
> A little, but not much. The vanilla game already has to check road and rail speeds for each network segment, TMPE just redirects those checks to a different list.

**Pedestrian and cycle paths don't get speed icons**
> Use these mods to control their speeds:
> * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) - set max speed of the citizen and bicycle 'vehicles'
> * [Realistic Walking Speed](https://steamcommunity.com/sharedfiles/filedetails/?id=1412844620) - much more realistic speed, which works great with [RealTime](https://steamcommunity.com/sharedfiles/filedetails/?id=1420955187).

# See Also

* [[Evacuation Bus Rules]]
* [[Reckless Drivers]]
* [[Road Conditions]]