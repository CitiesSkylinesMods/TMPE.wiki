> Before you start:
> * Problems with hearses? Try [[Hearses not spawning]] first.
> * Problems with busses? See: [[Troubleshooting]] (there's a section on public transport)

# Symptom

One or more of the following may be happening:

* One or more services are not spawning vehicles
* Service vehicles spawn, but quickly disappear (despawn)
* Service buildings spawn only a few vehicles, but never reach their full capacity

# Cause

There are many possible causes for this, including:

* Bad road configuration
* Insufficient service budget
* Vehicle management mods doing strange things
* Missing workshop assets
* Bad road customisation (particularly vehicle restrictions)

# Solution

Let's check TM:PE settings and customisations:

* In [[Policies and Restrictions]] settings, disable **Ban private cars and trucks on bus lanes**
    * If that fixed it, [please let us know](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/85)
* In [[Policies and Restrictions]] settings, set **[[Vehicle restriction aggression]]** to **Low**
    * If that fixed it, your [[Vehicle Restrictions]] and/or [[Speed Limits]] are the problem
* Check your [[Lane Connectors]] and [[Lane Arrows]] - can vehicles reach their destinations? ([example](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/256))
* Likewise, check any [[Traffic Lights]] - do they have 'green time' for the required route?

Still not working? Let's check game settings, mods and assets:

* Check your [service budgets](https://skylines.paradoxwikis.com/Economy#Budget):
    * A budget lower than 100% will reduce the number of vehicles that can spawn from service buildings
    * If you use [Total Autobudget](https://steamcommunity.com/sharedfiles/filedetails/?id=1541897355) mod, turn it off - it always reduces budget until there's only spare vehicle in service buildings
    * Try setting a budget of 100% (for day and night) and see if that helps
* Check configuration of any mods that limit, restrict or control service vehicle spawning
    > Common mods that can restrict vehicle spawning:
    > * [Advanced Vehicle Options (**AVO**)](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) ([older version](https://steamcommunity.com/sharedfiles/filedetails/?id=442167376)) - also, make sure you don't have _two_ versions of AVO installed at the same time; choose one and unsubscribe the other.
    > * [District Service Limit 3](https://steamcommunity.com/sharedfiles/filedetails/?id=1181352643) (check district still exists)
    > * [Service Vehicles Manager 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1632320836)
    > * [Service Vehicle Selector 2](https://steamcommunity.com/sharedfiles/filedetails/?id=934994075)
* Make sure the service has at least one vehicle it can spawn
* If you use vehicle assets from the workshop, check they are still subscribed and working
    * Sometimes asset creator deletes their asset and it will disappear from the game
* There is a bug with [Industries DLC](https://store.steampowered.com/app/715194/Cities_Skylines__Industries/) vehicles; they don't have right vehicle categories (see AVO link above for details). If you disable them without suitable replacements, your industry will suffer.
* Make sure your service buildings, and any buildings its vehicles must reach, are within 2 units (small zoning squares) of a road; if they are further away, they will not connect to the road.
* Install the [Watch It](https://steamcommunity.com/sharedfiles/filedetails/?id=1643902284) mod, and check that you have not reached any game limits

# Fixed?

If not, please let us know: [[Report a Bug]]

Something else? See: [[Troubleshooting]]