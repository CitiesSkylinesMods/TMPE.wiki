> Article verified: June 2019

> If you haven't already done so, subscribe and enable [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=667342976) - it loads maps much faster, reduces RAM consumption for better in-game performance, and fixes a load of common workshop bugs.

We have identified some road assets which are broken (the assets themselves are broken).

### Highways

* **[OST 3-Lane Asymmetrical Highway](https://steamcommunity.com/sharedfiles/filedetails/?id=1672230800)** - corrupt asset, breaks loading stream

### Bus Roads

Issues with bus routing or bus stops:

* **[Two Lane One-Way Car and Bus Road](https://steamcommunity.com/sharedfiles/filedetails/?id=1518295774)**
    > * [#34](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/34): When a junction is added, the lane textures swap over (bus lane looks like normal lane, normal lane looks like bus lane)

* **[Metrobus](https://steamcommunity.com/sharedfiles/filedetails/?id=1563428928)**
    > * [#30](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/30#issuecomment-461050231): Bus routes are able to cross over the median (see also: [[Vehicles Driving Over Medians]])
    > * [#34](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/34): When a junction is added, the positioning of bus lanes seems to move

* **[Six-Lane Road with Bike and Bus Lanes, Decorative Grass](https://steamcommunity.com/sharedfiles/filedetails/?id=1226063060)**
    > * Unconfirmed reports that cims can't use bus stops on this road due to the grass verge / bike lane

### Interchanges

Unsubscribe these:

* **[5 way Clover Full Capacity Final](https://steamcommunity.com/workshop/filedetails/?id=932939897)**
    > * `IndexOutOfRangeException: Array index is out of range.`

### Pedestrian networks

* **Pedestrian Suspension Bridge** (no longer in workshop; asset id: 418352365)
    > * [Very large LOD texture](https://steamcommunity.com/workshop/filedetails/discussion/667342976/1639789306562181099/) will cause problems on weak graphics cards and could cause severe degradation of other LODs