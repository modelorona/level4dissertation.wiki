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

*to think about* -> [NetworkUsageAPI](https://developer.android.com/reference/android/app/usage/NetworkStatsManager#top_of_page)
