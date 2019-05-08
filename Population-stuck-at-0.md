# Symptom

* In a new city, houses are built but nobody moves in to them

# Cause

There can be multiple causes, including:

* Broken highway connection
* Missing mods for outside connections
* Broken station or dock assets
* Lots of other stuff...

# Solution

### Basic requirements

Make sure you have:

* Zoned residential areas
* Water supply to the houses, and sewage outlet too
* Electricity
* Ideally some services like police, ambulance and fire

### Valid connection types

Make sure there is at least one of the following outside connections allowing residents to enter your city:

* Highway
* Train
* Passenger ship
* Airport (note: not sure if residents can arrive this way)

Those things obviously need connecting to your city by road.

Note that local transport types, such as ferries, monorail and metro only work inside your city, they won't bring people in from outside.

### Outside connection bugs

1. If an outside connection is showing "no power" or "no water" notification ([example](https://steamcommunity.com/app/255710/discussions/0/2605804632895237772/)):
    * This can happen on any type of outside connection
    * Disable [Ploppable RICO](https://steamcommunity.com/sharedfiles/filedetails/?id=586012417) mod
2. If the outside connection isn't showing green arrows, it's not a functional outside connection:
    * For road connections, only highway roads can be used (use [Any Road Outside Connections](https://steamcommunity.com/sharedfiles/filedetails/?id=883332136) to overcome that limitation)
    * Ferry routes are not usable as outside connections (use ship routes instead)
    * There are limits on the number of outside connections (use [Unlimited Outside Connections](https://steamcommunity.com/sharedfiles/filedetails/?id=497033453) to overcome that limitation)

### Highways

There are two common issues with highways:

1. The connection between highway and your city roads is broken:
    * Most highways are two separate one-way roads; and incoming and an outgoing road
    * Make sure _both_ connect to your city road network
    * If in doubt, connect the two highway roads with a bit of 2-way road and see if that helps
    * Check you don't have one-way roads going the wrong way
2. Non-highway roads used for outside connections (see section on **outside connection bugs** above) 

### Trains

Common issues with trains include:

1. Stations must allow inter-city traffic
    * Click the station and on it's info panel and enable the Outside Connections option
    * If that option is not enabled, outside trains cannot stop at the station
2. The track should have an outside connection at both ends
    * This isn't strictly required, however having each end of train track be an outside connection seems to improve chances of trains appearing
3. Some workshop station assets are broken
    * A station must contain spawn points otherwise it won't work as expected
    * You can fix them with the [Spawn Points Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=820157360) mod
4. Check for one-way tracks
    * Unless you know how to properly use one-way tracks, it's best to avoid them.
    * Activate the track building tool and you'll see white arrows on any one-way tracks - replace them with 2-way tracks
5. Make sure you're using passenger train stations
    * Not cargo stations!
6. If using a multi-platform station:
    * Connect tracks to each platform
    * Outside connections tend to choose a specific platform and won't use other platforms
    * Once you see which platform is being used for outside connections, you can bulldoze the other tracks if desired

### Passenger Ships

Common issues with ships include:

1. Some workshop ship docks/harbours are broken
    * They must contain spawn points otherwise it won't work as expected
    * You can fix them with the [Spawn Points Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=820157360) mod
2. The harbour isn't connected to an outside shipping lane
    * When placing, you should see a purple line extending out in to the sea
    * If that line isn't there then the harbour isn't connected to a ship lane and no ships can use it
3. Make sure you're using passenger docks/harbours
    * Not cargo harbours
    * Not ferries (ferries only do local traffic, not outside traffic)

### Aircraft

1. When placing airports, they need to be near an air route.
2. If you've built your own airport roads (runways and taxiways), check them carefully - any error will break the Aircraft AI

### TM:PE Users

* Check your [[Vehicle Restrictions]]:
    * In [[Policies and Restrictions]] settings, set [[Vehicle Restriction Aggression]] to **Low**
    * If that works, you've blocked some routes with vehicle restrictions
* Check your [[Junction Restrictions]]:
    * Did you block pedestrian crossings near a station?
* Check your [[Lane Arrows]] and [[Lane Connectors]]:
    * Did you block off access to a lane on a road by mistake?
* Turn off [[Parking AI]]:
    * If that fixes it, please let us know: [[Report a bug]]

### Mods

* If you have any of the following mods, disable them, exit to desktop, and then try starting a new map:
    * [Adjustable Demand](https://steamcommunity.com/sharedfiles/filedetails/?id=405941263)
    * [Adjustable Demand v2](https://steamcommunity.com/sharedfiles/filedetails/?id=412168106)
    * [Configure Outside Connections' Limits](https://steamcommunity.com/sharedfiles/filedetails/?id=734025380)
    * [Demand Master](https://steamcommunity.com/sharedfiles/filedetails/?id=409776678)
    * [Infinite Demand](https://steamcommunity.com/sharedfiles/filedetails/?id=1522785644)
    * [Local Only Transport Stations](https://steamcommunity.com/sharedfiles/filedetails/?id=638786709)
    * [More Demands Configurable](https://steamcommunity.com/sharedfiles/filedetails/?id=767788339)
    * [More Outside Interaction](https://steamcommunity.com/sharedfiles/filedetails/?id=1706703944)
    * [Super Demand](https://steamcommunity.com/sharedfiles/filedetails/?id=406102887)

### Other

There are some other issues to check if none of the above has worked:

* Houses must be fully constructed before people will move in:
    * Once constructed, it can take some minutes for people to start moving in - be patient
    * Click a house and then click the routes icon in its info panel - you'll see if anyone is en route to the house
* Make sure the game isn't paused (yes, this literally happened)
* Check your outside connections are actually outside connections:
    * Subscribe [Hide It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1591417160) mod, enable it and in its settings turn off the clouds and fog so you can see the edge of the map
        * If Hide It! doesn't work for some reason, try [Clouds and Fog Toggler](https://steamcommunity.com/sharedfiles/filedetails/?id=523824395) - it causes fps drop but might work more reliably depending on what other mods you use.
    * Check that each outside connection has a little green arrow in the cyan/blue area outside the map
        * If not, it's not a functional outside connection!
* If you created your own outside connections:
    * Road: Only highway roads can be used; for other types you need [Any Road Outside Connections](https://steamcommunity.com/sharedfiles/filedetails/?id=883332136) mod
    * New connections might not work if the AIs didn't detect them
    * Save the game, exit to desktop, then reload will sometimes fix it
* Try different maps:
    * Some maps from the workshop are broken, and there's not much you can do to fix them

# Fixed?

If not, consult the internet, maybe there are some other solutions we didn't mention above.

Other issues? See: [[Troubleshooting]]