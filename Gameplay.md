> Verified: February 2020 - TM:PE 11.0

[[Settings]]: [[General]] | **Gameplay** | [[Policies]] | [[Overlays]] | [[Maintenance]] | [[Keybinds]]

## Overview

Use these [[settings]] to make traffic more realistic.

## Settings

### Vehicle Behaviour

#### Reckless driving

* Determines the percentage of vehicles that become [[Reckless Drivers]]
* Set to Holy City (0%) to disable

#### Individual driving styles

* When enabled, each driver will have a slightly different driving style:
    * They may drive slightly faster or slower than the speed limit
    * They will choose different places to make lane changes
* For best results with lane changes, enable the **Advanced Vehicle AI** and set **Dynamic Lane Selection** slider to a non-zero value.
* See: [[Realistic Speeds]]

#### Road condition has a bigger impact on vehicle speed

* Poorly maintained roads will cause vehicles to slow down
* Requires [Snowfall DLC](https://store.steampowered.com/app/420610/Cities_Skylines__Snowfall/)
* See: [[Road Conditions]]

#### Disable despawning

* See: [[Toggle Despawn]]

### Advanced Vehicle AI

#### Enable Advanced AI

* Vehicles will try and avoid congested routes
* Lanes usage is more evenly distributed
* See: [[Advanced AI]]

#### Dynamic lane selection

* Detrermines the rate at which vehicles will change lanes on long roads
* See: [[Dynamic Lane Selection]]

### Parking AI

#### Enable more realistic parking

* If enabled:
    * Prevents "magic pocket cars" (where cims magically have a car after getting off the bus, for example)
    * Encourages cims to actually find a parking space near their destination
    * Encourages cims to return to their car to drive home afterwards
* See: [[Parking AI]]

### Public Transport

#### Prevent unnecessary transfers at public transport stations

* If enabled, adds a pathfinding cost when a cim switches from one public transport route to another
* This reduces the chance that cims will try to use public transport to get from one side of a station to another!
* See: [[Prevent unnecessary transfers]]

## FAQ

#### Do these settings affect frame rate or cause lag?
> Yes, some of them:
> * **Reckless drivers** (more vehicles = more workload for CPU)
> * **Dynamic lane selection** (more vehicles = more workload for CPU)
> * **Parking AI** puts strain on CPU (more passenger cars = more strain)

#### Which settings are best for full lane usage?
> Use **Individual driving styles**, **Advanced vehicle AI** and non-zero **Dynamic lane selection**.

## See Also

[TM:PE v10.x Wiki](https://tmpe.viathinksoft.com/wiki):

* [Gameplay options](https://tmpe.viathinksoft.com/wiki/index.php?title=Options#Gameplay)

[[Settings]]:

* [[Policies]]
* [[Global Configuration]] - if you want to fine-tune gameplay values

[[Toolbar]]:

* [[Speed Limits]]
* [[Toggle Despawn]]