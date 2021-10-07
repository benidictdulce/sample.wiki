### Architecture ###
MVVM and Clean Architecture
 - MVVM pattern separate the development of user interface from the development of business logic.

      **INSERT THE IMAGE DIAGRAM OF ARCHI AND REPOSITORY PATTERN HERE!**

### Project Structure ###
**app** - This module is responsible for data representation, This module are strictly for the creation of Fragment, Activity, ViewModel and Adapter.

- app
    - login
	- register
	- dashboard

**ui** - This module is responsible for the app styling integration and also we will put all the common resources here ex. layout, dimens, colors, drawable, etc.

**buildSrc** - This module is responsible to share all dependencies and it's versions for all modules.

**data** - This module is responsible for making a decision wether we will fetch the data from the remote source or local source and also we can do a data manipulation right here.

**domain** - This module is responsible for the handling of data classes [model], util dispatcher and api safe call exception.

**local** - This module is responsible for the local source and also for caching integration like Room Database, DataStore, etc. 

**network** - This module is responsible for the remote source we also do th api integration in this module.

 
 
 
 
