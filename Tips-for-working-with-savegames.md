Working with large savegames can be problematic, as they can contain dozens of mods you've not used before and potentially thousands of assets you've not subscribed to.

This guide contains a few tips for dealing with that.

> Note: If you have more than one computer capable of running C:SL, check out the "Using shared Steam account" section at bottom of this guide - it's way easier. Also, I envy you.

## Using your own Steam account

This is the most common situation that most of us will have, but it's also the most painful to deal with :(

### Creating restore points

Use [Asset & Mods Configuration](https://steamcommunity.com/sharedfiles/filedetails/?id=661393399) mod to save a list of your current mods and assets prior to starting.

You can later restore to that point (I don't think it unsubscribes stuff, but it will at least disable anything you had to enable for testing).

### Disable your existing mods

Other than essentials, it's a good idea to disable as many of your existing mods as possible.

You can create another restore point after doing this to avoid having to do this again in future.

### Install auto-mod enabler

If you haven't already done so, subscribe to the [Auto-Enable Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=903285221) mod.

Enable it.

### Subscribe and enable the save

When users [[Share savegame]] with us, they will provide a URL to that save game.

You can subscribe in either of the following ways (ordered from easiest to hardest):

* **Web Browser:** Just go to the URL and click **Subscribe** (this requires your browser to be logged in to Steam, obviously)
* **Steam Overlay:** Launch C:SL, then from main menu:
    * Press **Shift + Tab** to display Steam Overlay
    * Click the "Workshop" link near the top
    * It opens as a web page and you can enter the URL at the top
* **Steam Desktop:** Post a comment somewhere (preferably somewhere out of the way; definitely not on the TMPE workshop page) with the URL, click it to go to the asset and then subscribe. Delete the URL comment afterwards.

### Bulk subscribing mods & assets

* Go in to Content Manager -> Save Games
* Find the subscribed save and click the **Subscribe All** button next to it

It may take a while to subscribe everything.

**Do NOT** click **Enable All** otherwise you will be in for a world of pain.

Note that the Auto-Mod Enabler will have enabled all the mods that you just subscribed (but not any that you already had beforehand).

### Loading Screen Mod

In LSM mod options screen:

* Disable **Load enabled assets**
* Enable **Load used assets**
* Enable **Save assets report...**

This will ensure that only assets used by the savegame get loaded, whether they are currently enabled or not, and not all the other assets from your personal subscription addiction.

Remember to revert back to whatever options you previously had after testing.

### Mods

Look through the mods list and disable anything that's not essential (eye candy stuff, sound effects, etc). The fewer mods you have enabled the better.

Note: If the player had supplied their log file, you can find a list of mods they were using in that - but it doesn't say if they are enabled or not.

### Attempt to load the save

Load the save game and see what happens. If it fails, you'll have to wade through your log file (I suggest creating a shortcut link to the file so you can easily open it from your desktop).

There's no easy way to deal with the issues that crop up, you just have to keep trying different things until it works.

## Using shared Steam account

If you have another decent computer to test on, you can create a shared Steam account to bypass all the cruft listed above.

* Set up a new Steam account on the other computer
* Family Share with your main account
* Install C:SL on the new account
* You now have a clean C:SL to test on

This way you can subscribe the save, enable everything and not worry about your existing mods and assets getting in the way. Afterwards, you can just "Unsubscribe All" from the second account to clear it back to vanilla ready for next session of savegame testing.

## Attaching debugger

If you have coding skills, you can attach a debug session to the live game and set breakpoints, etc., to see exactly what's going on under the hood. For more info see: [[Attaching Debugger to Cities Skylines]].

## Credits

Thanks to everyone who [contributed ideas](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/111) for this guide:

* krzychu124
* ntoff
* 1Tomber

And also HUGE thanks to the supplementary mods that help us test savegames on our main accounts!