# Symptom

This issue is most common on Windows for users who have tried moving the game to a different drive:

* A `System.Exception` error is shown in the game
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

# Cause

[#292](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/292): This is caused by faulty installation of the game on a different disk drive (ie. not Drive C:).

# Solution

> Thanks to FireController for this solution!

1. Backup your save games
   * Usually found at `C:\Users\<your_username>\AppData\Local\Colossal Order\Cities_Skylines\Saves`
   * Alternatively, you can save them to [Steam Cloud](https://steamcommunity.com/app/255710/discussions/0/405693392924366177)
2. Reinstall Steam desktop
3. Follow this guide: [Moving a Steam Installation and Games](https://support.steampowered.com/kb_article.php?ref=7418-YUBN-8129)
    * This will ensure you properly move Steam and Games to a new drive
    * Simply copying stuff over won't work, you have to do the correct procedure linked above
4. Reinstall Cities: Skylines
    * Restore your savegames

# Fixed?

If not, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]