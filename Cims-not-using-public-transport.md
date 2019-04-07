# Symptoms

* Cims aren't using public transport

# Cause

This can be caused by:

* Vehicle restrictions
* TM:PE mod settings
* Lane connections
* Timed traffic lights
* Other mods

# Solution

* In [[Policies and Restrictions]] settings, set **Vehicle restrictions aggression** to **Low**
    * Fixed? Check if [[vehicle restrictions]] aren't blocking routes
* Check other mods...
    * If you use [Ticket Price Customizer](https://steamcommunity.com/sharedfiles/filedetails/?id=1393820309) mod, disable it to see what happens
        * If public transport usage improves, the ticket prices might be too high
    * If you use any **Rebalance** mods, such as [Citizen Lifecycle Rebalance](https://steamcommunity.com/sharedfiles/filedetails/?id=654707599), disable them to see what happens
        * If public transport usage improves, either leave the mod(s) disabled or alter their settings
* By default, busses can only change one lane per node
    * You can enable [[Flexible Bus Routing]]
* Ensure [[lane connectors]] allows access to the required lanes
* If you use [[timed traffic lights]], make sure they have 'green time' for the required route

# Fixed?

If not, please [[Report a bug]]

Something else? See: [[Troubleshooting]]