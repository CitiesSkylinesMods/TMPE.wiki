# Symptoms

* Cims aren't using public transport
* Specifically:
    * Vehicles are working fine and going between stops,
    * But cims aren't waiting at the stops; they're not using the transport service.

> Vehicles not spawning, or problems routing? See:
>  
> * [[Busses not spawning from depots]]
> * [[Tracked vehicles not routing or spawning]] -- metros, trains, trams, monorail

# Cause

This can be caused by:

* Problems with the stops or route
* Mod-related issues

# Solution

* Can pedestrians reach stops?
    * Highways and some other roads don't have pedestrian pavements
    * For buildings, such as transport hubs or ferries, etc., remember they need to be within 2 zoning squares of a road to connect to the road
    * TM:PE only: In [[Policies and Restrictions]] settings, set **Vehicle restrictions aggression** to **Low** - if that works, your vehicle restrictions are causing the problem.
* Some stations don't have spawn points:
    * Try the [Spawn Points Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=820157360) mod
* Metro Overhaul Mod:
    * Metro station should be _smaller_ than 192 meters long (try 144m to see if that works).
* Check mods:
    * [Ticket Price Customizer](https://steamcommunity.com/sharedfiles/filedetails/?id=1393820309) mod?
        * Disable it to see what happens
        * If public transport usage improves, the ticket prices might be too high
    * **Rebalance** mods, such as [Citizen Lifecycle Rebalance](https://steamcommunity.com/sharedfiles/filedetails/?id=654707599)?
        * Disable them to see what happens
        * If public transport usage improves, either leave the mod(s) disabled or alter their settings (they often define how likely cims are to use Public Transport)
    * [Metro Overhaul Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433) (MOM)?
        * Make sure your metro stations are less than 192 meters long
        * If they are longer it seems to break something in the MOM AIs

# Fixed?

If not, and you feel it's an issue with TM:PE, please let us know: [[Report a bug]]

Something else? See: [[Troubleshooting]]