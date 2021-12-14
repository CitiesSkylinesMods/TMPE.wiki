> Verified: December 2021 - TM:PE 11.5.2

## Overview

Use this tool to separate vehicle categories in to different lanes on your **roads** and **train tracks**.

## Usage

Choose **Vehicle Restrictions** on the [[Toolbar]]:

![Vehicle Restrictions tool](https://imgur.com/CbeZf0L.png)

> Button missing? Enable **Vehicle Restrictions** in [[Maintenance]] [[settings]].

### Applicators

**Click a road or rail segment** to edit the vehicle restrictions for each lane:

![Vehicle Restrictions](https://user-images.githubusercontent.com/1386719/146057746-56a6f2e1-28d6-4e8a-8615-9ad346b7a161.png)

> If the icons don't appear, try moving/zooming the camera closer to selected segment.

Clicking the icons toggle between **allowed** vs. **discouraged** states, for example:

|Allowed Car|Discouraged Car|
|:---:|:---:|
|![Allowed](https://imgur.com/jKzwoFH.png)|![Discouraged](https://imgur.com/idivPcu.png)|

### Shortcuts

The following shortcuts are applicable when the Vehicle Restrictions tool is active...

Selection:

* `Click a segment of road/rail` - choose segment to customise
    * Any previously selected segment will be deselected
    * You can now use basic applicators
* `Right-click anywhere` - deselect current segment
    * If no segment selected, it will exit the Vehicle Restrictions tool as if you pressed `Esc`
* `Esc` - exit Vehicle Restrictions tool
    * This returns focus to the [[Toolbar]] and enables its [[Adjust Roads]] mode.

Basic applicators:

* `Click a vehicle icon` - toggle the restriction on/off
* `Shift`+`Click a vehicle icon` - toggle restriction on/off and apply that change along the route

Camera / Overlays:

* `Mouse wheel` - zoom in or out
    * If you zoom out too far, icons may disappear
* `PageDown` - underground view
    * This also activates a simplified version of the [[Traffic Info View]]!
* `PageUp` - overground view

### Overlays

While the tool is active, summary overlays are displayed on the map. To reduce clutter, these overlays only show the restricted vehicles:

![Summary Icons](https://user-images.githubusercontent.com/1386719/146060897-4b2ffb50-e262-4fda-a5fb-bf9bd84fdc70.png)

To see the restrictions for more distant roads and rails, scroll the camera towards them. Depending on camera position, you might need to zoom in a little. You can set the transparency of overlays in [[General]] [[settings]].

When the tool is deactivated overlays will be removed. You can enable a persistent summary overlay, which is visible whenever the [[Toolbar]] is visible, in [[Overlays]] [[settings]].

### Icons

Roads:

| Icon                                       | Vehicles
| :---:                                      | ---     
| ![Bus](https://imgur.com/rLBqNbV.png)      | **Buses** - passenger, sightseeing and evacuation buses
| ![Taxi](https://imgur.com/FSWQV5Q.png)     | **Taxis**
| ![Car](https://imgur.com/ghhE9jF.png)      | **Cars**  - passenger cars and motorbikes
| ![Truck](https://imgur.com/pnJVjwt.png)    | **Trucks** - all types of industry trucks and vans
| ![Service](https://imgur.com/zzRTuHN.png)  | **Services** - all services including emergency services
| ![Emergency](https://imgur.com/zQqF8SC.png)| **Emergencies** - Vehicles responding to emergencies (active sirens)

Trains:

| Icon                                        | Vehicles
| ---                                         | ---
| ![Passenger](https://imgur.com/YSJ9RZI.png) | **Passenger Trains** - both local and regional
| ![Cargo](https://imgur.com/Mmh9nRV.png)     | **Cargo Trains** - both local and regional

### Refresh

Vehicles calculate their path before starting their journey. As a result, when you make changes to vehicle restrictions, only vehicles spawned _after_ that point will be aware of the changes.

To force a refresh, you can:

* Enable **Customisations come in to effect immediately** in [[General]] [[settings]] to force vehicles to automatically recalculate their paths when lane connectors change.
    * This may add some momentary lag on old potato computers or on big cities.
* Or use the [[Clear Traffic]] tool to remove all existing traffic from the map, leaving only newly spawned traffic that is aware of your changes. This causes less lag, but you have to do it every time.

## Notes

This tool is designed to provide fine tuning of traffic restrictions, for example:

* Prevent trucks driving through residential areas
* Make passenger trains choose a different rail track
* Stop trucks cargo using inner lane of highways
* Prevent cars and trucks from using bus lanes
    > It's better to use [[Bus Lane Restrictions]] to achieve this

Remember to provide alternate routes for vehicles, otherwise they might not be able to reach their destination.

* [[Reckless Drivers]] ignore vehicle restrictions

### How it works

* Restriction = pathfinding _penalty_
* [[Vehicle Restriction Aggression]] sets penalty magnitude
* Penalties are cumulative for a route
* Pathfinder tries to avoid incurring penalties
* If penalty is too high, and no alternative routes, the route is cancelled
    > This prevents vehicle spawning (or, if already spawned, the vehicle will despawn)

### Service Coverage

If you want to limit coverage of service buildings, use these mods instead:

* [Service Radius Adjuster](https://steamcommunity.com/sharedfiles/filedetails/?id=785237088) or [Customize It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1369729955):
    * Control the travel distance a building will service
* [District Service Limit 3.0](https://steamcommunity.com/sharedfiles/filedetails/?id=1181352643) (or similar):
    * Control which districts a building will service
    * Important: Only enable the first option in its mod settings; the others are game breaking
* [Real Time](https://steamcommunity.com/sharedfiles/filedetails/?id=1420955187):
    * Lets you control where cims shop, etc.

## FAQ

#### Does it affect framerate or cause lag?
> Yes, a little; it adds extra work for the pathfinder especially if you use the feature extensively. If that's a problem, you can disable the feature in [[Maintenance]] settings.

#### Some traffic is unexpectedly avoiding my roads
> * Check [[Lane Arrows]], [[Lane Connectors]], [[Traffic Lights]], [[Speed Limits]], and [[Settings]], all of which affect vehicle route pathfinding.
> * Fires and disasters will block roads to most traffic (emergency services can still get through).
> * [[City and District Policies]] can impose additional restrictions

#### Which city/district policies cause vehicle restrictions?
> See: [[City and District Policies]]

#### Pedestrian and cycle paths don't show icons
> Currently, this tool only supports road and train networks.

#### Can I block specific vehicle assets?
> Not with TM:PE, but other mods can control which vehicles will be spawned:
> * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935)
> * [Service Vehicle Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=934994075) or [Service Vehicles Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1632320836)
> * [Improved Public Transport](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991)

#### Cyclists?
> * No, but it's being considered, see: [Issue #18](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/18)
> * You can use [[City and District Policies]]: **Encourage biking** and/or **Bike ban on sidewalks**

#### Regional vs. local traffic?
> * No, but it's being considered, for trains, see: [Issue #158](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/158)
> * You can use [Optimised Outside Connections](https://steamcommunity.com/sharedfiles/filedetails/?id=1721492498) and/or [Advanced Outside Connection](https://steamcommunity.com/sharedfiles/filedetails/?id=2053500739) mods to reduce outside traffic
> * You can use the vanilla **Allow intercity trains** option on Passenger Station info panels
> * You can use [Intercity Bus Control](https://steamcommunity.com/sharedfiles/filedetails/?id=2499771767) to control whether normal bus stations can accept intercity buses.

#### Restrict annoyingly large camper vans and caravans?
> No, the game treats them as normal cars. 😞

#### Differentiate between van, truck, trailer?
> No, but it's being considered, see: [Issue #141](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/141).
> You can gain some control via [No Big Truck](https://steamcommunity.com/sharedfiles/filedetails/?id=2069057130) which controls what sort of buildings a big truck can visit (read description of that mod carefully).

#### Split out different industries?
> No, it would cause massive issues for industry supply chains.

## See also

[[Settings]]:

* [[General]] - should changes take effect immediately?
* [[Policies]] - should bus lanes automatically restrict cars & trucks?
* [[Overlays]] - toggle persistent overlay

[[Toolbar]]:

* [[Parking Restrictions]]
* [[Junction Restrictions]]

[Issue Tracker](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues):

* <a href="https://github.com/CitiesSkylinesMods/TMPE/labels/VEHICLE RESTRICTIONS"><img src="https://img.shields.io/github/issues/CitiesSkylinesMods/TMPE/VEHICLE RESTRICTIONS?label=VEHICLE RESTRICTIONS&logo=github" /></a>