SUPERSEDED BY VERSION 2

### Goal
Create a logger that can save non-identifiable (?) information about the user's usage statistics using the UsageStats API. Ideally this would be saved on the device and processed on the device. However, various designs will have to be considered that explore the exporting of data while still being ethically correct.

The first implementation will focus on getting the required data and storing it internally on the device, using the Room API provide by Google, which is a layer over SQLite.

### Initial research
Initial research focused on trying to see how SQLite stores data in regards to size. It would be good to have some estimates of how much storage space is used so that the application does not overwhelm the user device.

https://www.sqlite.org/limits.html

https://www.sqlite.org/datatype3.html

### Design
The current setup of the device database is shown below in the diagram.

![database design](https://i.ibb.co/VvyQwXY/Android-Room-DB.png)

The insertion and retrieval of data is handled by the Android Room persistence library. At the moment, data can only be added, retrieved, and deleted. Other functions are currently not deemed important.

### Data collected
timestamp

lastTimeVisible()

packageName()

lastTimeUsed()

lastTimeInForeground()

totalTimeForegroundUsed()

totalTimeInForeground()

totalTimeVisible()

*to think about* -> [NetworkUsage API](https://developer.android.com/reference/android/app/usage/NetworkStatsManager#top_of_page)

[ApplicationInfo API](https://developer.android.com/reference/android/content/pm/ApplicationInfo.html)

### Implementation
The current idea is for the app to log data 6 times every day, in 4 hour intervals. This will allow me to see if the internal storage fills up quickly and if I would be able to increase the data collection rate. It will also see if it makes more sense to slow it down.

The service would ideally be a background service that runs at specified times exactly. However when exploring the options to do this, a more battery optimised method would be to use WorkManager. AlarmManager could also be used, to run exactly when specified. That being said, the end result may be a combination of the two, or just try to be as efficient as possible and use WorkManager. 

The first version will use WorkManager.

[This link](https://developer.android.com/topic/libraries/architecture/workmanager/how-to/recurring-work) contains some information about creating recurring tasks.


### Some thoughts on making it non-obtrusive
https://developer.android.com/reference/androidx/work/Constraints.Builder could use this to set constraints.
The trial run will not have any constraints, as to see how intense it will be on the user's device

22/10/19 -> switch to JobIntentService from AsyncTask to allow usage of AlarmManager. Since AlarmManager should be more battery intensive, it requires services

https://stackoverflow.com/questions/40440710/background-service-using-alarm-manager

https://stackoverflow.com/questions/10684077/alarmmanager-not-working

https://proandroiddev.com/a-fusion-between-workmanager-and-alarmmanager-fe188e8b53dc

https://www.andreasschrade.com/android-how-to-workmanager


### Problems faced with the alarm manager
* Battery optimiser needs to be turned off explicitly for the app to run reliably.
* The UsageStats api will give package names of apps that may have been very recently uninstalled, and these have to be saved as just package name.
* Random null pointer when doing conversion from list<map> to string (fixed by taking into account uninstalled apps)


## Version 1 ready to be tested with people for stability for a couple days (most likely a week).
* Could not use PreferenceManager as it was deprecated
* SharedPreference for storing user ID
* Take test only once
* First background task begins at exactly (or very close to) midnight and then fires every 4 hours.
* Must not have battery optimisation turned on
* Short welcome text
* Used Ryan's ideas but not code -> modified to be updated
* Alert dialogs to let user know if score was saved or not
* Takes application usage times and category
* Location?