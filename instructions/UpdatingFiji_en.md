# How to Keep Fiji Up to Date

20241021 Kota Miura



Selecting [Help > Update] from the Fiji menu brings up a small window with a progress bar, as shown in Figure 1, and the process of automatically checking the current update status of Fiji online begins for a while.



![image-20241021032746950](figs/scanningUpdates.png)

Figure 1: The window scanning the update status



After this process, a window named "ImageJ Updater", as shown in Figure 2, is displayed.

![image-20241020173940739](figs/ImageJUpdaterWindow.png)

Figure 2: The ImageJ Updater window



This is the result of checking the update status of the various libraries and plugins installed in your Fiji. 

The "Name" column shows the name of the library or plugin, "Status/Action" shows the update status, and "Update Site" shows the abbreviation of the server that manages that library or plugin. A row whose update status is "Update it" indicates that a newer version of that library or plugin is available and can be updated. Clicking the "Apply Changes" button as it is will start the update. When the update is complete, a message "Updated Successfully. Please restart ImageJ!" is displayed to that effect, so click the "OK" button and restart Fiji; you can then use Fiji with both Fiji itself and its plugins up to date.

If nothing is displayed in the window in Figure 2, this means everything is already up to date, so you can press the "Cancel" button to stop the update process.

Note that a row in the ImageJ Updater displaying "Install it" is a library or plugin to be newly added — this is a library newly required by the overall Fiji system, or a library that an already-installed plugin has newly come to depend on, and it will be newly installed together with the update process above.
