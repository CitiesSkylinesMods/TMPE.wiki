> Verified: February 2020 - TM:PE v11.0

Use these [[settings]] to configure the user interface and simulation.

(todo: mod options image)

## General

![General options](https://imgur.com/A0TV9RJ.png)

#### Language

* Defaults to same language as the game, but you can choose a different language if desired
* For a list of current translations, see: [[Languages]]. To contribute translations, see: [[Localisation]].

#### Lock main menu position

* If enabled, the position of the [[toolbar]] cannot be changed. Otherwise, you can drag the toolbar around the screen.

#### Lock main menu button position

* If enabled, the position of the button that toggles the [[toolbar]] cannot be changed. Otherwise, you can drag the button around the screen.

#### Compact main menu

* If enabled the [[toolbar]] will use smaller buttons, making it more compact.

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

## Simulation

These options affect the quality and responsiveness of the traffic simulation.

**Simulation accuracy**

* This option was removed in TM:PE version 11

**Customisations come in to effect immediately**

* If enabled, any existing vehicles that would be affected by the change will be updated accordingly. Otherwise, only subsequently spawned vehicles will be affected.
* This setting only applies to the following tools:
    * [[Junction Restrictions]]
    * [[Lane Arrows]]
    * [[Lane Connectors]]
    * [[Vehicle Restrictions]]
* Notably, it does not apply to:
    * [[Highway Junction Rules]]

# FAQ

**Do these settings alter frame rate or cause lag?**
> The simulation settings will, as follows:  
>  
> * Simulation accuracy: The higher it is, the more it will impact frame rate and cause lag. Reduce the accuracy if you need better performance.
> * Customisations come in to effect immediately: If enabled, there might be some temporary lag after you make changes. The lag will only last a short time, while affected vehicles are being updated, and then things will go back to normal.

# See Also

* (todo)