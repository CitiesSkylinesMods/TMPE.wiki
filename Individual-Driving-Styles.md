> Note: In TM:PE v10.20 and earlier, this feature was called **Realistic speeds** because it only affected driving speed of vehicles. In TM:PE v10.21 it was renamed to **Individual Driving Styles** due to the addition of lane change randomisation.

Use this feature to give each driver their own unique driving style.

## Overview

In the vanilla game, the only difference between drivers is the vehicle they drive. While the vehicle asset defines some factors such as breaking, acceleration and maximum speed, it's effects on traffic are still minimal.

To make traffic more realistic, TM:PE can give each driver their own unique driving style which determines:

* The speed they drive at
* When they make lane changes

## Activate

Enable the **Individual driving styles** option in [[Gameplay]] [[settings]].

## Customisation

Once activated, the feature is automatically applied to all drivers.

For even more realism, you could also activate the following options:

* [[Reckless Drivers]]
* [[Road Conditions]]
* [[Dynamic Lane Selection]]

## Deactivate

The feature can be disabled at any time by turning off the option in Gameplay settings.

## Notes

When the feature is activated, each cim is given a unique 'pseudo-random seed' which will determine their driving speeds and lane changing habits.

#### Lane changes

The diving style of a cim determines when they will make lane changes and can greatly reduce the amount of "single lane bunching", particularly near junctions.

The effect is applied in the pathfinder and, if activated, the [[Advanced Vehicle AI]] - specifically its [[Dynamic Lane Selection]] (DLS) feature. DLS greatly reduces lane bunching along long stretches of road, however it adds extra workload to the CPU which might be problematic on slower computers.

#### Driving speed

The speed a cim drives at is determined by several factors. It can be summarised as: Maximum speed modified by individual driving speed. The effect of the individual driving speed is dependent on the category of vehicle being driven.

This means that if two cims were to dive the same vehicle asset, on the same road, in the same driving conditions, they would both drive at different speeds.

#### Maximum speeds

Maximum vehicle speeds are determined by roads and vehicles:

* Roads: [[Speed limits]] and, if activated, [[Road conditions]]
    * [[Reckless drivers]] ignore speed limits
* Vehicles: Maximum speed defined by the vehicle asset
    * [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) mod can be used to view/alter the vehicle speed
    * If vehicles assets are made too fast, it can adversely affect the AIs

The lowest value is chosen. For example, if a vehicle can travel at 100 km/h, but the speed limit is 30 km/h, then the maximum speed is 30 km/h.

#### Vehicle categories

The vehicle category defines a scale of speed modification. The individual driving style determines the point on that scale that a cim will use.

| Category             | Speed modification |
| :---                 | :---:              |
| Heavy vehicles       | -10% .. ±0%        |
| [[Reckless Drivers]] | +10% .. +60%       |
| All other vehicles   | -20% .. +30%       |

Note: Emergency vehicles will behave like reckless drivers when they are responding to an emergency (as indicated by flashing lights and sirens).

## FAQ

#### Does this reduce frame rate or cause lag?
> On its own, the effect is minimal, even on large cities.
>  
> However, if you activate the [[Dynamic Lane Selection]] feature, the effects will be much more noticeable - especially on large cities.

#### What are "Heavy Vehicles"?
> * Ships (cargo, ferry)
> * Aircraft (cargo, passenger, blimp, balloon)
> * Helicopters (police, fire, ambulance, disaster recovery)
> * Meteors (requires [Natural Disasters DLC](https://store.steampowered.com/app/515191/Cities_Skylines__Natural_Disasters/?curator_clanid=6625556))
> * Tornados (requires [Natural Disasters DLC](https://store.steampowered.com/app/515191/Cities_Skylines__Natural_Disasters/?curator_clanid=6625556))
> * Space Ships