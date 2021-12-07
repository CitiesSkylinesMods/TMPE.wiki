> Article Under Construction

This guide explains how to create new country-specific themes for the speed limit icons shown in TM:PE Speed Limits tool and persistent overlays.

* We use 200x200 px size for road signs, rectangular shapes are allowed, for example Canadian and US signs are rectangular.
* If you have the ability and inspiration, you can create road signs in Inkscape (free open source vector editor) and provide that, we will export and take it from there. You can see example of such file in `TLM/TLM/Resources/SpeedLimits/RoadDefaults/roadsigns-default.svg`. Otherwise you will need to edit and create road sign files as follows:
* We require an icon for each of the speeds supported by TM:PE, named accordingly:
  * `0.png` denotes "unlimited speed" which is represented by a circle with a dash across it (in most countries)
  * For themes supporting miles per hour, the signs come in 5..90 range, named like `10.png`, `15.png`, .. `90.png` in steps of 5 MPH.
  * For themes supporting kilometres per hour, the signs come in 5..140 range, named like `10.png`, `15.png`, .. `140.png` in steps of 5 km/h.
* A theme can be marked as supporting MPH, km/h or both, if it makes any cultural sense.

You can find the existing speed limit signs in our [code repository](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits). Ideally download one of the `.png` files to use as a template; for round signs use [UK theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_UK), for rectangular use [USA theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_US).

Once you've made your icons, compress them in a zip file (in recent versions of Windows, you can select the files, right-click and choose `Send To` > `Compressed (Zipped) Folder`). Next, either [create a translation issue](https://github.com/CitiesSkylinesMods/TMPE/issues/new/choose) and drag the `.zip` file in to the message box, or get in touch with us via our [Discord chat](https://discord.gg/faKUnST) if you need any help.