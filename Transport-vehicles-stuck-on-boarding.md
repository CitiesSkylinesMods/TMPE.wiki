# Symptom

Users describe this issue as "forever boarding", and it mostly affects busses and trains:

* Vehicle arrives at a stop and passengers begin to board, however the boarding phase never ends and the vehicle appears 'stuck' at the stop, often causing huge traffic jams.

# Cause

This bug is not caused by TM:PE.

As far as we can tell this issue occurs when public transport vehicles with unusually large capacities are used, which seems to confuse the transport vehicle AIs.

It is possible that mods such as **Improved Public Transport 2** and **Real Time** exacerbate the issue, but there are also reports of the issue occurring in the vanilla game (no mods, just some workshop vehicle assets).

# Solution

Using [Advanced Vehicle Options](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935) mod, check through your transport vehicles looking for any that have much bigger capacities than their vanilla counterparts (see table below).

If a vehicle that's exhibiting the "forever boarding" problem has an unusually high capacity, try changing it (using the AVO mod) to a lower capacity. You might need to restart the game for changes to take effect (or, if you have TM:PE installed, you can try [[Clear Traffic]] to despawn all existing vehicles).

If problems persist, try disabling mods such as **Improved Public Transport** and/or **Real Time** to see if that helps.

### Vanilla capacities

> `p/c` means "per carriage"

|Vehicle Type|Vanilla Capacity|
| --- | --- |
| Biofuel Bus | 30 |
| Blimp | 35 |
| Bus | 30 |
| Bus (Sightseeing) | 30 |
| Cable Car | 30 |
| Ferry | 50 |
| Metro `p/c` | 30 |
| Monorail `p/c` | 30 |
| Passenger ship | 100 |
| Plane | 200 |
| Taxi | 4 |
| Train `p/c` | 30 |
| Tram `p/c` | 30 |

# Fixed?

If not, consult the internet?

Other issues? See: [[Troubleshooting]]