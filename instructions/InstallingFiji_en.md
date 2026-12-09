# How to Install Fiji

20241021 Kota Miura
(Updated, English Version 20261209)

## Download and Installation

Visit the Fiji website linked below, download and install the installer that matches the machine you are using.

Fiji  
https://fiji.sc/

<img width="500" alt="image" src="https://github.com/user-attachments/assets/55efa340-5011-42e9-b6b5-703d3c4a6abe" />

Clicking the arrowhead at the right end of the green banner lets you choose the installer for the OS you are using.

## Notes for Windows Machines

There are installers for **arm64** and **x86-64**. To find out which system type your machine is, you can check under Settings > System > About.

It is best to place Fiji on the desktop. This is to avoid errors that can occur due to path-related issues on Windows, or permission issues when adding or modifying files.

Almost all recent machines are 64-bit, but older laptops are occasionally 32-bit machines. You can check this by selecting OS Settings > System > About, where it will state whether the machine is 32-bit or 64-bit. If your machine is 32-bit, you can find the installer by clicking "More Downloads".


## Notes for Mac Machines

The CPUs of recent Macs such as M1, M2, and M3 are of a type called arm64 (also referred to as Apple Silicon Macs), which handles computation instructions differently from general Intel CPUs (abbreviated as x86, x64, etc.). Choose and download the installer (Apple Silicon or Intel) that matches your CPU type.

## Citation

Note that when publishing analyses performed with Fiji in a paper, you must always cite the following reference.

Schindelin, J., Arganda-Carreras, I., Frise, E., Kaynig, V., Longair, M., Pietzsch, T., … Cardona, A. (2012). Fiji: an open-source platform for biological-image analysis. Nature Methods, 9(7), 676–682. [doi:10.1038/nmeth.2019](https://doi.org/10.1038/nmeth.2019)

## Version Numbers

When reporting Fiji in a paper, it is essential to state the version number you used. The version number can be found in several ways, as described below.

#### Displayed in the information bar when Fiji is launched.

![image-20241021152528113](figs/FijiMenuBar.png)

Following this example, you would write it in a paper as follows, for instance:

```
Fiji version 2.14.0/1.54f was used for image analysis (Schindelin et al, 2012)
```

#### Finding it from the menu
Selecting [Plugins > Utilities > ImageJ Properties] opens a window with a long text file named "Properties". Look for the line "IJ.getVersion" in it, where the version number is written.

![image-20241021160243958](figs/IJproperties.png)



#### Finding it via a script

If using a Jython script, you can also find it as follows:

```
from ij import IJ

print(IJ.getVersion())
#  IJ.getVersion: 2.14.0/1.54f
```

### Plugin Version Numbers

In a paper, you should also state the version numbers of the plugins you used. It is not uncommon for the calculation method to change depending on the version number.

The version number can be found using the ImageJ Updater feature. Selecting [Help > Update...] from the menu will automatically scan the status, after which the ImageJ Updater window is displayed. Click the "Advanced Mode" button at the bottom of the window to change the display, and then select "View all files" from the "View Options" dropdown menu on the second line from the top. This will display all of Fiji's files, as shown in the figure below.

![image-20241021153631008](figs/updaterViewAllFIles.png)

In this state, type "Morph", the beginning of MorphoLibJ, into the "Search" field at the top to narrow down the list. This will list the matching files, as shown in the figure below. Clicking plugins/MorphoLibJ_.jar displays the details of this file in the "Details" field on the right.

![image-20241021154543191](figs/MorphoLibJversion.png)



Among this information, the three-digit number in the file name following "File:" (here, 1.6.3) is the version number of the MorphoLibJ you are using. Therefore, in a paper, you would write it as follows:

```
For 3D connected component analysis, MorpholibJ version 1.6.3 was used (Legland et. al. 2016).
```
