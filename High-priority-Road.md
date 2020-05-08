![Screenshot (1029)](https://user-images.githubusercontent.com/26344691/81164743-87d6f000-8f99-11ea-840f-fa8456b22841.png)
> Note: A very similar feature exists to [[Quick Setup Roundabout]]

In real world when an alley joins a main road the central barrier remain unbroken (as in picture above). TMPE can functionally simulate this by setting the following traffic rules:
* ban pedestrian crossing on the main road
* cars in the main road can enter blocked junction while cars on the alley need to keep clear.
* cars entering the main road shall yield.
* no left turns from/into the alleys.

## How to use:
TMPE has bulk edit shortcuts that can apply all the rules above with one click in the [[Priority Signs]]. You can modify what traffic rules are influenced by bulk edit in [[Policies]] [[settings]]: 
* Hold `Control` to see all relevant traffic rules in overlay.
* `Control+Click` to setup high priority rules to one junction
* `Control+Shift+Click` same as `Control+Click` but applies to rules to all nodes along a straight road.
* Alternatively you can use the [[Road Info Panel]] for more control.

## How rules are applied at road's end
`Shift+click` short cut - which sets up priority signs - can mess up your roundabout if its resides at road's end.
`Ctrl+Shift+Click` does NOT have this problem. As you can see from the screenshot bellow it understands there is a roundabout at roads end and does not mess up the roundabout. The two nodes at road ends marked by red circle in the screenshot bellow are treated differently than the intermediate nodes so as to avoid said problem.
![Screenshot (992)](https://user-images.githubusercontent.com/26344691/81174381-69c5bb80-8faa-11ea-9eb5-a512e1e5c0f9.png)

## Applications:
The image bellow shows 3 applications of High priority road. Clicking on each of the letters gives you more information about that setup.

[![69380638-8ea7ca00-0cbb-11ea-8d89-89d62ceac560](https://user-images.githubusercontent.com/26344691/81378587-34d37900-9110-11ea-901c-a046c6f1beec.png)](./High-priority-Road#1-alley-joins-a-main-road-see-screenshot-above)
[![Screenshot A3](https://user-images.githubusercontent.com/26344691/81378583-33a24c00-9110-11ea-9278-9e85cabee65d.png)](./High-priority-Road#2-split-road-fork--y-junction)
[![screenshot A4](https://user-images.githubusercontent.com/26344691/81378585-343ae280-9110-11ea-8118-df9b4e03f80a.png)](./High-priority-Road#3-highwayroundabout-overpass)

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
![Screenshot (1031)](https://user-images.githubusercontent.com/26344691/81173121-384bf080-8fa8-11ea-943d-157863f9f205.png)

Note that in addition to all the rules discussed before, the incoming ramp (see red arrow) does NOT yield or keep clear of the main road. This only happens if [[lane arithmetic]] is observed. It would be fitting to use [[lane connectors]] [[stay in lane]] as well to get the lane connections show in the screenshot.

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

