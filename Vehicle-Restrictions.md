> Verified: February 2020 - TM:PE 11.0

## Overview

Use this tool to discourage certain categories of vehicle from using specific roads or tracks.

> It is _not_ designed to limit service coverage (see [Service Coverage](./Vehicle-Restrictions#service-coverage)).

## Usage

### Activate

Choose **Vehicle Restrictions** on the [[Toolbar]]:

![Vehicle Restrictions tool](https://imgur.com/CbeZf0L.png)

> Button missing? Enable **Vehicle Restrictions** in [[Maintenance]] settings.

### Overlays

While the tool is active, summary overlays are displayed on the map. To reduce clutter, these overlays only show where changes have been made.

(todo: image)

When the tool is deactivated, the summary overlays will be removed. If you want to keep them visible while the [[Toolbar]] is visible, including when other tools are active, you can make them persistent via [[Overlays]] [[settings]].

When editing a road, icons for all vehicles will appear, for each lane...

### Apply

**Click** the road or rail segment you want to customise to display the full set of vehicle icons:

(todo: screenshot)

A row of vehicle icons will be shown for each lane of the road or rail segment:

* **Green outline:** The vehicle is allowed
* **Red outline and strike:** The vehicle is banned

To change a restriction, just **click the icon** to toggle its current state.

### Shortcuts

While editing a road or rail segment:

* **Shift+Click an icon** to apply the change to all segments up to the next junction or dead end

### Icons

**Roads:**

| Allow                                      | Vehicles
| :---:                                      | ---     
| ![Bus](https://imgur.com/rLBqNbV.png)      | **Buses** - passenger, sightseeing and evacuation buses
| ![Taxi](https://imgur.com/FSWQV5Q.png)     | **Taxis**
| ![Car](https://imgur.com/ghhE9jF.png)      | **Cars**  - passenger cars and motorbikes
| ![Truck](https://imgur.com/pnJVjwt.png)    | **Trucks** - all types of industry trucks
| ![Service](https://imgur.com/zzRTuHN.png)  | **Services** - all services including emergency services
| ![Emergency](https://imgur.com/zQqF8SC.png)| **Emergencies** - Emergency vehicles with active sirens

**Trains:**

| Icon                                        | Vehicles
| ---                                         | ---
| ![Passenger](https://imgur.com/YSJ9RZI.png) | **Passenger Trains**
| ![Cargo](https://imgur.com/Mmh9nRV.png)     | **Cargo Trains**

### Refresh

When you change vehicle restrictions, the new restrictions will only apply to vehicles spawned _after_ that point.

If you want existing vehicles take account of the new restrictions as soon as they are applied, enable **Customisations come in to effect immediately** in [[General]] [[settings]].

Alternatively, you can use the [[Clear Traffic]] tool to remove all existing traffic from the map, leaving only newly spawned traffic that is aware of your changes.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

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
> * Check [[lane arrows]], [[lane connectors]], [[traffic lights]], [[speed restrictions]], and [[settings]], all of which affect vehicle route pathfinding.
> * Fires and disasters will block roads to most traffic.
> * Some [city & district policies](https://skylines.paradoxwikis.com/Policies) add vehicle restrictions...

#### Which city/district policies cause vehicle restrictions?
> * **Bike ban on sidewalks:**
>     * Cyclists can no longer use sidewalks; they can only use dedicated cycle lanes/paths
> * **Combustion engine ban:**
>     * Non-electric cars are banned unless the area is their source or destination
> * **Encourage biking:**
>     * Cims living in the area prefer cycling
> * **Electric cars:**
>     * Cims living in area switch to Electric Vehicles
> * **Heavy traffic ban:**
>     * Cargo trucks cannot drive in the area
>     * Does not affect highway roads
>     * Policy is ignored if set at city level
> * **Old town:**
>     * Only residents and businesses can drive in the area

#### Pedestrian and cycle paths don't show icons
> Currently, the mod only supports road and train networks.

#### Can I block specific vehicle assets?
> Not with TM:PE, but other mods can control which vehicles will be spawned:
> * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935)
> * [Service Vehicle Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=934994075) or [Service Vehicles Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1632320836)
> * [Improved Public Transport](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991)

#### Cyclists?
> * It is being considered, see: [#18](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/18)
> * **Encourage biking** and/or **Bike ban on sidewalks** [city/district policies](https://skylines.paradoxwikis.com/Policies) provide some control.

#### Regional vs. local traffic?
> * It is being considered, for trains, see: [#158](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/158)
> * Passenger stations have an "Allow intercity trains" option (on station info panel)

#### Annoyingly large camper vans and caravans?
> No, the game treats them as normal cars. 😞

#### Differentiate between van, truck, trailer?
> It is being considered, see: [#141](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/141).

#### Split out different industries?
> No, it would cause massive issues for industry supply chains.

## See also

[[Settings]]:

* [[General]] - should changes take effect immediately?
* [[Overlays]] - toggle persistent overlay

[[Tools]]:

* [[Parking Restrictions]]
* [[Junction Restrictions]]