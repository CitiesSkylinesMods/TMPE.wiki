> Verified: February 2020 - TM:PE 11.1.1

[[Settings]]: **General** | [[Gameplay]] | [[Policies]] | [[Overlays]] | [[Maintenance]] | [[Keybinds]]

## Overview

Use these [[settings]] to configure the user interface and simulation.

## Settings

### General

#### Language

* Defaults to same language as the game, but you can choose a different language if desired
* For a list of current translations, see: [[Languages]]. To contribute translations, see: [[Localisation]].

#### Lock main menu position

* If enabled, the position of the [[toolbar]] cannot be changed. Otherwise, you can drag the toolbar around the screen.

#### Lock main menu button position

* If enabled, the position of the button that toggles the [[toolbar]] cannot be changed. Otherwise, you can drag the button around the screen.

#### UI Scaling

> TM:PE 11.1.1 replaced the **Compact main menu** option with this UI Scaling option.

* You can use the slider to shrink or grow the size of UI panels
* Default UI scales so that the main menu button is same size as vanilla Info Views button.
* The manu menu button is not affected by the UI scaling setting.
* Note: This feature currently only affects the main menu panel (as of TM:PE 11.1.1)

#### Window transparency

* Use this slider to set transparency of all TM:PE panels and windows, including the [[toolbar]].

#### Overlay transparency

* Use this option to set the transparency of tool overlay icons (both active and persistent).
* Persistent overlays can be enabled via the [[Overlays]] settings.

#### Enable tutorial messages

* If enabled, advisor tutorials will be shown the first time you use each tool on the [[Toolbar]]
* You can still click the "(?)" advisor help button in-game to show tutorials at any time

#### Notify me if there is an unexpected mod conflict

* If enabled, a warning will be shown if another mod overwrites or conflcits with TM:PE code
* Conflicts will always be logged to the [[TMPE.log]] file, regardless of this setting
* See also: [[Incompatible Mods]]

#### Scan for known incompatible mods on startup

* If enabled, TM:PE will scan for mods it knows are incompatible on startup
* If any are found, a panel will be shown asking you to unsubscribe them
* Conflicts will always be logged to the [[TMPE.log]] file, regardless of this setting

#### Ignore disabled mods

* If enabled, disabled mods will be ignored when peforming the startup checks
* Only applies if the **Scan for known incompatibel mods on startup** option is enabled

#### Display speed limits as MPH instead of km/h

* If enabled, the [[Speed Limits]] tool will work in Miles Per Hour instead of km/h
* Does not (currently) affect roadside props such as speed limit sign posts

#### Theme for MPH road signs

* Choose road sign style for MPH road signs: European, British, American

### Simulation

#### Simulation accuracy

* Sets how much CPU time is allocated to process vehicles approaching junctions with:
    * [[Timed Traffic Lights]]
    * [[Junction Restrictions]]
    * [[Priority Signs]]
* The higher the value, the more accurate the simulation but also the higher the CPU workload.
* High settings may cause lag and performance issues on older computers.

#### Customisations come in to effect immediately

* If enabled, any existing vehicles that would be affected by the change will be updated accordingly. Otherwise, only subsequently spawned vehicles will be affected.
* This setting only applies to the following tools:
    * [[Junction Restrictions]]
    * [[Lane Arrows]]
    * [[Lane Connectors]]
    * [[Vehicle Restrictions]]
* Notably, it does not apply to:
    * [[Highway Junction Rules]]

## FAQ

#### Do these settings alter frame rate or cause lag?

> * Generally, no, these options have no effect at all on performance.
> * However, if enabled, **Customisations come in to effect immediately** option may cause momentary lag when you use tools on the [[Toolbar]] if you have a big city.

## See Also

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki):

* [General options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#General)