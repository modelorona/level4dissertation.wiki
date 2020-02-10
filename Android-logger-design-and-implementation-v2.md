[Paper 1](https://arxiv.org/pdf/1911.05683.pdf)
[Paper 2](https://dl.acm.org/citation.cfm?doid=3290605.3300398)
[Paper 3](http://www.bhevolution.org/public/document/usingmeasures.pdf)

After doing some research, papers 1 and 2 above, I decided that the next version of the logger should collect data during sessions. This will allow me to see what apps are used only when the phone itself is in use, which should greatly eliminate noise and unnecessary extra data.

Paper 3 describes how to grade the question answers, and which ones to reverse.

### Some potential problems
* I cannot estimate how large the data set will be. For individuals that use their phone a lot, this will be much much larger compared to individuals that do not use it much.
* This will most likely require me introduce a persistent notification as well as tell the user what data I collect. This is a double edged sword, as it allows me to be transparent and honest, and people may feel more at ease instead of wondering.
* The UsageStats API may not be updated as frequently as I need i.e. right after the user finishes interacting with the phone. A solution to this could be to schedule when data is collected, or at the end of the study. This would involve me saving the timestamps of start and end. A possible problem to this would be the longevity i.e. how long does UsageStats hold onto data for?

### Must do?
* ~~Introducing a persistent notification to keep the app alive~~ [commit](https://github.com/modelorona/level4dissertation/commit/18ec47e40cc02d043ce46f3209993f963f44f456)
* ~~Introducing a persistent service to keep track of when the screen is turned on and off~~ [commit](https://github.com/modelorona/level4dissertation/commit/18ec47e40cc02d043ce46f3209993f963f44f456)
* ~~Listen to screen lock/unlock for tracking session times~~ [commit](https://github.com/modelorona/level4dissertation/commit/92e6569248fb3173b39d0179b3302d719fd1acff)
* ~~Track session start and stop times~~ [commit](https://github.com/modelorona/level4dissertation/commit/04bb6d8e4ffda85c413d9c361ac2cb98a7e98086)
* ~~Database changes to account for session times~~ [commit](https://github.com/modelorona/level4dissertation/commit/f6884fb83d9847415a5a413ee9c477b00166d52c)
* ~~Reliably run the collecting task in the background~~ [commit](https://github.com/modelorona/level4dissertation/commit/f6f101fea19256c3080f9a614cc9220032fad9e0)
* ~~Add a CollectionEngine which orchestrates all of the various collectors (so more can be added easily later on)~~ [pull request](https://github.com/modelorona/level4dissertation/pull/3)
* ~~Implement all functionality in the Settings page~~ [pull request](https://github.com/modelorona/level4dissertation/pull/5)
* ~~Disallow starting of data until permissions are enabled~~ [pull request](https://github.com/modelorona/level4dissertation/pull/5)

### Should do?
* ~~Introduce the gathering of location data. Look at how previous papers did it and see if there's anything of value with it~~ [commit](https://github.com/modelorona/level4dissertation/commit/b6f6db0ca448eb9a82d0a42fe9c44c302489716e)
* Write tests
* ~~Integrate build system to build apk for easy downloads~~ [commit](https://github.com/modelorona/level4dissertation/commit/fc282a7f95ee46524b6a5bef34dc3eb6166167d0)
* ~~Restart the gathering service if the device is rebooted~~ [pull request](https://github.com/modelorona/level4dissertation/pull/2)
* ~~Restart the app/service if there is a crash~~ (will not do this right away, will let test on other's phones to see if any issues pop up)
* ~~Allow data collection to be toggled on/off~~ [commit](https://github.com/modelorona/level4dissertation/commit/ecb5811e09cf939658fad460896809fdb24edff3)
* ~~When opting out, copy the unique identifier to be submitted to the form~~ [pull request](https://github.com/modelorona/level4dissertation/pull/6)

### Could do?
* ~~The user is informed of what is being collected~~ (the user can see this by going into settings and clicking on Learn More
* Encrypt the data locally
* ~~Figure out how to backup the data to an external database while still preserving privacy~~ (database is encrypted at rest, the connection to the server is with https, and the server -> db connected uses tls/ssl)
* ~~Integrate app crash tracking service for initial tests.~~ [pull request](https://github.com/modelorona/level4dissertation/pull/6)

### Would do?
* See if network usage api could be of any use
* See if there are any other usage stats apis to use

### What should not change
* The current way of collecting usage stats data should not change. It should be parameterised, however, to be able to be called with different start and stop times.

### Some problems encountered
* ~~Android system does not let me listen explicitly to system broadcasts, and seems to kill them when I clear the app~~ UPDATE: solved with https://stackoverflow.com/questions/42126979/cannot-keep-android-service-alive-after-app-is-closed. also, no longer explicitly listen to broadcasts, DynamicEngine does this for me
* ~~The current version of the session tracker is awful [commit](https://github.com/modelorona/level4dissertation/commit/4eaa55075d0e0d8d0450dcbd6b10dc215eff2d7e). I definitely need to refactor (may use [this](https://github.com/pranavpandey/dynamic-engine?utm_source=android-arsenal.com&utm_medium=referral&utm_campaign=7478))~~ UPDATE: switched to DynamicEngine and it works great.
* ~~UsageStats does not give me session data for the specified time period, it seems. No apps show when exploring small intervals~~ UPDATE: this was due to me not enabling the usage stats api permission on the phone. it was 2am, give me a break. still unsure about the accuracy of the api, as the documentation does not mention such small intervals, but will continue on with it
* ~~Adding new collection/tracker services is not easy, as they have to be managed in multiple places. I need to make a manager for them~~ UPDATE: this was fixed by creating the ServiceEngine class to manage services [pull request](https://github.com/modelorona/level4dissertation/pull/5)
* Some phones are much more aggressive with keeping the application alive. No current fix for this.(huawei)
* Does not auto-restart on all devices, tested with huawei and failed. (https://stackoverflow.com/questions/48166206/how-to-start-power-manager-of-all-android-manufactures-to-enable-background-and)
* some battery savers are more aggressive -> auto re-enable after a certain time
* some phones have lower ram amount, and even though app does not use much it may still kill
* some phones completely prevent background processing, and is not pleasant