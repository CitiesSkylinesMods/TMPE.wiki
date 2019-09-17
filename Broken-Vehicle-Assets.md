> Article verified: August 2019

> If you haven't already done so, subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) - it loads maps much faster, reduces RAM consumption for better in-game performance, and fixes a load of common workshop bugs.

If you know of a broken asset that's not on the list, please let us know!!

### Vehicle LODs Turn Black

Troubleshooting guide: [[Shiny Black Vehicle LODs]]

> This is caused by assets that have [invalid texture sizes](https://steamcommunity.com/workshop/filedetails/discussion/667342976/1639789306562159404/) (their dimensions _must_ be a power of two). The [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) has option to **Check assets for errors** which will tell you if you have any assets with this issue.

* [BR 187 - BLS/Wascosa (8Cars)](https://steamcommunity.com/sharedfiles/filedetails/?id=1557982704) - possible cause of issue, asset author is investigating (June 2019)
* [Alstom Euroduplex - TGV Carmillon](https://steamcommunity.com/sharedfiles/filedetails/?id=1269154707) (and also variants with different numbers of cars) - author notified (August 2019)
* [DR 232 Demag Molten Iron](https://steamcommunity.com/sharedfiles/filedetails/?id=1377524690) (and also variants with different numbers of cars) - author notified (August 2019)
* [BR 187 - Railpool/ZACENS Oil Mixed](https://steamcommunity.com/sharedfiles/filedetails/?id=1559332186) (and also variants with different numbers of cars) - author notified (August 2019)
* [Small Boat](https://steamcommunity.com/sharedfiles/filedetails/?id=667891104) - confirmed to cause issue
* [Small Ship](https://steamcommunity.com/sharedfiles/filedetails/?id=931760630) - derived from the 'Small Boat' asset above, so possibly has the same issue
* [Taurus Cargo](https://steamcommunity.com/sharedfiles/filedetails/?id=457431411) - some mentions of this asset causing problems, but haven't been able to 100% confirm yet
* [Tobu 500 Series (3/6 Cars) "Revaty"](https://steamcommunity.com/sharedfiles/filedetails/?id=1854555434)

### Vehicle LODs Flashing:

Troubleshooting guide: [[Vehicle LODs are flashing]]

> If you still want to use the vehicle, you could try an extreme option: [Disable LODs!](https://steamcommunity.com/sharedfiles/filedetails/?id=1680642819)

* [Royal Mail Van Transit](https://steamcommunity.com/sharedfiles/filedetails/?id=1549566008)
* We'll list more as we find them

### Distorted LODs:

> If you still want to use the vehicle, you could try an extreme option: [Disable LODs!](https://steamcommunity.com/sharedfiles/filedetails/?id=1680642819)  

* [NS Mercedes Sprinter Ambulance](https://steamcommunity.com/sharedfiles/filedetails/?id=447824501)
    * Working alternative: [D3S Mercedes-Benz Sprinter NLAmbulance (W906) '2006](https://steamcommunity.com/sharedfiles/filedetails/?id=454671605)

### Bloated Assets:

> To find bloated assets, which can reduce frame rate and cause lag, use the [Mesh Info mod](https://steamcommunity.com/sharedfiles/filedetails/?id=453956891).

* [Audi TT](https://steamcommunity.com/sharedfiles/filedetails/?id=449730427) - huge LOD (1800 tris!)

### Breaks vehicle spawning:

This is due to bugs in the base game, not TM:PE. For background information, see: [Issue #317](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/317)

* [Alfa Romeo 164](https://steamcommunity.com/sharedfiles/filedetails/?id=453021816)
    * Author of this asset states the problem has been fixed
* NoMads Semi class F
    * Asset id: 450619803 (no longer in workshop)
    * Solution: Unsubscribe it
* [Red Fishing Boat](https://steamcommunity.com/sharedfiles/filedetails/?id=1107521505)
    * The boat is too fast, which seems to confuse the cargo ship AI. As a result, it blocks shipping lanes and somehow uses up all the available vehicle limit which in turn prevents other vehicles from spawning.
    * Solution: Use "Advanced Vehicle Options" mod to slow it down; if that doesn't work, unsubscribe it
* [Blue Fishing Boat](https://steamcommunity.com/sharedfiles/filedetails/?id=1107517568)
    * Same issue as the Red Fishing Boat above.
* [Tugboat](https://steamcommunity.com/sharedfiles/filedetails/?id=1107513981)
    * Same issue as the fishing boats above.
* VW Golf GTI 2010
    * Asset id: 450652597 (no longer in workshop)
    * Solution: Unsubscribe it
    * There is a [fixed version](https://steamcommunity.com/sharedfiles/filedetails/?id=456120777), but it's bloated and may cause lag or fps drop

## Tips

* The [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) has an option to **Check assets for errors** which is very useful for finding broken assets!
* To find bloated vehicle assets, which can reduce frame rate and cause lag, use the [Mesh Info mod](https://steamcommunity.com/sharedfiles/filedetails/?id=453956891).