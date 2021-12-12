> Under construction  
>  
> Note: A similar feature exists for roundabouts, see: [[Roundabout Policies]]

[[Settings]]: [[General]] | [[Gameplay]] |> [[Policies]] <| [[Overlays]] | [[Maintenance]] | [[Keybinds]]

## Overview

[[Priority Routes]] utilise [[Priority Signs]] to minimise disruption caused by joining traffic. But there is an even worse form of disruption: Traffic and pedestrians crossing multiple lanes, including oncoming traffic, to reach the other side of the road.

High Priority Roads tackle those problem head-on:

* They ban 'far-side turns' so vehicles can't cut across oncoming traffic
    * Use [[Collector Roads]] or [[Traffic Lights]] to allow traffic to reach the other side
* They ban pedestrian crossings on the road
    * Use pedestrian bridges/tunnels to allow cims to reach the other side

The result is a route that allows almost completely uninterrupted traffic flow, much like a highway.

## Policies

The **High Priority Roads** options, in [[Policies]] [[settings]], determine how bulk applicators will customise high priority roads:

![Priority Road Policies](https://imgur.com/LMgl204.png)

#### Allow pedestrian crossings on main road

* Determines whether pedestrian crosswalks are allowed or not on the priority road
* If disabled, cims will need another way to cross (bridge, traffic lights...)
* You can use [[Junction Restrictions]] to modify individual crossings

#### Allow cars to take far turn from/into main road (not recommended)

* Determines whether vehicles can cut across oncoming traffic on the priority road
* If disabled, vehicles will need another way to reach the other side (traffic lights, [[collector roads]]...)
* You can use [[Lane Arrows]] or [[Lane Connectors]] to modify individual junctions

#### Allow cars on yield road to enter blocked main road

> This option is ignored if you enable **Use stop signs when entering main road**.

* Determines whether traffic entering via **Yield** sign can enter a blocked junction
* If enabled, reduces congestion on side-roads, but disrupts priority road traffic
* _Note: Vehicles on the priority road can always enter blocked junctions_
* You can use [[Junction Restrictions]] to modify individual junctions

#### Use stop signs when entering main road

* Determines whether side-roads use **Stop** signs instead of **Yield** signs
* If enabled, reduces disruption of priority road traffic, but increases congestion on side-roads
* You can use [[Junction Restrictions]] to modify individual junctions

## Bulk Applicators

Choose the applicator that best suits your needs...

### Adjust Roads panel

The [[Adjust Roads]] panel (see link for details) allows you to define your own route.

1. Select/customise a route
2. Click the **High Priority Road** button to apply your policies to the route  
![High Priority Button](https://imgur.com/uxnCXGD.png)
    * Click the button a second time to remove the customisations

### Priority Signs tool

The [[Priority Signs]] tool chooses the route for you (see **Route Detection** section below):

* `Control`+`Click a junction` - applies your policies to the selected junction only
    * Use the shortcut a second time to remove the customisations
* `Control`+`Shift`+`Click a junction` - applies you policies along the entire route
    * Use the shortcut a second time to remove the customisations
    * If the junction is on a roundabout, it will apply [[Roundabout Policies]] instead.

### Route Detection

When using the Priority Signs shortcuts, the route will be determined based on the roads connected to the junction:

* A small road joins a bigger road (regardless of junction angle)
* A two-way road splits in to two one-way roads (Y-junction or "fork")
* A road forms a T-junction with a one way road (like a roundabout junction)

Also, where applicable, Yield signs will automatically be removed to improve traffic flow.

The image bellow shows 3 applications of High priority road. Clicking on each part of the image bellow gives you more information about that setup.

[![screenshot B2](https://user-images.githubusercontent.com/26344691/81387797-f8a81480-911f-11ea-87e8-8b5c29ea94b9.png)](./High-priority-Road#2-split-road-fork--y-junction)[![screenshot B3](https://user-images.githubusercontent.com/26344691/81387796-f8a81480-911f-11ea-95f8-08e418cf6cc2.png)](./High-priority-Road#1-alley-joins-a-main-road-see-screenshot-above)[![screenshot B4](https://user-images.githubusercontent.com/26344691/81387792-f80f7e00-911f-11ea-9fec-97ff32394a17.png)](./High-priority-Road#3-highwayroundabout-overpass)

### 1. alley joins a main road (see screenshot above).

### Warning: You will need a collector road
Be careful not cut your city in half. For example in the screenshot bellow if you set the highlighted road as high priority road, cars to the south (notice the compass in the image) of the main road cannot go west and cars to the north of the main road cannot go east. Also pedestrians cannot cross the highlighted main road. 
![screenshot A2w](https://user-images.githubusercontent.com/26344691/81374696-8415ab80-9108-11ea-88b6-bbd7c1514efb.png)

As is the case in the real world you need to create a collector road (see https://steamcommunity.com/sharedfiles/filedetails/?id=522776740 Traffic 102 - Road Hierarchy and Zoning):
![Screenshot (1047)](https://user-images.githubusercontent.com/26344691/81374830-d8b92680-9108-11ea-9064-4def70f424a2.png)

At the intersection of the collector road and main road, remember to remove high priority rules you set up earlier.
 - [[Lane Arrows]] tool: use Control+click on the junction.
 - [[Junction Restrictions]] tool: Select the junction and press delete to clear high priority rules
 - Optionally you can setup a traffic light.

Now cars can use the collector road to take the far turn and pedestrians can use it to cross to the other side.

### 2. Split road (Fork- Y junction):
![Screenshot (1032)](https://user-images.githubusercontent.com/26344691/81173896-71389500-8fa9-11ea-8e05-0fcb2eee9993.png)

### 3. highway/roundabout overpass
![Screenshot (1030)](https://user-images.githubusercontent.com/26344691/81167529-0766be00-8f9e-11ea-9692-f7362471a2a9.png)

Note that in addition to all the rules discussed before, the incoming ramp (see red arrow) does NOT yield or keep clear of the main road. This only happens if [[lane arithmetic]] is observed. It would be fitting to use [[lane connectors]] [[stay in lane]] as well to get the lane connections show in the screenshot.

## How rules are applied at road's end
`Shift+click` short cut - which sets up priority signs - can mess up your roundabout if its resides at road's end.
`Ctrl+Shift+Click` does NOT have this problem. As you can see from the screenshot bellow it understands there is a roundabout at roads end and does not mess up the roundabout. The two nodes at road ends marked by red circle in the screenshot bellow are treated differently than the intermediate nodes so as to avoid said problem.
![Screenshot (992)](https://user-images.githubusercontent.com/26344691/81174381-69c5bb80-8faa-11ea-9eb5-a512e1e5c0f9.png)


### FAQ:
<details><summary>Q: Why Roundabout offers dedicated turning lane but high priority road does not?</summary>
A: allocating dedicated turning lane will cause most cars to drive on the inner most lane (TODO explain why?). So not a good idea
</details>
<details><summary>Q: High priority road feature is not working for me</summary>
A: High priority road feature looks at the road's width/lanes in order to decided which road is high priority and which road is alley. if all the roads are the same size, high priority road gets confused as to which road is the main road. Coming soon: When setting up high priority road along a route, The highlighted path is considered high priority. 
</details>
<details><summary>Q: How did you create the continues junction median in the screenshot?</summary>
- the road with continues junction median in the first screen shot is from [this asset](https://steamcommunity.com/sharedfiles/filedetails/?id=1319965985&searchtext=continues+junction+median). I am also working on a future mod to do this automatically on vanilla roads.
</details>

