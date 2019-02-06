> **LOD** means **Level of Detail**. When you zoom out, the game uses simplified LOD models and textures for assets (cims, buildings, vehicles, etc) to reduce graphics workload.

### Symptoms

One or more of the following symptoms can occur:

1. When breaking, entire vehicle flashes
2. When turning, half (sometimes all) the vehicle flashes
3. When responding to emergencies, the vehicle flashes
4. All vehicles flash on turning, breaking or responding to emergencies

> Shiny black LODs? See: [[Shiny Black Vehicle LODs]]

### Causes

**Symptoms 1, 2 and 3:**

This is almost always caused by the LOD texture not having the correct colours for brake lights or indicators.

In many cases, asset authors will use basic tools to shrink down textures, effectively resizing the texture images. This causes some blurring, which in turn can change the colours used to depict where indicators and break lights are.

When the game can't find the colours its looking for, it flashes all or part of the vehicle. This is likely done as a reminder to the asset creator to fix their LOD texture, but it seems some creators release their vehicle without realising there's a problem.

**Symptom 4:**

If all vehicle LODS are flashing, it's likely that the game had to rescale textures to fit everything in your graphics RAM (VRAM).

It can also be caused by low quality setting in the games' graphics settings screen.

### How to fix

**Symptoms 1, 2, and 3:**

* **Users:** Unsubscribe the asset, and leave a note on the asset authors workshop page so they and others know there is a LOD problem
* **Asset creators:** Fix your LODs! Specifically the [**Illumination** (```_i```) and/or **Color** (```_c```) maps](https://cslmodding.info/asset/vehicle/).

**Symptom 4:**

* If your graphics card can handle it, try medium or high quality textures in graphics settings
    * Note: If you have too many assets, this would actually make things worse
* You'll have to unsubscribe some assets (and maybe even mods if they include large image textures) to reduce the amount of VRAM being used. [Kick your subscription addiction](https://steamcommunity.com/sharedfiles/filedetails/?id=449998850)!