## Symptom

You might see an error on-screen like:

```
The Mod (steam path) [CSUtil.CameraControl.dll, CSUtil.Commons.dll, TMPE.GenericGameBridge.dll,
TMPE.CitiesGameBridge.dll, TrafficManager.dll] has caused an error [ModException]
```

Or in the log file you might seen an error mentioning [[TMPE.log]] similar to this:

```
System.IO.IOException: Win32 IO returned 112. Path: ...\TMPE.log
  at System.IO.FileStream.FlushBuffer ...
```

## Cause

Your disk is full.

## Solution

Free up space on the disk where [[TMPE.log]] is stored.

The log file doesn't need much space, but Cities: Skylines certainly does - so you should free up as much space as possible by deleting unwanted files. There are plenty of disk "Cleaner" apps available that can automatically delete unnecessary files (such as temp files and localisation files) which will free several gigabytes of space.

> Note: A similar error can sometimes be caused if you incorrectly moved the game to a different drive. If you did that at some point (either at any time prior to subscribing TM:PE, or just before the error started happening, see: [[How to move the game to a different disk drive]].

## Fixed?

If not, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]