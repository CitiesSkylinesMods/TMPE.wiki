# Symptom

You see an error message similar to the following (either on-screen or in the log file):

* `GetColors(): format not supported [System.NotImplementedException]`

# Cause

This error is not caused by TM:PE.

It's caused by putting invalid file in to the `brushes` folder.

# Solution

> Thanks to Double Drick for this solution!

Check your `brushes` folder and remove any invalid images (eg. heightmaps) that the brushes tool won't recognise.

# Fixed?

If not, check the internet - there may be similar issues with unrecognised files in other folders.

Something else? See: [[Troubleshooting]]