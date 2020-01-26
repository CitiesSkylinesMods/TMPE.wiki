> Article verified: January 2020 - TM:PE v11.0

Use this tool to set the maximum speed for:

* Roads
* Tram tracks
* Monorail tracks
* Metro tracks
* Train tracks

You can set the speed for individual lanes, segments or even networks.

### Activate

Choose **Speed Limits** on the [[Toolbar]]:

![Speed limit button](https://i.imgur.com/9iZWRpN.png)

> Button missing? Enable **Speed Limits** in [[Maintenance]] [[Settings]].

> Tip: You can set a keyboard shortcut to activate the tool in the [[Keybinds]] [[Settings]].

### Customise

Current speed limits, for nearby roads and rails, are indicated on the map:

![Speeds overlay](https://i.imgur.com/NnOCHKP.png)

> To see the speeds for more distant roads and rails, scroll the camera towards them. Depending on camera position, you might need to zoom in a little.

You will also see a floating panel listing available speeds to choose from...

#### Choose a speed:

In the floating panel, **Click** to select the speed you want to use:

![Speed palette](https://i.imgur.com/BcEfb6d.png)

> The white circle with black stripes means "maximum possible speed".

You'll notice there's a few other options at the bottom of the panel:

* **Default speed limits:** Allows you to set default speed limits for roads and rails.
    > * See [old documentation](https://tmpe.viathinksoft.com/wiki/index.php?title=Speed_limits#Default_speed_limits_per_road_type) for current implementation
    > * See [Issue #12](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/12) for details of how we hope to improve the feature
* **Show lane-wise speed limits:** When enabled, you can set the speed for each lane individually.
* **Display speed limits as MPH instead of km/h:** When enabled, speeds will be shown in miles per hour (you can also choose from a few different speed icon styles in [[General]] [[Settings]].

#### Apply the speed:

After choosing a speed, apply it to your roads and rails:

* **Click** icons on the map to change their speed
* **Click+Drag** along a series of segments to set their speed
* **Shift+Click** to set the speed of all segments between two junctions
* **Control+Click** to set the speed of individual lanes

> Tip: If you're doing a lot of lane-specific speed limits, enable **Show lane-wise speed limits** in the floating panel.

> Note: If setting the speed of a tram track that's part of a road, both the road and the tram track will be set to the same speed.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

> The speed icons will disappear, unless you enabled persistent [[Overlays]].

# FAQ

**Does it affect framerate or cause lag?**
> A little, but not much. The vanilla game already has to check road and rail speeds for each network segment, TM:PE just redirects those checks to a different list.

**Pedestrian and cycle paths don't get speed icons**
> Use these mods to control their speeds:
> * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) - set speed of the bicycle 'vehicles' (they appear in Citizen category)
> * [Realistic Walking Speed](https://steamcommunity.com/sharedfiles/filedetails/?id=1412844620) - set speed of pedestrians (works well with [RealTime](https://steamcommunity.com/sharedfiles/filedetails/?id=1420955187) mod)

# See Also

* [[Evacuation Bus Rules]]
* [[Reckless Drivers]]
* [[Road Conditions]]