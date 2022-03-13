> Verified: March 2022 - TM:PE 11.6.5.1

The version of Cities: Skylines on [EA Origin](https://www.origin.com/gbr/en-us/store/cities-skylines/cities-skylines) doesn't have Steam Workshop, so you'll need to manually download and install the mod.

## Update game

Make sure you have the latest version of the game. You can do this by turning on auto-update feature in Origin:

> ![Origin auto-update](https://user-images.githubusercontent.com/1386719/60513570-811f8280-9ccf-11e9-8f34-845aa09e0d56.png)

## Downloads

You will need to download two mods - Harmony, and TM:PE.

### Harmony

TM:PE needs the latest stable release of Harmony.

In your browser, go to the [Harmony Releases page](https://github.com/boformer/CitiesHarmony/releases) and follow the instructions there to download and install it.

The process will be similar to that of TM:PE (below), but put the files in a folder called `CitiesHarmony`.

### TM:PE

In your browser, go to [TM:PE Releases page](https://github.com/CitiesSkylinesMods/TMPE/releases).

Click the **Assets** link for the latest release and then download the **`TMPE_<verison>_STABLE.zip`** (for example: `TrafficManager_11.6.4.8_STABLE.zip`) file to your computer (ignore the `Source code` files, those are for developers).

## Extracting files

Find the `Mods` folder, usually it will be something like:

```shell
<OriginFolder>\CitiesSkylines\Files\Mods\
```

_The `<OriginFolder>` is usually found at `C:\Program Files(x86)\Origin Games`._

Next:

* In the `Mods` folder, create a subfolder - it must be called: `TrafficManager`
* Unzip the downloaded `TMPE_<version>.zip` file
* Copy the `.dll` files to the `TrafficManager` folder you just created

## Enable the mod

* Launch **Cities: Skylines**
* Choose **Main Menu > Content Manager > Mods**
* Find **TM:PE** and **Enable** it (you only need to do this once)

## Updating the mod

Because there's no Steam Workshop integration, you'll have to manually update the mod - this is particularly important after any updates to Cities: Skylines app.

To update, just download the latest version of TM:PE and copy the new `.dll` files to the `\Cities Skylines\Files\Mods\TrafficManager` folder, overwriting the old files.

Don't forget to check for updates to the Harmony mod too!