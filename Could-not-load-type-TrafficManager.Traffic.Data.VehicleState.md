## Symptom

You see an error on-screen or in the [log file](./Share-your-Cities-Skylines-log-file) like this:

* `Could not load type 'TrafficManager.Traffic.Data.VehicleState' from assembly ...`

This happens if you upgrade from TMPE v10.x to v11.x.

## Cause

It's caused by **CSUR_TMPE_Laneconnector_Fix** mod which is now obsolete.

## Solution

* Unsubscribe or delete **CSUR_TMPE_Laneconnector_Fix** mod
* Exit game to desktop to flush out the old lane connector fix mod from RAM (otherwise problems will continue)
* Subscribe and enable the [CSUR ToolBox](https://steamcommunity.com/sharedfiles/filedetails/?id=1959342332)

## Fixed?

If not, [please contact **authors of CSUR project**](https://steamcommunity.com/sharedfiles/filedetails/?id=1959216109) for assistance.

Other issues? See: [[Troubleshooting]]