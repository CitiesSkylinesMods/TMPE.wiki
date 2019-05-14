# Symptom

One or both of the following occurs:

* TM:PE [[Settings]] (mod options) aren't getting saved or suddenly reset
* The road/rail customisations aren't getting saved or suddenly reset

# Cause

There are three known causes of these issues (note: Solutions are described later on the page)...

### Settings or customisations regularly not saving

This is usually due to having two or more versions of TM:PE subscribed at the same time, even if only one is active.

> For background information, see: [#211](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/211), [#306](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/306), [#149](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/149), [#190](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/190)

There are other causes, such as incorrectly moving Steam library to a different drive, mod conflicts, etc., however those will exhibit more obvious game stopping errors when launching the game or loading a game.

### Settings or customisations suddenly reset

If this happens it's usually a bug in recent TM:PE release, game update that TM:PE isn't yet compatible with, or conflict with mod you recently subscribed or the author recently updated.

> Example of bug in TM:PE update: [#208](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/209) and [#209](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/209)).

### Some parts of settings or customisations are not displaying

Interface issues can sometimes cause parts of mod options or customisations to disappear.

> For background information, see: [#301](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/301), [#271 (technically a release bug)](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/271)

# Solutions

### Settings or customisations regularly not saving

* Make sure you only have one version of TM:PE unsubscribed
    * Disabling others won't work; you _must_ fully unsubscribe them!
* Exit to desktop, then relaunch the game (this flushes unsubscribed mod code out of RAM)

### Settings or customisations suddenly reset

First check for recent updates:

1. In Steam client, select **Workshop** tab
2. In the sidebar, select **Subscribed Items** from the **Your Files** menu
3. On the page that appears, change **Date Subscribed** to **Date Updated** in the sidebar

That will show you what's been updated recently, with the most recent items at the top.

If TM:PE is in that list, it's likely a release bug - please let us know! [[Report a bug]]

If it's some other mod, that is likely the problem - please let the author know on their mods' workshop page.

If there's nothing obvious causing the issue, it might be a game update. Game updates are sometimes mentioned on your [Steam "myapps" page](https://store.steampowered.com/updated/myapps/), but not always. So check recent news releases, discussion forums, twitter, etc. for more information.

If there was a game update, then it is likely the cause of the bug so please let us know and we'll update TM:PE to be compatible: [[Report a bug]]

### Some parts of settings or customisations are not displaying

If it's one of these, click link and look for "Solution" section at top:

* [Blank mod options menu](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/271)
* [Options for a different mod showing in TM:PE mod options](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/271) (same cause as blank mod options)
* [Mod options overlapping](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/250)
* [Timed traffic lights pop-up panel empty](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/301)

# Fixed?

If not, please let us know: [[Report a bug]]

Other issues? See: [[Troubleshooting]]