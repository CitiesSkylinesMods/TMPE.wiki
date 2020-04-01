> Verified: February 2020 - TM:PE 11.0

Solutions to some common problems are listed below.

[![Mod Checker](https://i.imgur.com/r1cot3A.png)](https://steamcommunity.com/sharedfiles/filedetails/?id=2034713132)

## Known bugs

> **If you are getting this error:**
>  
> ```
> Simulation error: Object reference not set to an instance of an object
> at TransportStationAI.IsIntercity () <0x0019f>
> ```
>  
> Use **[IsIntercity Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=2037862156) mod** to fix it for all old assets! CO are aware and will fix it in next game patch. It is due to bug in base game when it encouters old workshop assets; the mod is a temporary fix for the game bug.


We have replicated the following bugs and have temporary workarounds:

* [#277](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/277) (vanilla game bug): Vehicles despawning near recently altered roads or rails
    * Caused by a [bug in vanilla game](https://forum.paradoxplaza.com/forum/index.php?threads/cities-skylines-steam-vibrating-node-replicable-bug.1187861/) which CO are investigating
    * See: [[How to remove ghost nodes and broken nodes]]
* [#273](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/273) (vanilla game bug): Tourists unable to leave via 2-way outside connections
    * Try the [Crazy Tourists Fix](https://steamcommunity.com/sharedfiles/filedetails/?id=1759269367) mod

We are seeking more savegames / log files to try and replicate the following bug(s):

* [#244](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/244): Changing roads (adding junctions, upgrading, etc) breaks nearby transport routes.

## General

* [[How to remove workshop networks]] -- Roads, tracks, MOM, NExt2, etc.
* Mods:
    * [[Incompatible Mods]] (mods that are incompatible with TM:PE)
    * [Online list of game breaking mods](https://docs.google.com/spreadsheets/d/1mVFkj_7ij4FLzKs2QJaONNmb9Z-SRqUeG6xFGqEX1ew/htmlview)
    * [[Recommended Mod Substitutions]] -- our recommendations
* Assets:
    * Broken: [Roads](./Broken-Road-Assets), [Vehicles](./Broken-Vehicle-Assets), [Buildings](./Broken-Building-Assets), [Props](./Broken-Prop-Assets), [District Styles](./Broken-District-Styles)
    * Vehicles: [[Vehicle LODs are flashing]], [[Shiny Black Vehicle LODs]]
    * [[Notes for asset creators]], [[Vanilla capacities]]
    * Lemonster's [List of broken assets and mods](https://steamcommunity.com/sharedfiles/filedetails/?id=1814220327) (Steam Workshop Collection)
* [[How to remove ghost nodes and broken nodes]]
* [[How to move the game to a different disk drive]]

## Content manager / Mod options / Settings

* [[Subscribed mod not showing in game]]
* [[No Enable button in Content Manager]]
* [[Mods missing in Content Manager]] (also applicable to assets)
* [[TMPE mod options lost]] (the mod options screen)
* [[Road and Rail customisations lost]] (lane arrows, traffic lights, restrictions, etc.)

## Error messages

* [[boost filesystem path]]
* [[ArgumentException An element with the same key already exists in the dictionary]]
* [[ArgumentNullException Argument cannot be null]]
* **[[Could not get memory for large allocation]]** - not enough RAM or pagefile!
* [[Could not load global config System.TypeLoadException]]
* [[Could not load type TrafficManager.Geometry.Impl.SegmentGeometry]]
* **[[Could not load type TrafficManager.Traffic.Data.VehicleState]]**
* [[Exception BuildingInfo ..._Data failed]] - and also `Custom Assets: ..._Data: NetInfo missing`
* [[FileNotFoundException Could not load file or assembly 'TrafficManager']]
* [[FormatException Invalid Image Format]]
* [[GetColors() format not supported System.NotImplementedException]]
* [[InitD3D11RenderColorSurface]] (VR Device)
* [[Invalid list detected]]
* [[KeyNotFoundException The given key was not present in the dictionary]]
* **[[Object reference not set to an instance of an object]]**
    * Sometimes it might say `NullReferenceException` (same error, just logged differently)
    * See also: [[Ploppable RICO errors]]
* **[[Simulation error Array index is out of range]]**
* [[Simulation error Cannot cast from source type to destination type]]
* [[Simulation error Division by zero]]
* [[Simulation error EndDeserialize(GameAreaManager) tag mismatch]]
* [[Simulation error Object reference not set]] (`RoadBaseAI.CanEnableTrafficLights`)
* [[System.ArgumentNullException '' with 1 arguments]]
* [[System.IO.IOException]] which might be shown as:
    * `System.IO.IOException: Sharing violation`
    * `System.Reflection.TargetInvocationException`
* [[System.IO.IOException Win32 IO returned 112]]
    * On screen, you might see something like `The Mod ... [.dll files] has caused an error`
* [[System.StackOverflowException]] (also sometimes without the `System.` bit)
* [[System.Reflection.TargetInvocationException TMPE.log is denined]] - or any other `TMPE.log` error
* [[The class PropVehCount.PropVehCount could not be loaded]]

## Public transport, and Cargo trains

* [[Broken transport routes]]
* [[Busses are using weird routes]]
* [[Busses not spawning from depots]] -- may also be applicable for tracked vehicles
* [[Cims not using public transport]]
* [[Train network clogged with near-empty cargo trains]]
* [[Regional passenger trains not visiting city]]
* [Problems routing tracked vehicles](./Tracked-vehicles-not-routing-or-spawning) - trains, metros, trams, monorail
* [[Tracked vehicles not routing or spawning]] -- trains, metros, monorails, trams
* [[Transport vehicles stuck on boarding]]

## Services

* [[Hearses not Spawning]] - dead people not being collected
* [[Helicopters and trucks from wrong depots]] - eg. fire helicopter spawns from a road-based fire station, or trucks spawning from helipads

## Cims / Vehicles / Outside connections

* [[How do I turn off dummy traffic]] -- the 'fake' traffic that just drives in and out of city
* [[Outside connections not working]]
* [[Population stuck at 0]]
* [[Red cars everywhere]]
* [[Floating vehicles]]
* [[Vehicles not spawning]] -- industry, services, public transport

## Roads & Tracks

* [[Cars driving through red traffic lights]]
* [[Change which side traffic drives on]]
* [[Blue void showing near roads]] - also applies to paths, tracks, etc.
* [[Flickering blue road building guides]]
* [[Flying Trees]]
* [[Section of road becomes blue void]]
* [[Road LODs look ugly or glitching]] - can also cause massive "terrain spikes" on the map
* [[Road texture flickers, or terrain showing through roads]] - also applies to paths, tracks, etc.
* [[Roads United Core]]
* [[Toll Booths not working]]
* [[Traffic on highways not behaving properly]]
* [[Vehicles driving over medians]]
* [[Zoning not working on roads]]

## UI (User Interface)

* [[Buttons missing in asset editor]]
* [[Electricity lines and water pipes missing]]
* [[Interface text missing]] (usually on the timed traffic lights panel)
* [[Lane Arrows buttons missing arrows]]
* [[No audio]]
* [[Policies panel missing]]
* [[Road names distorted]]
* [[TMPE overlays not showing]]

## Miscellaneous Log File Stuff

* `Look rotation viewing vector is zero` - seems to be triggered by Vehicle Effects mod, doesn't seem to cause any issues but might impair performance due to log file spamming while in-game.

## Recently Fixed Bugs

These issues should now be fixed (if not, let us know):

* [[Traffic lights turning white]] - BP fixed the "More Flags" mod in August 2019
* [[Mod options screen not showing properly]]
* [[Options screen showing wrong options for selected mod]]
* [[Industry resources collection and delivery issues]]
* [[Bulldozing road causes vehicles to despawn nearby]]
* [#259](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/259): "Looking for parking" infinite loop / vehicle stuck in road looking for parking
* [#225](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/225): Lane changes at toll booths