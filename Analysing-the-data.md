### Potential ideas
* Partition the SIAS score into discrete values as well as the data along with it. This will not give me a definite score but more of a range. Could be better for ML learning algorithms.
* federated ML across devices, so that data does not have to leave, but for this will need a lot of data to be effective (won't do as not enough time)
* basic statistical analysis?

## Data analysis platform
All data was transferred from remote database to local database to ensure that original data is not deleted. All modifications will be saved to the local database.

The first step is to pre-process all of the data.

The second step will be to see how to combine it into one dataframe (pandas) and then research classifiers as well as run it through the analysis methods of the previous projects and compare with the previous results.

The last step will be to choose the best classifier and try to optimise its parameters.

(subject to change)

## Requirements

### Must Have
* Fix missing and unknown categories for apps as well as undefined application names
* Remove IDs that were test/throwaway from the set of user IDs
* Test with various combinations of the data.
* Generate related charts and graphs.

### Should Have
* Partition location data by session times (throw away all locations that are not captured during sessions?)
* Partition session data between device versions since android 10 is able to collect more data.

### Could Have
* Switch between different classifiers or settings.


### Would have
* Interactive prompt to run data analysis.

## Things to consider (may be problematic)
* GPS drift and how it's handled by the Location APIs
* Which location categorisation API to use (Google looks to be the best)
* Differences in how data is gathered in this experiment compared to previous, due to api changes or else
* Not everyone will have android 10+ devices, so usage stats API will not give extra data

## Problems experienced
* Not all apps are in the Google play store so I need to either look at other stores or manually fill in the missing data.
* There seems to be some rate limiting set by Google, most likely to prevent bots.
* Some apps are not on the Google Play Store (i.e. samsung apps, xiaomi powersaver), and so the categories for these are filled in manually. Some bias or innaccuracy may be present here, but the method for this is to see what categories Google Play store gives similar apps like this. (The category "System" is given to those unknown apps that are obviously part of the system)
* Some "undefined" applications (uninstalled) have to be kept as such, and then processed before data analysis. Easier to leave unchanged than to have to go through session data and change it there.
* DataGrip seems to have some problems exporting data without truncating it.
* PackageManager label does not seem to be the same as application name? This results in app names being shortened and not matching with any known. Some can be figured out but others are just one word ("Galaxy") and there are multiple variations on it ("Galaxy Buds", "Galaxy Themes", "Galaxy Store")