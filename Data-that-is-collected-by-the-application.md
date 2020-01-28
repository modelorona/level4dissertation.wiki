### Current (wip)
* When a phone call starts and stops (the app does not know who you talk to or nor does it record the call)
* App usage within sessions
    * A session is defined as the time between an unlock and a lock of the screen. App usage is made of up the following data points collected per each app used in the session.
        * Session start/end time
        * App name
        * App package
        * App category
        * Total time used
        * Total time in foreground
        * Last time visible (Android 10+)
        * Last time foreground service used (Android 10+)
        * Total time foreground service used (Android 10+)
        * Total time visible (Android 10+)

### Currently planned for addition
* location categories (when location is on) [location](https://github.com/carat-project/carat-android/blob/master/caratApp/src/main/java/edu/berkeley/cs/amplab/carat/android/receivers/LocationReceiver.java)
* what activity is the user doing [google activity transition](https://developers.google.com/location-context/activity-recognition)
* when a call is occurring


### May be implemented in the future
* https://developer.android.com/reference/android/app/usage/UsageStatsManager#isAppInactive(java.lang.String)
* https://developer.android.com/reference/android/app/usage/NetworkStatsManager
* how many times app has been launched [here](https://github.com/carat-project/carat-android/blob/f4242acf3fe8f7db9d2a47ac9af4940ac3eacd39/caratApp/src/main/java/edu/berkeley/cs/amplab/carat/android/UsageManager.java#L244)
* location categories (when location is on) [location](https://github.com/carat-project/carat-android/blob/master/caratApp/src/main/java/edu/berkeley/cs/amplab/carat/android/receivers/LocationReceiver.java)
* what activity is the user doing [google activity transition](https://developers.google.com/location-context/activity-recognition) (from masters student, briefly mentioned)
* when a headset has been connected, for music or calls
* when charging is happening
* when a call is occurring