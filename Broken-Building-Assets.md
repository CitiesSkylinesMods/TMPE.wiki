The following assets cause game breaking bugs:

* [Bumpa's Motel (Ploppable, 2x4)](https://steamcommunity.com/sharedfiles/filedetails/?id=451397681) - `BrokenAssetException` (LOD has too many vertices)
* [Bumpa's Motel (Growable, 4x4)](https://steamcommunity.com/sharedfiles/filedetails/?id=451400763) - `System.IO.EndOfStreamException`
* [Dump National Hotel](https://steamcommunity.com/sharedfiles/filedetails/?id=527008015) - `System.NullReferenceException`
    * Asset author states that this require After Dark and also PloppableRICO.
* [Eurocorner 11 L3 3x3](https://steamcommunity.com/sharedfiles/filedetails/?id=804986196) - `System.BadImageFormatException`
* [regency_corner_restaurant](https://steamcommunity.com/sharedfiles/filedetails/?id=1122848011) - `System.FormatException`
* [Small Hanger no Reqs](https://steamcommunity.com/sharedfiles/filedetails/?id=438937962) - `System.IO.InvalidDataException`

The following assets cause minor issues:

* [American Eclectic 8A L3 4x2](https://steamcommunity.com/sharedfiles/filedetails/?id=652166164):
    * Growable building is larger than it's defined footprint
    * If there are roads (or anything else) behind the building, its back garden will cover them when the building spawns
    * There also seems to be an issue that prevents the building levelling up (max level 3)

To find bloated building assets, which can reduce frame rate and cause lag, use the [Mesh Info mod](https://steamcommunity.com/sharedfiles/filedetails/?id=453956891).