### Why we need the log file

The log file contains detailed information about any errors that have occurred, and that helps us determine where to look in the code as a starting point in our bug-fixing investigations.

### Log file names

We always need the game log:

* `output_log.txt` (Windows)
* `Player.log` (Mac / Linux)

A problem with TM:PE? We _also_ need your `TMPE.log` (see [[TMPE.log]] for location).

### Log file locations

Location depends on operating system...

**Windows:**

The game log is called **`output_log.txt`** and can be found at:

> ```<SteamFolder>\SteamApps\common\Cities_Skylines\Cities_Data\output_log.txt```

Note: The ```<SteamFolder>``` is _usually_ found at ```C:\Program Files (x86)\Steam```.

**Apple Mac:**

The game log is called **`Player.log`** and can be found at:

> ```Users/<username>/Library/Logs/Unity/Player.log```

**Linux:**

The game log is called **`Player.log`** and can be found at:

> ```~/.config/unity3d/Colossal Order/Cities: Skylines/Player.log```

### Sharing your log file

Where are you contacting us?

**On Steam**

Log files are too big for Steam, so you'll have to upload the file somewhere else (use [Google Drive](https://support.google.com/drive/answer/2494822?co=GENIE.Platform%3DDesktop&hl=en), [DropBox](https://help.dropbox.com/files-folders/share/view-only-access), [ZeroBin](https://zerobin.net/), or some other proper file sharing site), make sure it's publicly viewable, and post the share URL in a comment.

> **Do NOT** put the log file on "Pastebin" (size limit is too small for log files) or "Dochub" (very difficult and slow to work with).

**In Discourse Chat**

Drag the file in to chat window to attach it. Remember to state in the chat what it's regarding otherwise it's just random log file we have no idea what for lol.

**On GitHub**

Just drag and drop your log file in to the text box in your issue ticket. Wait for it to upload, then click the green button (**Submit new issue**, if you're creating a new issue, or **Comment**, if you're posting to existing issue).

### Obtaining list of mods

If you use TM:PE v11-alpha3 or above, a list of mods can be found in your [`TMPE.log`](./TMPE.log) file. In the list, an asterisk (`*`) denotes enabled mods and exclamation marks (`!`) denote mods which are known to be incompatible with TM:PE.

If you want a list of mods in your main game log, subscribe and enable the [Mods Listing](https://steamcommunity.com/sharedfiles/filedetails/?id=588691634) mod.

If you want to export a list of mods to a HTML file, you can use the [Stream It!](https://steamcommunity.com/sharedfiles/filedetails/?id=1597285962) mod.