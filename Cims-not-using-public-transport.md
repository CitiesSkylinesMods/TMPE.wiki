# Symptoms

* Cims aren't using public transport
* Specifically:
    * Vehicles are working fine and going between stops,
    * But cims aren't waiting at the stops; they're not using the transport service, or only a very small number use it.

> Vehicles not spawning, or problems routing? See:
>  
> * [[Busses not spawning from depots]]
> * [[Tracked vehicles not routing or spawning]] -- metros, trains, trams, monorail

# Cause

This can be caused by:

* Problems with the stops or route
* Mod-related issues

# Solutions

### Roads:

* Highways and some other roads don't have pedestrian pavements = pedestrians can't use them
    * There might be some alternate highways in the workshop that have pavements?
* Elevated roads generally do not support 'stops' on transport routes
    * [Elevated Stops Enabler](https://steamcommunity.com/sharedfiles/filedetails/?id=634913093) removes that limitation

### Transport buildings:

> Train stations, bus depots, harbours, airports, metro entrances, etc...

* They must be within 2 zoning tiles of a road to connect to the road
* If the road has no pavement, pedestrians can't access the building and thus won't use the transport
* Some workshop assets are broken
    * Some are missing spawn points where cims enter and leave the building
    * Use [Spawn Points Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=820157360) to solve that issue

### Vehicles

* Check passenger capacity of vehicles using Advanced Vehicle Options mod, and compare with [[Vanilla Capacities]]
* A much larger capacity than vanilla can confuse the transport AIs and they do all sorts of weird things
    > Example: For busses and trains they'll often get "stuck" when cims try to board the vehicle
* A smaller capacity is generally not a problem as far as we can tell, although sometimes the AI might overfill a vehicle
    > Example: If you had a small transit van bus with a capacity of 12, the game will put up to 15 people in it - but other than things work normally

### Converter mods:

* If you use 'Converter' mods to change transport type of buildings or vehicles, check the settings:
    > Example: Did you convert stations to metro stations for use with Metro Overhaul Mod (MOM) and then later remove the MOM mod?
    >  
    > Example: Did you convert some trains to trams and then later disable the Snowfall DLC?

### Traffic Manager: President Edition:

* In [[Policies and Restrictions]] settings, set **Vehicle restrictions aggression** to **Low** - if that works, your vehicle restrictions are causing the problem.
* Check your [[Junction Restrictions]] - in particular, disabled pedestrian crossings can sometimes [confuse the pathfinder](https://github.com/VictorPhilipp/Cities-Skylines-Traffic-Manager-President-Edition/issues/168)

### [Metro Overhaul Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433) (MOM) users:

* Make sure your metro stations are _shorter_ than 192 meters long (try default 144m)
* If they are longer it sometimes breaks the AI and cims will stop using the station
* Check any pedestrian path connections that might be needed for the station
* If problems persist with MOM, contact the author of MOM

### Other mods

* [Ticket Price Customizer](https://steamcommunity.com/sharedfiles/filedetails/?id=1393820309) mod?
    * Disable it to see what happens
    * If public transport usage improves, the ticket prices might be too high
* **Rebalance** mods:
    * Some mods change the public transport preferences of cims
    > Example: [Resident Travel Rebalance](https://steamcommunity.com/sharedfiles/filedetails/?id=541673195)
    * Disable them to see what happens
    * If public transport usage improves, either leave the mod(s) disabled or alter their settings (they often define how likely cims are to use Public Transport)

# Fixed?

If not, and you feel it's an issue with TM:PE, please let us know: [[Report a bug]]

Something else? See: [[Troubleshooting]]