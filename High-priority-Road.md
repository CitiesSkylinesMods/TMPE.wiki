![Screenshot (1029)](https://user-images.githubusercontent.com/26344691/81164743-87d6f000-8f99-11ea-840f-fa8456b22841.png)
> Note: A very similar feature exists to [[Quick Setup Roundabout]]

In real world when an alley joins a main road the central barrier remain unbroken (as in picture above). TMPE can functionally simulate this by setting the following traffic rules:
* ban pedestrian crossing on the main road
* cars in the main road can enter blocked junction while cars on the alley need to keep clear.
* cars entering the main road shall yield.
* no left turns from/into the alleys.

## Shortcut:
TMPE has bulk edit shortcuts that can apply all the rules above with one click in the [[Priority Signs]]. You can modify what traffic rules are influenced by bulk edit in [[Policies]] [[settings]]: 
* Hold `Control` to see all relevant traffic rules in overlay.
* `Control+Click` to setup high priority rules to one junction
* `Control+Shift+Click` same as `Control+Click` but applies to rules to all nodes along a straight road.

### How rules are applied at road's end
`Shift+click` short cut - which sets up priority signs - can mess up your roundabout if its resides at road's end.
`Ctrl+Shift+Click` does NOT have this problem. As you can see from the screenshot bellow it understands there is a roundabout at roads end and does not mess up the roundabout. The two nodes at road ends marked by red circle in the screenshot bellow are treated differently than the intermediate nodes so as to avoid said problem.
![Screenshot (992)](https://user-images.githubusercontent.com/26344691/81174381-69c5bb80-8faa-11ea-9eb5-a512e1e5c0f9.png)

## Applications:
1. alley joins a main road (see screenshot above).

2. Split road

![Screenshot (1032)](https://user-images.githubusercontent.com/26344691/81173896-71389500-8fa9-11ea-8e05-0fcb2eee9993.png)


3. highway/roundabout overpass

![Screenshot (1031)](https://user-images.githubusercontent.com/26344691/81173121-384bf080-8fa8-11ea-943d-157863f9f205.png)

Note that in addition to all the rules discussed before, the incoming ramp (see red arrow) does NOT yield or keep clear of the main road. This only happens if [[lane arithmetic]] is observed. It would be fitting to use [[lane connectors]] [[stay in lane]] as well to get the lane connections show in the screenshot.

### Notes:
- High priority road feature bans left turn and pedestrian crossing. This can make it impossible for cars and pedestrians to get around. be careful not to cut your city in half. Always make sure there are collector roads attached to your high priority road every now and then that allows pedestrian crossing and left turn.
- the road with continues junction median in the first screen shot is from [this asset](https://steamcommunity.com/sharedfiles/filedetails/?id=1319965985&searchtext=continues+junction+median)



