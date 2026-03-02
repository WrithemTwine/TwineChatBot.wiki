## This tab represents the Entity Framework Core Database provider settings: app v2.0.1.6

### This tab is generally unused day-to-day within the app.

These strings are specific to each database provider, and necessary to connect to the database. 
- If you change these settings after establishing the database, 
  * you can detach (misconfiguring these strings) from the database provider and it won't load into the app, or 
  * also re-attach the database to the app
- You can change database providers for the app
  * Update the setting(s) here, then you can switch database providers. 
You're responsible for migrating the data into a new database, or use this app as a separate instance to create a new database in the new provider,
  * transfer the data between the databases, 
  * edit the main app database strings to connect to the new database, and 
  * then use the app release for the new database provider to connect the data to the app.
* The changes here require the app to restart.

<img width="909" height="904" alt="image" src="https://github.com/user-attachments/assets/1e66e07e-60b0-4bdc-b6dc-0a9ad2ac4683" />
