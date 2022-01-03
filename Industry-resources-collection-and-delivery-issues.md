> Verified: January 2022 - TM:PE 11.5.2 / TM:PE 11.6

## Symptoms

One or more of these issues may occur:

* Trucks aren't collecting raw resources from extraction buildings
* Trucks aren't delivering raw resources to production buildings
* Trucks aren't spawning from industry buildings (including storage and warehouses)
* Industry vehicles not working outside central 25 Tile area

## Causes

* [Adjustable Business Consumption](https://steamcommunity.com/sharedfiles/filedetails/?id=1108715012) mod can cause problems with industry (regardless of whether you use TM:PE), in particular it can prevent trucks spawning from storage and warehouse buildings.
* [#85](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/85): "Ban cars/trucks on bus lanes" causes issues with industry
    * This is fixed in TM:PE v10.18 and above
    * The issue was caused by the **Ban private cars and trucks on bus lanes** option in [[Policies]] settings
* [#1097](https://github.com/CitiesSkylinesMods/TMPE/issues/1097): Industries vehicles not working outside central 25 Tile area
    * This is fixed in TM:PE v11.6 and above
    * It was caused by pathfinding issues outside central 25 Tile area

## Solutions

* Make sure your're using TM:PE v11.6 or later
    * At time of writing, v11.6 isn't released; use this [TEST version](https://steamcommunity.com/sharedfiles/filedetails/?id=2489276785) for now
    * Once v11.6 is fully released, be sure to switch over to the main release as it contains lots of other bug fixes
* If you use [Adjustable Business Consumption](https://steamcommunity.com/sharedfiles/filedetails/?id=1108715012) mod, disable it, exit to desktop
    * The problem should be solved next time you load your city
* If vehicles aren't spawning, see: [[Vehicles not spawning]]

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]