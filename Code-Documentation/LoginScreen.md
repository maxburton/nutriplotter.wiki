This screen depends particularly on a global variable isLoggedIn which represents the username of the logged in account or null if not logged in. This distinction in value is used to determine if and which profile data should be requested.

|LoginScreen|
|:----|
|async +login|
|async +logout|

login
---
Attempts to log the user in via the facebook expo api. If successful, it sets global.isLoggedIn to the Facebook username.

logout
---
Resets global isLoggedIn to null and forces the screen to refresh.