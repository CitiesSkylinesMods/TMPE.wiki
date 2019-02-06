> **LOD** means **Level of Detail**. When you zoom out, the game uses simplified LOD models and textures for assets (cims, buildings, vehicles, etc) to reduce graphics workload.

### Symptoms

* Some or all vehicle LODs have turned 'black or shiny black'
* In addition, they may become more box-like (brick-shaped)

> Busses and other large vehicles seem to be more susceptible to this issue

### Cause

It's important to note that the vehicles with 'shiny black' LODs aren't usually the problem assets, they are just symptoms of some other asset that is broken (and it doesn't even have to be the same type of vehicle).

This issue is caused by an as-yet-unknown fault in a vehicle asset, which causes other vehicle assets to exhibit 'shiny black' LODs.

### Solution

Check the list of [[Broken Vehicle Assets]] and unsubscribe any you have installed.

You have to use trial and error to find which asset is broken.

* Disable a batch of assets ([**Content Manager > Assets**](https://skylines.paradoxwikis.com/Content_Manager))
* Load a game and see if that fixed the problem
    * **Fixed?** One of those vehicles is the problem; enable one at a time until you find the one that breaks LODs
    * **Not fixed?** Enable the previous batch and disable a new batch, repeat the process above