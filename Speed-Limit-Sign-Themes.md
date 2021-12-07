> Article Under Construction

This guide explains how to create new country-specific themes for the speed limit icons shown in TM:PE Speed Limits tool and persistent overlays.

We require an icon for each of the speeds supported by TM:PE, named accordingly:

* `0.png` denotes "unlimited speed" which is represented by a circle with a dash across it (in most countries)
* `10.png`, `15.png`, .. `90.png` are the signs for each supported speed between 10 and 90, in steps of 5 km/h or MPH.

You can find the existing speed limit signs in our [code repository](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits). Ideally download one of the `.png` files to use as a template; for round signs use [UK theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_UK), for rectangular use [USA theme](https://github.com/CitiesSkylinesMods/TMPE/tree/master/TLM/TLM/Resources/SpeedLimits/Mph_US).

Once you've made your icons, compress them in a zip file (in recent versions of Windows, you can select the files, right-click and choose `Send To` > `Compressed (Zipped) Folder`). Next, either [create a translation issue](https://github.com/CitiesSkylinesMods/TMPE/issues/new/choose) and drag the `.zip` file in to the message box, or get in touch with us via our [Discord chat](https://discord.gg/faKUnST) if you need any help.