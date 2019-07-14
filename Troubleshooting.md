> Article verified: June 2019

Solutions to some common problems are listed below.

### Known bugs

> ## UPDATE (June 2019)
> If you are seeing vehicles despawn after updating your roads or rails, it's caused by a ["vibrating nodes" bug in the base game](https://forum.paradoxplaza.com/forum/index.php?threads/cities-skylines-steam-vibrating-node-replicable-bug.1187861/).
>  
> We are tracking this issue here:
>  
> * [#277](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/277) (vanilla game bug): Vehicles despawning after altering nearby roads/tracks
>  
> Subscribe and enable the [Broken Nodes Detector](https://steamcommunity.com/sharedfiles/filedetails/?id=1777173984) mod. It will find and highlight the broken nodes on the map. Read the mod description page for more details.
>  
> Once you find a broken node, either move it (with Move It mod) or bulldoze it. Vehicles should then stop despawning. Repeat the process each time you notice the vehicle despawn problem.

We have replicated the following bugs and have temporary workarounds:

* [#259](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/259): "Looking for parking" infinite loop / vehicle stuck in road looking for parking
    * Scheduled to fix in next release, v10.21
* [#273](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/273) (vanilla game bug): Tourists unable to leave via 2-way outside connections
    * Try the [Crazy Tourists Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=1759269367) mod
* [#225](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/225): Lane changes at toll booths
    * Scheduled to fix in next release, v10.21
* See also: Recently fixed bugs at bottom of the page

We have not yet been able to replicate the following bugs, and are seeking more feedback from users:

* [#244](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/244): Changing roads (adding junctions, upgrading, etc) breaks nearby transport routes - it's possible this is related to the "vibrating nodes" issue mentioned in the panel above.

### Mods and Assets

* [[How to remove workshop networks]] -- Roads, tracks, MOM, NEXT, etc.
* Mods:
    * [[Incompatible Mods]], [Online list of broken mods](https://docs.google.com/spreadsheets/d/1mVFkj_7ij4FLzKs2QJaONNmb9Z-SRqUeG6xFGqEX1ew/htmlview)
    * [[Recommended Mod Substitutions]]
* Assets:
    * Broken: [Roads](./Broken-Road-Assets), [Vehicles](./Broken-Vehicle-Assets), [Buildings](./Broken-Building-Assets), [Props](./Broken-Prop-Assets)
    * Vehicles: [[Vehicle LODs are flashing]], [[Shiny Black Vehicle LODs]]
    * [[Notes for asset creators]], [[Vanilla capacities]]
* [[How to move the game to a different disk drive]]

### Content manager / Mod Options

* [[Subscribed mod not showing in game]]
* [[Mods missing in Content Manager]] (also applicable to assets)
* [[Settings not copied from old TMPE]]

### Errors

* [[Customisations or settings lost]]
* [[ArgumentNullException: Argument cannot be null]]
* [[FileNotFoundException: Could not load file or assembly 'TrafficManager']]
* [[GetColors(): format not supported System.NotImplementedException]]
* [[Object reference not set to an instance of an object]]
* [[Simulation error: Array index is out of range]]
* [[Simulation error: Object reference not set]] (`RoadBaseAI.CanEnableTrafficLights`)
* [[System.StackOverflowException]]
* [[System.ArgumentNullException: '' with 1 arguments]]
* [[System.Reflection.TargetInvocationException: ... TMPE.log is denined]]

### Public transport

* [[Broken transport routes]]
* [[Busses are using weird routes]]
* [Problems routing tracked vehicles](./Tracked-vehicles-not-routing-or-spawning) - trains, metros, trams, monorail
* [[Cims not using public transport]]
* [[Transport vehicles stuck on boarding]]

### Cims / Vehicles / Outside connections

* [[Busses not spawning from depots]] -- may also be applicable for tracked vehicles
* [[How do I turn off dummy traffic]] -- the 'fake' traffic that just drives in and out of city
* [[Outside connections not working]]
* [[Population stuck at 0]]
* [[Red cars everywhere]]
* [[Tracked vehicles not routing or spawning]] -- trains, metros, monorails, trams
* [[Vehicles not spawning]] -- industry, services, public transport

### Roads

* [[Cars driving through red traffic lights]]
* [[Change which side traffic drives on]]
* [[Blue void showing near roads]] - also applies to paths, tracks, etc.
* [[Road LODs look ugly or glitching]] - can also cause massive "terrain spikes" on the map
* [[Road texture flickers, or terrain showing through roads]] - also applies to paths, tracks, etc.
* [[Toll Booths not working]]
* [[Traffic on highways not behaving properly]]
* [[Vehicles driving over medians]]
* [[Zoning not working on roads]]

### UI (User Interface)

* [[Interface text missing]] (usually on the timed traffic lights panel)
* [[No audio]]
* [[Policies panel missing]]
* [[Road names distorted]]
* [[Traffic lights turning white]]

### Recently Fixed Bugs

These issues should now be fixed (if not, let us know):

* [[Mod options screen not showing properly]]
* [[Options screen showing wrong options for selected mod]]
* [[Industry resources collection and delivery issues]]
* [[Bulldozing road causes vehicles to despawn nearby]]