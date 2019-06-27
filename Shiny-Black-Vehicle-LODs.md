> Article verified: June 2019

# Symptoms

> **LOD** means **Level of Detail**. When you zoom out, the game uses simplified LOD models and textures for assets (cims, buildings, vehicles, etc) to reduce graphics workload.

* Some or all vehicle LODs have turned 'black or shiny black'
* In addition, they may become more box-like (brick-shaped)
* Busses and other large vehicles seem to be more susceptible to this issue

# Cause

> Some users are completely unaffected by this issue. It seems to be most prevalent on older computers with weak graphics cards, but that's just a hunch. Just because other users claim an asset is working isn't a guarantee that it will work on your computer.

The vehicles with 'shiny black' LODs aren't usually the problem assets; they are symptoms of some other broken asset that (and it doesn't even have to be the same type of vehicle).

The problem is caused by an as-yet-unknown fault in a vehicle asset, which causes other vehicle assets to exhibit 'shiny black LODs'.

# Solution

Hopefully it's an asset we know about:

* Unsubscribe any [[Broken Vehicle Assets]]
* Quit the game (to desktop)
* Relaunch the game and see if it's fixed

Still having problems? You'll have to use a [process of elimination](https://en.wikipedia.org/wiki/Process_of_elimination) to find the broken asset:

* If game is running, exit to desktop
* Launch the Cities: Skylines app
* Disable a batch of assets ([**Main Menu > Content Manager > Assets**](https://skylines.paradoxwikis.com/Content_Manager))
* Load a savegame - any better?
    * **Fixed?** One of the disabled vehicles is the problem; enable one at a time until you find the one that breaks LODs
    * **Not fixed?** Enable the previous batch, then disable a new batch, and repeat the process (yeah, it's a pain)

If you find a broken asset, please, PLEASE, let us know! We'll add it to our list.

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]