> This documentation is under construction

Use this tool to restrict which vehicle types can use your roads and rails.

### Activate

Choose **Vehicle Restrictions** on the [[toolbar]]:

(todo: image)

> Button missing? Enable **Vehicle Restrictions** on the [[maintenance]] tab.

### Customise

Available restrictions are shown on the map:

(todo: screenshot)

**Click** to toggle which vehicle types are allowed:

(todo: table with icons & descriptions)

**Shift+Click** to change restrictions on all segments between two junctions.

> Tip: It's best to put restrictions on segments that are next to junctions; doing so reduces savegame data size, and adds a small performance boost as invalid paths will be 'culled' faster during pathfinding.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

> The restriction icons will disappear, unless you enabled persistent [[overlays]].

# FAQ

**Does it affect framerate or cause lag?**
> Yes, a little; it adds extra work for the pathfinder. If that's a problem, you can disable the feature on the [[maintenance]] tab.

**Some traffic is unexpectedly avoiding my roads**
> Check your [[lane arrows]], [[lane connector]]s, [[traffic lights]], [[speed restrictions]], and [[settings]], all of which affect vehicle route pathfinding. Fires and disasters will block roads to most traffic. Also, check your [city/district policies](https://skylines.paradoxwikis.com/Policies):
> * Bike ban on sidewalks
> * Combustion engine ban
> * Encourage biking
> * Electric cars
> * Heavy traffic ban
> * Old town

**Pedestrian and cycle paths don't show icons**
> Currently, the mod only supports road and train networks.

**But cyclists...**
> See [#18](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/18) for some discussions. The **Encourage biking** and/or **Bike ban on sidewalks** [city/district policies](https://skylines.paradoxwikis.com/Policies) give little extra control.

**Can I block specific vehicle assets?**
> Not with TM:PE, but other mods might help:
* [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935)
* [Service Vehicle Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=934994075) or [Service Vehicles Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1632320836)
* [Improved Public Transport](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991)

**Regional vs. local trains?**
> Not at the moment, sorry.

**Annoyingly large camper vans and caravans?**
> The game treats them as normal cars, sorry.

**Differentiate between van, truck, trailer?**
> Not planned, sorry.

**Split out different industries?**
> Would cause nightmares with deliveries so not planned, sorry.

# See also

Settings:

* [[General]] - should changes take effect immediately?
* [[Overlays]] - toggle persistent overlay

Tools:

* [[Parking Restrictions]]
* [[Junction Restrictions]]