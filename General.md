Use these [[settings]] to configure the user interface and control simulation accuracy.

(todo: mod options image)

### General

These options affect the user interface.

**Language**

* Defaults to same language as the game, but you can choose a different language if desired (useful if you are working on [[localisation]] updates).
* For a list of current translations, see: [[Languages]]. To contribute translations, see: [[Localisation]].

**Lock main menu position**

* If enabled, the position of the [[toolbar]] cannot be changed. Otherwise, you can drag the toolbar around the screen.

**Lock main menu button position**

* If enabled, the position of the button that toggles the [[toolbar]] cannot be changed. Otherwise, you can drag the button around the screen.

**Compact main menu**

* If enabled the [[toolbar]] will use smaller buttons, making it more compact.

**Window transparency**

* Use this slider to set transparency of all TM:PE panels and windows, including the [[toolbar]].

**Overlay transparency**

* Use this option to set the transparency of tool overlays (both active and persistent).

**Enable tutorial messages**

* If enabled, tutorial messages will be displayed when you first use various features on a new map.

**Show error message if mod incompatibility is detected**

* Other mods can conflict with TM:PE if they try and alter the same game code
* Enable this option if you want to be notified on-screen of any conflicts
* Conflicts will always be logged to the [[TMPE.log]] file, regardless of this setting
* See also: [[Incompatible Mods]]

### Simulation

These options affect the quality and responsiveness of the traffic simulation.

**Simulation accuracy**

* Determines the amount of processing resource allocated to the traffic simulation.
* If set too high for your computer specs, it might cause a reduction in frame rate and increase lag.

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