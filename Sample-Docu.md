### Architecture ###

MVVM and Clean Architecture
 - MVVM pattern separate the development of user interface from the development of business logic.

      **INSERT THE IMAGE DIAGRAM OF ARCHI AND REPOSITORY PATTERN HERE!**

### Project Structure ###
| Module | Responsibility |
| --- | --- |
| `app` | This module is responsible for data representation, This module are strictly for the creation of <b>Fragment</b>, <b>Activity</b>, <b>ViewModel</b> and <b>Adapter</b>. |
| `ui` | This module is responsible for the app styling integration and also put all the common resources here ex. **layout**, **dimens**, **string**, **font**, **colors**, **drawable**, **etc**. |
| `buildSrc` | This module is responsible to share all dependencies and it's versions for all modules. |
| `data` | This module is responsible for making a decision wether we will fetch the data from the remote source or local source and also we can do a data manipulation right here.|
| `domain` | This module is responsible for the **data classes[model]**, **util dispatcher** and **api safe call exception**.|
| `local` | This module is responsible for the local source, local **DTO[Data Transfer Object]**, and also for caching integration like **Room Database**, **DataStore**, **etc**.|
| `network` | This module is responsible for the remote source, remote **DTO[Data Transfer Object]**, and api integration.|

