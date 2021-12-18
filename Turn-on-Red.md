> Verified: December 2021 - TM:PE 11.5.2

## Overview

Use these features to allow vehicles to perform [[Unprotected Turns]] while stopped at red [[Traffic Lights]]:

* This can help reduce congestion on the road waiting at the red traffic lights
* However, it increases risk of accidents should traffic entering on a green light also wish to enter the same road

## Usage

> To use these features, both **Junction Restrictions** and **Turn on Red** must be enabled in [[Maintenance]] [[settings]].

There are two kinds of **Turn on Red**...

### Near-side turns

The main **Turn on Red** policy controls **near-side** unprotected turns.

A near-side turn means the first road on the same side that traffic drives on (eg. if traffic drives on the right, they can turn right).

### Far-side turns

The secondary **One-way roads** policy, if enabled, automatically applies wherever the main **Turn on Red** policy is applied; it enables far-side unprotected turns, but only between one-way roads (the vehicle must enter from, and exit to, a one-way road).

A far-side turn means the first road on the opposite side that traffic drives on (eg. if traffic drives on the right, they can turn left - but only if it's a one-way road).

### Appicators

To set **city-wide defaults** for **near-side turns**:

1. Open [[Maintenance]] [[settings]]
2. Set **Vehicles may turn at red traffic lights** to the desired state

To set **junction-specific** overrides for **near-side turns**:

1. Open the [[Toolbar]]
2. Select the [[Junction Restrictions]] tool  
![Junction Restrictions](https://imgur.com/KDDmUbj.png)
4. Select the junction to customise
3. Toggle the **Turn on Red** icons to the desired state (allow/deny)  
![Allow Turn Right on Red](https://imgur.com/GYo4GqF.png) ![Deny Turn Right on Red](https://imgur.com/BxJDYLT.png)

> The arrows on the icons above will point the other way if you're on a map where traffic drives on the left.

To also allow **far-side turns** between **one-way roads**:

1. Open [[Maintenance]] [[settings]]
2. Enable **Also apply to left & right turns between one-way streets** option
3. Any road where **Turn on Red** is enabled can now also make far-side turns between one-way roads

## FAQ

#### Does it affect frame rate or cause lag?
> It can do, particularly on larger cities with lots of traffic lights (even if most of them don't have turn on red, the mod still has to check every frame).

## See also

[[Toolbar]]:

* [[Junction Restrictions]]
* [[Traffic Lights]]

[[Settings]]:

* [[Policies]] - set city-wide defaults
* [[Maintenance]] - enable/disable the features

Wikipedia:

* [Turn on Red](https://en.wikipedia.org/wiki/Turn_on_red)