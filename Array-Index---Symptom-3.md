> This is one cause of the [[Simulation error: Array index is out of range]] error.

## Symptom

You will see this error:

* `Simulation error: Array index is out of range.`

In the [**log file**](./Share-your-Cities-Skylines-log-file), you'll see one of the following below the error:

* `at PassengerTrainAI.SimulationStep ...`
* or `at PassengerTrainAI.StartPathFind ...`
* or something similar starting with `at PassengerTrainAI`

## Cause

This appears to be caused by [Transport Lines Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) mod. For background information, see [this topic](https://steamcommunity.com/app/255710/discussions/0/1333474229067283692/).

## Solution

* Unsubscribe TLM mod
* Exit to desktop, then relaunch the game

## Fixed?

If not, see other causes of [[Simulation error: Array index is out of range]].

Other issues? See: [[Troubleshooting]]