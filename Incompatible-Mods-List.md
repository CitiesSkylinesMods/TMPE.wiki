> This page is intended for TM:PE support team who maintain the incompatible mods list.  
> If you are an end-user (subscriber), see [[Incompatible Mods]] page instead.

## Overview

TM:PE has three ways to detect mod incompatibilities:

* A pre-defined list of known incompatible mods
* Any other build of TM:PE will be treated as incompatible
* Automatic detection of code conflicts when applying code patches/redirects

This guide is for the former, the list of known incompatible mods.

The [`ModsCompatibilityChecker`](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/blob/master/TLM/TLM/Util/ModsCompatibilityChecker.cs) class loads the list of known mod incompatibilities, then compares it to the users' mod subscriptions. If incompatible mod are detected the [`IncompatibleModsPanel`](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/blob/master/TLM/TLM/UI/IncompatibleModsPanel.cs) is shown.

## File location and format

The [`incompatible_mods.txt`](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/blob/master/TLM/TLM/Resources/incompatible_mods.txt) defines the known incompatible mods.

Entries in the file specify the workshop id and mod name, separated by a semicolon `;`. For example:

```
626024868;Traffic++ V2
407335588;No Despawn Mod
```

Notes:

* Every line in the file must list a single mod
* The last line in the file must not be blank
* TM:PE is only interested in the workshop id (the number before the first semi-colon on a line)
* The mod name just helps with maintaining the file (aid human readability)

## Adding a mod to the list 

With over a million subscribers, adding a mod to the TM:PE incompatible mod list can cripple subscriptions to that mod. As such, every attempt must be made to avoid adding mods to the list.

* Create a page in the [[Troubleshooting]] guide to help users solve or work around with the issue
* Contact the mod author, to see if the situation can be resolved
* Try and identify alternative mods (or settings) that offer the same or similar functionality
    * Update the [[Recommended Mod Substitutions]] page
* Only if the mod conflict can't be resolved, add to the incompatible mods list
    * Ask yourself:
        * Does it really merit adding this mod to the list?
        * Is it really causing a big problem for us or end users?
    * If a mod is added to the list, also update the [Incompatible Mod Information](https://steamcommunity.com/workshop/filedetails/discussion/1637663252/1678063648163943780/) page on Steam

## Removing mods from the list

Don't remove a mod from the list just because it no longer exists in the workshop:

* The game does not automatically unsubscribe mods that are removed from workshop
* As such, we need to keep removed mods on the incompatible list permanently

If a mod is about to become compatible, don't remove it from the list until it both _is_ compatible and has also been updated in the workshop. Only after the workshop contains an updated (compatible) version of a mod should it be removed from the list.

## The list isn't a silver bullet

The mod checker feature can be a source of friction with the community, so we added options to [[General]] [[Settings]] that allow users to disable it completely, or ignore disabled mods. This means that mod incompatibility issues may still arise, even for known incompatible mods.

The [[Troubleshooting]] guide should always be first place to look when users report any errors or issues.

## Changes in TM:PE v11

In version 11 and above, the incompatible mod checker will always run, even if user has disabled it:

* A list of all subscribed mods is added to `TMPE.log`, showing:
    * Name and workshop ID are shown
        * `(local)` = `...\Cities_Skylines\Addons\Mods` folder
    * `!` indicates incompatible mod
    * `*` indicates enabled mod
* If duplicate instances of TM:PE are subscribed:
    * A warning panel will be shown to user even if they disabled mod checker
    * The updated mod checker now successfully detects all other TM:PE instances

As such, the `TMPE.log` is now more useful for support purposes