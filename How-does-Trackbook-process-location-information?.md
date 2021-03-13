# Relevant classes
* [TrackerService](https://github.com/y20k/trackbook/blob/v2.0.10/app/src/main/java/org/y20k/trackbook/TrackerService.kt)
* [LocationHelper](https://github.com/y20k/trackbook/blob/v2.0.10/app/src/main/java/org/y20k/trackbook/helpers/LocationHelper.kt)
* [TrackHelper](https://github.com/y20k/trackbook/blob/v2.0.10/app/src/main/java/org/y20k/trackbook/helpers/TrackHelper.kt)

## TrackerService
* Android Service
* gathers location information
* is started when the app is in foreground
* is started when location recording is started
* continuously receives Location fixes from the Android system by registering [LocationListener](https://developer.android.com/reference/android/location/LocationListener)s
* holds `currentBestLocation`
* when a recording is active, `currentBestLocation` is periodically evaluated and, if good enough, saved to a track.

### LocationHelper.isBetterLocation
* function that compares the quality of two locations to determine `currentBestLocation`
* function was adapted from an official Google code sample (see [Maintaining a current best estimate](https://android-doc.github.io/guide/topics/location/strategies.html#BestEstimate))
* takes into consideration: age of the location, accuracy of the location, location provider (GPS or Network)
* relevant code:
```
return when {
    isMoreAccurate -> true
    isNewer && !isLessAccurate -> true
    isNewer && !isSignificantlyLessAccurate && isFromSameProvider -> true
    else -> false
}
```

### TrackerService.periodicTrackUpdate
* periodically adds a waypoint derived from `currentBestLocation` to a recording
* `Keys.ADD_WAYPOINT_TO_TRACK_INTERVAL` determines the time interval for this

### TrackHelper.addWayPointToTrack
* adds a location to a track if the following conditions are met: isRecentEnough && isAccurateEnough && isDifferentEnough
* this is necessary because sometimes `currentBestLocation` is not good enough to be added to a track - for example when exiting a building or tunnel. Locations coming from the Network providers can sometimes be very bad, they are often several hundred meters off.
* relevant code
```
val shouldBeAdded: Boolean = (LocationHelper.isRecentEnough(location) &&
                              LocationHelper.isAccurateEnough(location, locationAccuracyThreshold) &&
                              LocationHelper.isDifferentEnough(previousLocation, location))
```

### LocationHelper.isRecentEnough
* location must not be older than `Keys.DEFAULT_THRESHOLD_LOCATION_AGE`
* note sometimes the `currentBestLocation` derived from `LocationHelper.isBetterLocation` is pretty old. That happens when due to clouds etc. an older and more accurate location fix has been determined to better than a newer less accurate one.

### LocationHelper.isAccurateEnough
* only locations which have a higher accuracy than set as a threshold in Settings should be added - see also [Location.getAccuracy()](https://developer.android.com/reference/android/location/Location#getAccuracy()))

### LocationHelper.isDifferentEnough
* only a location that differs significantly from the previous one is added to a recording.
* enables idle detection
* reason: without that check, when making a stop - say at a cafe -, many waypoints would be recorded. Each new and incorrectly added waypoint would add to the total recorded distance.
