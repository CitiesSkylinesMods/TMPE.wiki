> Article verified: June 2019

# Symptom

This issue is most common on Windows for users who have tried moving the game to a different drive:

* A `System.Exception` error is shown in the game (or sometimes a `System.IO.IOException` error)
* On inspecting [your log file](./Share-your-Cities-Skylines-log-file), you find something mentioning `TMPE.log is denined`

Example log messages (folder path truncated for sake of brevity):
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

In rare cases you might get a `System.IO.IOException` with a log file showing things like:

```
System.IO.IOException: Sharing violation on path D:\SteamLibrary\steamapps\common\Cities_Skylines\Cities_Data\TMPE.log
at System.IO.FileStream..ctor (System.String path, FileMode mode, FileAccess access, FileShare share, Int32 bufferSize, Boolean anonymous, FileOptions options) [0x00000] in <filename unknown>:0 
```

# Cause

[#292](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/292): The `System.Exception` error is caused by faulty installation of the game on a different disk drive (ie. not Drive C:).

[#629](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/629): The `System.IO.IOException` error can also be caused by incorrect move of game to different drive (see solution below), but it can sometimes also be caused by running out of disk space (similar issue to [[System.IO.IOException: Win32 IO returned 112]]).

# Solution

First, check your disk drive isn't full. Check both the main disk drive (where your Operating System loads from, usually `C:` on Windows) and also the drive where the game is installed. If it's full, free up room and try again.

See: [[How to move the game to a different disk drive]]

# Fixed?

If not, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]