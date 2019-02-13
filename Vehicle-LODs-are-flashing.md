> **LOD** means **Level of Detail**. When you zoom out, the game uses simplified LOD models and textures for assets (cims, buildings, vehicles, etc) to reduce graphics workload.

### Symptom

One or more of the following symptoms can occur:

1. When breaking, entire vehicle flashes
2. When turning, half (sometimes all) the vehicle flashes
3. When responding to emergencies, the vehicle flashes

> Shiny black LODs? See: [[Shiny Black Vehicle LODs]]

### Cause

This is almost always caused by the LOD texture not having the correct colours for brake lights, indicators or emergency lights.

In many cases, asset authors will use basic tools to shrink down textures, effectively resizing the texture images. This causes some blurring, which in turn can change the colours used to depict where indicators and break lights are.

When the game can't find the colours its looking for, it flashes all or part of the vehicle. This is likely done as a reminder to the asset creator to fix their LOD texture, but it seems some creators release their vehicle without realising there's a problem.

> **Asset creators:** Fix your LODs! Specifically the [**Illumination** (```_i```) and/or **Color** (```_c```) maps](https://cslmodding.info/asset/vehicle/).

If all vehicle LODs are flashing, it's likely that the game had to rescale textures. This is either due to having too many assets (their textures can't fit in VRAM) or due to user choosing low quality textures in graphics settings.

### Solution

Some, but not all, vehicles are flashing:

* Check the list of [[Broken Vehicle Assets]]
* For any other assets, unsubscribe as applicable (please let us know so we can add to our list)
* Please leave a comment on the asset workshop page so author and other users know it has a problem

> If you desperately want to use the vehicle, you could try an extreme option: [Disable LODs!](https://steamcommunity.com/sharedfiles/filedetails/?id=561888259) (You'll need a top-end graphics card for this!)

All vehicles are flashing:

* Subscribe and activate the [Loading Screen Mod](https://steamcommunity.com/workshop/filedetails/?id=667342976) - it greatly reduces RAM and VRAM consumption, especially if you have lots of assets
* If your graphics card can handle it, try medium or high quality textures in graphics settings
    * Note: If you have lots of workshop assets, this would actually make things worse!
* If all else fails, you'll have to start unsubscribing workshop assets.
    * Use the [Mesh Info](https://steamcommunity.com/sharedfiles/filedetails/?id=453956891) mod to identify the most bloated assets and unsubscribe those first!
    * Can't kick your asset addiction? [Try this technique](https://steamcommunity.com/sharedfiles/filedetails/?id=449998850)!