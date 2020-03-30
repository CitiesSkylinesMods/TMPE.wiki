> Article verified: February 2020 - TM:PE 11.1.0

## Symptom

This issue is most common on Windows for users who have tried moving the game to a different drive:

* A `System.Exception` error is shown in the game (or sometimes a `System.IO.IOException` error)
* On inspecting [your log file](./Share-your-Cities-Skylines-log-file), you find something mentioning `TMPE.log is denined`

Example log messages (folder path truncated for sake of brevity):

```
System.IO.IOException: Sharing violation on path D:\SteamLibrary\steamapps\common\Cities_Skylines\Cities_Data\TMPE.log
at System.IO.FileStream..ctor (System.String path, FileMode mode, FileAccess access, FileShare share, Int32 bufferSize, Boolean anonymous, FileOptions options) [0x00000] in <filename unknown>:0 
```

or: 

```
System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. --->
System.TypeInitializationException: An exception was thrown by the type initializer for TrafficManager.State.GlobalConfig --->
System.UnauthorizedAccessException: Access to the path "...\Steam\steamapps\common\Cities_Skylines\Cities_Data\TMPE.log" is denied.
```

or:

```
System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. --->
System.UnauthorizedAccessException: Access to the path "...\Steam\steamapps\common\Cities_Skylines\Cities_Data\TMPE.log" is denied.
```

or:

```
System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> System.TypeInitializationException: An exception was thrown by the type initializer for TrafficManager.State.GlobalConfig ---> System.UnauthorizedAccessException: Access to the path "/private/var/folders/wr/r9rjlbbd0qjdg71y5p6j6bth0000gn/T/AppTranslocation/1581B0BD-2580-4181-83DD-A50DC144E330/d/Cities.app/Contents/TMPE.log"
```

Note: A similar error, [[System.IO.IOException Win32 IO returned 112]], is caused by running out of disk space.

## Cause

[#292](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/292): The `System.Exception` error is caused by **faulty installation of the game on a different disk drive** (ie. not Drive C:).

[#629](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/629): The `System.IO.IOException` error can also be caused by **incorrect move of game to different drive** (see solution below)

[#802](https://github.com/CitiesSkylinesMods/TMPE/issues/802): The `System.Reflection.TargetInvocationException` error is caused by insufficient access rights to the folder where the log is being created.

## Solution

First, check your disk drive isn't full. Check both the main disk drive (where your Operating System loads from, usually `C:` on Windows) and also the drive where the game is installed. If it's full, free up space and try again.

If it's still not working...

* Try running Cities.exe (or Cities.app on Macs) as Administrator user.
* [Refresh Steam Files](https://support.steampowered.com/kb_article.php?ref=3134-TIAL-4638)
* [Verify Game Cache](https://support.steampowered.com/kb_article.php?ref=2037-QEUH-3335)
* You might need to [Change Download Region](https://support.steampowered.com/kb_article.php?ref=9498-WPDF-3220)
* Did you install / move game to different drive? See: [[How to move the game to a different disk drive]]

## Fixed?

If not, and the error mentions `TMPE.log`, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]