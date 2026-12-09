# How to Add Plugins to Fiji Using Update Sites

20241021 Kota Miura

(20261209 English version)

Adding plugins to Fiji can be easily done using a feature called "Update Sites". Below is an explanation of the procedure for installing the plugin MorphoLibJ.

## Adding a Plugin

Selecting [Help > Update] from the menu displays the ImageJ Updater window. If any updates are listed there as needed at this point, first perform the update as much as possible and restart Fiji before adding the plugin below (for this update procedure, see [How to Keep Fiji Up to Date](UpdatingFiji_en.md)). Updating existing plugins and adding a new plugin can be done at the same time, but if any error occurs after the update, it becomes harder to tell what caused it, so it is better to perform the two operations separately.

Now, if no update is needed, the ImageJ Updater should show nothing listed, as in Figure 1.

![image-20241020175549102](figs/ImageJUpdaterWindow_NoUpatesNeeded.png)

Figure 1: The ImageJ Updater window when everything is up to date

Here, among the buttons lined up at the bottom, click the "Manage Update Sites" button. A new window then appears.

![image-20241020175831820](figs/ManageUpdateSitesWindow.png)

Figure 2: The Manage Update Sites window.

What is listed here are servers each called an "Update Site" that hold the latest plugins, with each one's name (Name), URL, and a brief description (Description) given. The "3D ImageJ Suite" shown in Figure 2 is the plugin used in "2-5 Analysis of Three-Dimensional Tubular Structure Networks in Vascular Tumors". The checkbox at the left end of that row has a blue check in it. This indicates that the plugin is installed.

The name of MorphoLibJ's Update Site is "IJPB-plugins". You can find this by scrolling down the list in Figure 2; check it, then press "Apply and Close". A new line will then be added to the "ImageJ Updater" window, as shown in Figure 3. This is the file that will be installed.

![image-20241021033137809](figs/addingMorphoLibJ.png)

Figure 3: The ImageJ Updater with the newly listed file to be installed



Clicking the "Apply Changes" button in Figure 3 performs the download and installation, and the window in Figure 4 is displayed. Click OK and restart Fiji, and the plugin installation is complete.
