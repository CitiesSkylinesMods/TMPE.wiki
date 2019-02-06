### Symptom

* Bus routes are taking huge detours rather than shortest route
* Bus routes aren't taking advantage of bus lanes

### Cause

There are numerous causes for these symptoms, including broken road assets, bad road customisations and wrong mod settings.

We are also investigating two possible bugs in TM:PE:

* [#19](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/19): Vehicles not crossing road to enter building on other side (eg. bus terminals)
* [#30](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/30): Inner bus lane not being used

### Solution

Try these things in this order:

1. Unsubscribe any roads on this list: [[Broken bus road assets]].
2. In [[Policies and Restrictions]] settings, set **Vehicle restrictions aggression** to **Low**.
    * Did that fix it? If so, make sure there aren't any [[vehicle restrictions]] blocking the desired route
    * Note: There are other things it could have fixed, which you should also check, see: [[Vehicle Restriction Aggression]]
3. Check the [[speed limits]] applied to bus lanes and adjacent normal road lanes
    * If the normal lanes are faster, busses will prefer them
    * Try making bus lanes +10 faster than the normal road lanes
4. Busses might need more places to change lanes in order to reach a bus lane
    * In [[Policies and Restrictions]] settings, enable **Busses may ignore lane arrows**
    * At junctions along the route:
        * If you use [[lane connectors]], make sure they facilitate the required lane changes
        * If you use [[timed traffic lights]], make sure they have 'green time' for the required route
        * In [[junction restrictions]], enable **Vehicles going straight on may change lanes** (you can set this as default for all junctions in [[Policies and Restrictions]] settings)
    * If the bus still can't reach the desired lane, see: [[Flexible Bus Routing]]

If you're still having problems, please ask for assistance on the mods' Steam workshop page