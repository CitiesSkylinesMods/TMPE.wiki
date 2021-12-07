> Article Under Construction (roadsigns-default.svg link pending)

This guide explains how to create new country-specific themes for the speed limit icons shown in TM:PE Speed Limits tool and persistent overlays.

* We use **200x200 px** size for road signs. Rectangular shapes are allowed, for example Canadian and US signs are rectangular.
* File formats:
    * For best results, send us vector images; use [Inkscape](https://inkscape.org/) (free open source vector editor). See [`roadsigns-default.svg`](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/RoadDefaults/roadsigns-default.svg) for an example.
    * Alternatively, send us PNG files. For exmaples of round signs see [UK theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_UK), for rectangular signs see [USA theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_US).
    * You can find all existing themes in our [source repository](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits). 
* We require an icon for each of the speeds supported by TM:PE, named accordingly:
    * `0.png` denotes "unlimited speed" which is usually a circle with a dash across it (in most countries); in-game it's often used on rail networks
    * For **miles per hour**, the signs come in **5..90** range, named like `5.png`, `10.png`, .. `90.png` in steps of 5 MPH.
    * For **kilometres per hour**, the signs come in **5..140** range, named like `5.png`, `10.png`, .. `140.png` in steps of 5 km/h.
* A theme can be marked as supporting MPH or km/h, or both if applicable.

Once you've made your icons, compress them in a zip file (in recent versions of Windows, you can select the files, right-click and choose `Send To` > `Compressed (Zipped) Folder`). Next, either [create a translation issue](https://github.com/CitiesSkylinesMods/TMPE/issues/new/choose) and drag the `.zip` file in to the message box, or get in touch with us via our [Discord chat](https://discord.gg/faKUnST) if you need any help.