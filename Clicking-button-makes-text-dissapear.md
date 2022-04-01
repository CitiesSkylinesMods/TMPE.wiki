## Symptom

* Clicking a button makes some or all text disappear
* This could occur in any mod, for example TM:PE or Intersection Marking Tool.

Example (note the text in the game toolbar strip at bottom of screen):

![example](https://i.imgur.com/BbSbQRQ.gif)

## Cause

This is caused by **Custom Font Manager** in the [FPS Booster](https://steamcommunity.com/sharedfiles/filedetails/?id=2105755179) mod.

## Solution

Disable the **Custom Font Manager** in the FPS Booster mod options.

## Fixed?

If not, check if you have any other mods that alter fonts. The issue is due to the game trying to render text from a blank font sprite sheet.

Other issues? See: [[Troubleshooting]]