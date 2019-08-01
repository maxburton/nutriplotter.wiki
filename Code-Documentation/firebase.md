The firebase file represents a configuration file referenced whenever a database object is required for interaction with the application's [database](https://nutriplotter.firebaseio.com).

|Attribute |Value|
|:---|:---|
|authDomain|nutriplotter.firebaseapp.com|
|databaseURL|https://nutriplotter.firebaseio.com|
|projectId|nutriplotter|
|storageBucket|nutriplotter.appspot.com|

The apiKey has been excluded from this page.

The configuration then either initialises the database as an app (if it does not already exist) or proceeds to return a firebase app instance already in use.