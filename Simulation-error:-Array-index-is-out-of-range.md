# Symptoms

You will see this error on-screen - either while a savegame is loading, or in-game:

* `Simulation error: Array index is out of range.`

There are currently two known variants of this symptom. You can determine which one you have by searching for the above error message in your [log file](./Share-your-Cities-Skylines-log-file) and then checking what is on the next line...

### Symptom 1:

If you see the `Simulation error` while game is loading, check your log file for this:

* `at WG_PopOnly.CommercialBuildingAIMod ...`

### Symptom 2:

If you see the `Simulation error` while in-game, or immediately after loading a save, check your log file for either of these:

* `  at PassengerTrainAI.SimulationStep ...`
* `  at PassengerTrainAI.StartPathFind ...`

### Different symptom?

If none of the symptoms above apply, then it's something we've not seen before so please [[Report a bug]] and we'll investigate.

# Causes

Neither of the symptoms described above are caused by TM:PE.

### Symptom 1

This is caused by the [WG Configurable Population Modifiers](https://steamcommunity.com/sharedfiles/filedetails/?id=652921941) mod, or one of the other WG mods.

For more information, see [Issue #268](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/268).

### Symptom 2

This appears to be caused by the [Metro Overhaul Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433) and you will likely also see this in the detailed error message that appears in the log file:

* `  at TrafficManager.Custom.AI.CustomTrainAI.CustomSimulationStep`

While `TrafficManager` is mentioned in the extended error message, it's not the cause of the error - just part of the symptoms. For additional information, see [Issue #82](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/82). It appears that MOM is not correctly handling deletion of metro assets or routes (we don't know enough about MOM to say for sure).

# Solutions

### Symptom 1:

* Disable or unsubscribe [WG Configurable Population Modifiers](https://steamcommunity.com/sharedfiles/filedetails/?id=652921941)
    * If you aren't using that mod, but are using another WG population mod, disable or unsubscribe that instead
* Exit to desktop
* Launch Cities: Skylines again
* Try loading your savegame again

### Symptom 2:

* Exit to desktop
* Launch Cities: Skylines again
* Load a savegame that was created before you encountered the error

# Fixed?

If not, please post details of your error on the relevant mods' workshop page.

Other problems? See: [[Troubleshooting]]