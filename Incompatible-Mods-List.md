> This page is intended for TM:PE support team who maintain the incompatible mods list.  
> If you are an end-user (subscriber), see [[Incompatible Mods]] page instead.

## Overview

TM:PE has a feature which allows it to detect mods which are known to be incompatible based on a pre-defined list bundled with TM:PE. When the game starts, or when TM:PE is enabled in Content Manager, the list will be scanned; if of those mods are found, a dialog is shown allowing users to unsubscribe them.

In addition, TM:PE will treat any other versions of TM:PE - both workshop and local - as incompatible due to the static classes issue (see [Issue #211](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/211) and [PR #333](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/pull/333) for details).

> Note: TM:PE is also able to detect "unknown" incompatible mods based on code patch/redirect conflicts. It will attempt to identify the conflicting mods where possible, and display a warning to users that some aspects of TM:PE might not work as a result. Additional detail will usually be output to the `TMPE.log` file and/or the game log file (`output_log.txt` or `Player.log` ).

## Adding a mod

With over a million subscribers, adding a mod to the TM:PE incompatible mod list can cripple subscriptions to that mod. As such, every attempt should be made to avoid adding mods to the list.

* Create a page in the [[Troubleshooting]] guide to help users solve or work around with the issue
* Contact the mod author, to see if the situation can be resolved
* Try and identify alternative mods (or settings) that offer the same or similar functionality
    * Update the [[Recommended Mod Substitutions]] page
* Only if the mod conflict can't be resolved, add to the incompatible mods list (see below)
    * Update the [Incompatible Mod Information](https://steamcommunity.com/workshop/filedetails/discussion/1637663252/1678063648163943780/) page on Steam

## File location and format

The list of mods is defined in [`incompatible_mods.txt`](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/blob/master/TLM/TLM/Resources/incompatible_mods.txt).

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

## Removing mods from the list

Don't remove a mod from the list just because it no longer exists in the workshop:

* The game does not automatically unsubscribe mods that are removed from workshop
* As such, we need to keep removed mods on the incompatible list permanently

If a mod is about to become compatible, don't remove it from the list until it both _is_ compatible and has also been updated in the workshop. Only after the workshop contains an updated (compatible) version of a mod should it be removed from the list.

## The list isn't a silver bullet

The mod checker feature can be a source of friction with the community, so we added options to [[General]] [[Settings]] that allow users to disable it completely, or ignore disabled mods. This means that mod incompatibility issues may still arise, even for known incompatible mods. The [[Troubleshooting]] guide should always be first place to look when users report any errors or issues.