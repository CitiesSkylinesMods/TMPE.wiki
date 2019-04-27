Use this tool to discourage certain categories of vehicle from using specific roads or tracks.

> It is not designed to limit service coverage (see Notes section below for more details).

### Activate

Choose **Vehicle Restrictions** on the [[Toolbar]]:

(todo: image)

> Button missing? Enable **Vehicle Restrictions** in [[Maintenance]] settings.

### Customise

**Click** the road or rail segment you want to customise. The available restrictions will be shown on the map:

(todo: screenshot)

The following vehicle types apply to roads:

| Icon                                    | Vehicles        | Notes
| ---                                     | ---             | ---
| ![Bus](/img/bus_allowed.png)            | **Busses**      |
| ![Taxi](/img/taxi_allowed.png)          | **Taxis**       | 
| ![Car](/img/passengercar_allowed.png)   | **Cars**        | Includes motorbikes
| ![Truck](/img/cargotruck_allowed.png)   | **Trucks**      | Includes Industries DLC trucks
| ![Service](/img/service_allowed.png)    | **Services**    | All service vehicles, including emergency vehicles
| ![Emergency](/img/emergency_allowed.png)| **Emergencies** | Emergency vehicles, but only when responding to emergencies (lights flashing)

The following types apply to **train** tracks (including those at **level crossings**):

| Icon                                         | Vehicles
| ---                                          | ---
| ![Passenger](/img/passengertrain_allowed.png)| **Passenger Trains**
| ![Cargo](/img/cargotrain_allowed.png)        | **Cargo Trains**

**Click** the icons to toggle which vehicle types are allowed:

(todo: allowed / disallowed icons)

**Shift+Click** to change restrictions on all segments between two junctions.

### Deactivate

Press **Esc** or switch to any other tool when you're finished.

> The restriction icons will disappear, unless you enabled persistent [[Overlays]].

# Notes

Here's how it works under the hood:

* Restriction = pathfinding penalty
* [[Vehicle Restriction Aggression]] determines the magnitude of the penalty
* Penalties are cumulative for a route
* Pathfinder tries to avoid incurring penalties
* Pathfinder will reject route if penalty is too high
    > This prevents vehicle spawning (or, if already spawned, the vehicle will despawn)

Remember to provide alternate routes for vehicles, otherwise they might not be able to reach their destination.

If you want to limit coverage of service buildings, use these mods instead:

* [Service Radius Adjuster](https://steamcommunity.com/sharedfiles/filedetails/?id=785237088) or [Customize It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1369729955):
    * Control the travel distance a building will service
* [District Service Limit 3.0](https://steamcommunity.com/sharedfiles/filedetails/?id=1181352643) (or similar):
    * Control which districts a building will service
    * Important: Only enable the first option in its mod settings; the others are game breaking
* [Real Time](https://steamcommunity.com/sharedfiles/filedetails/?id=1420955187):
    * Lets you control where cims shop, etc.

# FAQ

**Does it affect framerate or cause lag?**
> Yes, a little; it adds extra work for the pathfinder especially if you use the feature extensively. If that's a problem, you can disable the feature in [[Maintenance]] settings.

**Why are my restrictions being ignored?**
> * [[Reckless Drivers]] ignore vehicle restrictions.
> * By default, restrictions only affect vehicles spawned after the restriction was defined. If you want existing vehicles to be updated, enable **Customisations come in to effect immediately** in [[General]] settings.
> * Restrictions are implemented as a 'pathfinding cost'; if a vehicle has no other route to a destination, it will ignore the restrictions. For more information see: [[Vehicle Restriction Aggression]].

**Some traffic is unexpectedly avoiding my roads**
> Check your [[lane arrows]], [[lane connectors]], [[traffic lights]], [[speed restrictions]], and [[settings]], all of which affect vehicle route pathfinding. Fires and disasters will block roads to most traffic. Also, check your [city/district policies](https://skylines.paradoxwikis.com/Policies):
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
> Not with TM:PE, but other mods can control which vehicles will be spawned:
> * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935)
> * [Service Vehicle Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=934994075) or [Service Vehicles Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1632320836)
> * [Improved Public Transport](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991)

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