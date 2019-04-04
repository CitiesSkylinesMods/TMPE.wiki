> # Note: This bug is fixed by 10.18 release - if you still have this problem, please let us know!

# Symptom

One or more of these issues may occur:

* Trucks aren't collecting raw resources from extraction buildings
* Trucks aren't delivering raw resources to production buildings
* Trucks aren't spawning from industry buildings (including storage and warehouses)

# Cause

This is likely a bug in TM:PE:

* [#85](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/85): "Ban cars/trucks on bus lanes" causes issues with industry

The issue is caused by the **Ban private cars and trucks on bus lanes** option in [[Policies and Restrictions]] settings.

We have been able to reproduce the error and are investigating how to fix it.

The mod [Adjustable Business Consumption](https://steamcommunity.com/sharedfiles/filedetails/?id=1108715012) has also been determined to cause problems with industry (regardless of whether you use TM:PE), in particular it can prevent trucks spawning from storage and warehouse buildings.

# Workaround

If you have the Adjustable Business Consumption mod, try disabling it to see if that solves the problem.

For the bug in TM:PE, you can work around it by doing one of the following:

* In [[Policies and Restrictions]] settings, disable **Ban private cars and trucks on bus lanes** option
    * This completely solves the industry problem, but cars and trucks will start using bus lanes like normal roads
* In [[Policies and Restrictions]] settings, set **Vehicle restrictions aggression** to **Medium** or **Low**
    * This partially solves the industry problem, but with fewer cars and trucks driving on bus lanes

# Fixed?

If neither of the workarounds worked, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]