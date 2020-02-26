## Play Store Users: How to update to Trackbook v2.0.0

### Why?
Google regularly uppes the SDK-requirements for apps in the Play Store. Currently (February 2020) apps need to target at least Android 9. With `targetSdkVersion 28` a seemingly [minor change](https://developer.android.com/about/versions/pie/android-9.0-changes-all#compat) affected Trackbook. From that target version on loading of older trackbook files failed(*). That caught me honestly by surprise. Luckily there is still a way, to convert your old trackbook recordings to the new format. Sadly it is quite complicated:

### Steps to convert old Trackbook recordings
* Make a copy of all files ending in `.trackbook` in the folder `/Android/data/org.y20k.trackbook/files/tracks/` on your device
* Install a GitHub version of Trackbook [v1.2.2](https://github.com/y20k/trackbook/releases/tag/v1.2.2)
* Start Trackbook v1.2.2
* Copy back the .trackbook-files into the folder `/Android/data/org.y20k.trackbook/files/tracks/`
* Start Trackbook v1.2.2 again - you old recordings should be there
* Install a GitHub version of Trackbook [v2.0.1](https://github.com/y20k/trackbook/releases/tag/v2.0.1)
* Start Trackbook v2.0.1
* Make a copy of all files and folders in `/Android/data/org.y20k.trackbook/files/` – that includes the folders `gpx`, `temp`, `tracks`, as well as the file `tracklist.json`.
* Install the Play Store version of Trackbook again
* Start Trackbook the Play Store Trackbook
* Copy back the previously saved files and folders to `/Android/data/org.y20k.trackbook/files/`
* Start Trackbook the Play Store Trackbook again
* You are done.

(*) The real technical reason for that was: Trackbook was storing Android [Location](https://developer.android.com/reference/android/location/Location) objects using the GSON library. Although storing objects of that type without a custom de/serializer was always discouraged. I found out that it worked ... until - enter targetSdkVersion 28 - it didn't. And since we are here dealing with already written files, a custom serializer would come too late. 