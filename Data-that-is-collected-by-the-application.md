### Current
* App usage within sessions
    * A session is defined as the time between an unlock and a lock of the screen. App usage is made of up the following data points collected per each app used in the session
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


### May be implemented in the future
* https://developer.android.com/reference/android/app/usage/UsageStatsManager#isAppInactive(java.lang.String)
* https://developer.android.com/reference/android/app/usage/NetworkStatsManager