> Article verified: June 2019

> # Fixed
> This bug was fixed in TM:PE version 10.18, however there is a related bug (in vanilla game, which also affects TM:PE) - see [Issue #277](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/277) for details.

# Symptom

* When I bulldoze or alter a road, cars that were just about to drive on to it despawn instead of finding a different route

# Cause

This is a bug in TM:PE versions 1.10.17 and earlier:

* [#86](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/86): Delete a road and vehicles despawn rather than reroute
* [#218](https://github.com/krzychu124/Cities-Skylines-Traffic-Manager-President-Edition/issues/218): Deleting, upgrading, or otherwise updating a road makes vehicles despawn instead of recalculating their route

# Solution

1. Upgrade the mod to version 10.18 or later.
2. Ensure you only have one copy of TM:PE subscribed (either Stable or Labs, not both)

# Fixed?

If not, please let us know: [[Report a Bug]]

Other problems? See: [[Troubleshooting]]