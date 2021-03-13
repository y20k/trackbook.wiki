`TrackerService.kt`
* Android Service
* gathers location information
* is started when the app is in foreground
* is started when location recording is started
* continuously receives Location fixes from the Android system by registering LocationListeners
* holds `currentBestLocation`

`LocationHelper.isBetterLocation`
* function that compares the quality of two locations to determine `currentBestLocation`
* function was adapted from an official Google code sample

`TrackerService.periodicTrackUpdate`
* periodically adds the `currentBestLocation` to a track recording
* `Keys.ADD_WAYPOINT_TO_TRACK_INTERVAL` determines the time interval

`TrackHelper.addWayPointToTrack`
* adds a location to a track if the following conditions are met: isRecentEnough && isAccurateEnough && isDifferentEnough

`LocationHelper.isRecentEnough`
* location must not be older than `Keys.DEFAULT_THRESHOLD_LOCATION_AGE`
* note sometimes the `currentBestLocation` derived from `LocationHelper.isBetterLocation` is pretty old. That happens when due to clouds etc. an older and more accurate location fix has been determined to better than a newer less accurate one.

`LocationHelper.isAccurateEnough`
* only locations which have a higher accuracy than set as a threshold in Settings should be added - see also [Location.getAccuracy()](https://developer.android.com/reference/android/location/Location#getAccuracy()))

`LocationHelper.isDifferentEnough`
* only a location that differs significantly from the previous one is added to a recording.
* enables idle detection
* reason: without that check, when making a stop - say at a cafe -, many waypoints would be recorded. Each new and incorrectly added waypoint would add to the total recorded distance.
