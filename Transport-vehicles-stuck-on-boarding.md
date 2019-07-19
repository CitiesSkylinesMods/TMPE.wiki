> Article verified: June 2019

# Symptom

Users describe this issue as "forever boarding", and it mostly affects busses and trains:

* Vehicle arrives at a stop and passengers begin to board, however the boarding phase never ends and the vehicle appears 'stuck' at the stop, often causing huge traffic jams.

# Cause

As far as we can tell, this bug is not caused by TM:PE.

A known cause occurs when public transport vehicles are set to unusually large capacities, which seems to confuse the transport vehicle AIs (and likely other mods that use those AIs).

It is possible that mods such as **Improved Public Transport 2** and **Real Time** exacerbate the issue, but there are also reports of the issue occurring in the vanilla game (no mods, just some workshop vehicle assets).

Some users also reported that mods such as **Realistic Walking Speeds** might cause the problem, particularly if used in conjunction with **Real Time** mod.

# Solution

Using [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) mod, check through your transport vehicles looking for any that have significantly larger capacities than the [[Vanilla capacities]]. If a vehicle that's exhibiting the "forever boarding" problem has an unusually high capacity, try changing it (using the AVO mod) to a lower capacity. You might need to restart the game for changes to take effect (or, if you have TM:PE installed, you can try [[Clear Traffic]] to despawn all existing vehicles).

You could also try [Stops & Stations](https://steamcommunity.com/sharedfiles/filedetails/?id=1776052533) mod, which allows you to reduce the number of cims waiting at bus stops, ferry ports, train stations, etc. Doing that reduces the chances of huge crowds waiting to get on a bus, for example, and that in turn reduces the likelihood of "stuck boarding" issues.

If problems persist, try disabling mods that affect walking speed, game speed or public transport.

# Fixed?

If not, consult the internet?

Other issues? See: [[Troubleshooting]]