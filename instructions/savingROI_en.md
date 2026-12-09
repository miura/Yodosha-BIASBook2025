# How to Save a Selected Region

Kota Miura

A manual Region-Of-Interest (ROI) is often used for measuring that region or cropping a portion from the original image. ROI a key parameter in bioimage analysis workflow. To ensure reproducibility of the analysis workflow described in a paper, any manual ROI must always be saved and published together with the workflow. Below is an explanation of how to save a ROI, or a set or ROIs.



## Single ROI

As an example, let's open a sample image ([File > Open Samples > Blobs]). Using the rectangular selection tool, place a selection of any size with the mouse (Figure 1), then select [File > Save As > Selection…]. A file save window opens, allowing you to choose where to save the selection file. It is automatically given the name "blobs.roi", but you may change this name freely. However, since you would then lose track of which image the selection belonged to, if there is only one selected region it is best to just use the automatically assigned name. Save the file anywhere you like on your machine. When submitting a paper, it is good to attach it as one of the Supplementary Materials.

Now, let's check whether the selected region was saved correctly. First, remove the selection you just created from the blobs.gif image (click outside the selection, or choose [Edit > Selection > Select None]). Next, use [File > Open…] to select the blobs.roi you just saved. Confirm that the same ROI as before is placed on the image.



Figure 1

<img src="figs/blobsWithRoi.png" alt="image-20250224053043809" style="zoom:50%;" />



## A set of ROIs

To save multiple ROIs, first select [Analyze > Tools > Roi Manager…] to open the ROI Manager window. Each time you place a selection, click the "Add" button in the ROI Manager. The selected regions are then registered one after another in the ROI Manager. Figure 2 shows the state after placing three selected regions in this way (checking "Show All" displays all selected regions). The 8-digit numbers are the automatically assigned names of each selected region, and the three ROIs are registered and listed.

To save these three ROIs together, click the topmost ROI in the list, then hold Shift and click the bottommost ROI. This highlights the names of all the ROIs. Then click the "More>>" button at the bottom right, and a dropdown menu is displayed. Selecting "Save…" from this opens a window for saving the file. The window should be titled "Save ROIs…". The file name should default to "RoiSet.zip". You may change this to any name here, but be sure not to change the ".zip" extension. You can save it to any location you like. Clicking the OK button saves the threeROIs together as a single file.

To confirm that it was indeed saved, first close the ROI Manager. Also remove the ROIs on the image. blobs.gif should be in the same state as when it was first opened. Using [File > Open…] to specify and open the .zip file you just saved will automatically display the ROI Manager, which should list the three ROIs you just saved. Selecting "Open…" from the list displayed by "More>>" in the ROI Manager also lets you load a .zip file (or a .roi file) and open the list of ROIs in the same way.

Figure 2

![image-20250224053414476](figs/blobsWithMultipleROIs.png)
