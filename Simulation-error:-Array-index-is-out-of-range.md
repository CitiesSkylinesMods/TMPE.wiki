# Symptom

The following errors seem related:

* > ```Simulation error: Array index is out of range.```  
    > ```at PassengerTrainAI.SimulationStep ...```
* > ```Simulation error: Array index is out of range.```  
    > ```at at PassengerTrainAI.StartPathFind ...```

In the log file, the full error message will contain:

* > ```at TrafficManager.Custom.AI.CustomTrainAI.CustomSimulationStep```

For additional information, see [Issue #82](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/82).

# Cause

While ```TrafficManager``` is mentioned in the extended error message, it's not the cause of the error - just part of the symptoms.

We believe the error is actually caused by the [Metro Overhaul Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=816260433) not correctly processing deleted lines and/or stations.

# Solution

* Exit to desktop
* Launch Cities: Skylines again
* Load a save from before you deleted the line

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]