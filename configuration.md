There are three main sections to the plugin configuration settings. 

- *Plugin Settings*  

  - *Refresh Frequency*  
  Set this value to the number of seconds between announcement 
updates. A value of 15 means that all plugin device announcements
will be refreshed every 15 seconds.

- *Plugin Update Notifications*  
  The plugin update notification settings tell the plugin to 
alert you when a new version of the plugin is available. To 
enable notifications, check the appropriate box and enter a 
valid email address. This facility also requires that the 
user enable Indigo’s ability to send and receive email 
messages. The plugin does not send messages on its own or 
collect any information about usage. All personal information 
is stored on the user’s machine.

- *Debugging*  
The Announcements plugin takes advantage of Indigo 7's enhanced 
debug logging facility. The default for logging is "Warning" which 
will alert you only to issues that you may want to address. Select 
"Informational Messages" to see select notifications of plugin 
activity. The logging levels are inclusive of "higher" levels. In 
other words, if you set the level to Informational Messages, 
you'll also receive all Warnings, Errors and Critical messages.

![Plugin Configuration Dialog](img/img_plugin_config_dialog.png)
