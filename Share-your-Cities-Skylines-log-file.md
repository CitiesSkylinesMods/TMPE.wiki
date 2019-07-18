### Why we need the log file

The log file contains detailed information about any errors that have occurred, and that helps us determine where to look in the code as a starting point in our bug-fixing investigations.

### Log file names

* Game log: `output_log.txt` (Windows) or `Player.log` (Mac / Linux)
* TM:PE: [`TMPE.log`](./TMPE.log)

If you are reporting a TM:PE problem, please share the `TMPE.log` _in addition to_ the game log. Otherwise only the game log is required.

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

Log files are too big for Steam, so you'll have to upload the file somewhere else (use **Google Drive**, **DropBox**, or some other proper file sharing site), make sure it's publicly viewable, and post the share URL in a comment.

> Do NOT put the log file on "Pastebin" (size limit is too small for log files) or "Dochub" (very difficult and slow to work with).

**In Discourse Chat**

Drag the file in to chat window to attach it. Remember to state in the chat what it's regarding otherwise it's just random log file we have no idea what for lol.

**On GitHub**

Just drag and drop your log file in to the text box in your issue ticket. Wait for it to upload, then click the green button (**Submit new issue**, if you're creating a new issue, or **Comment**, if you're posting to existing issue).

### Adding a list of mods to your log

Working out which mods you use by looking at the normal log file is a time consuming task.

**If the problem happens every time** you load the game or a save, it will help us greatly if you can do the following before sending us the log file:

1. Subscribe [Mods Listing](https://steamcommunity.com/sharedfiles/filedetails/?id=588691634) mod
    * This adds a human-readable list of your active mods to the log file
    * Without it, we have to manually check each workshop id in the log file which takes freaking ages!
2. Enable that mod in Content Manager > Mods
    * No need to change it's options, we only want it for that list of mods in the log file
3. **Reproduce the error** (so it gets logged)
4. Send the log file as described above