# Welcome to the FlyTracker_Fixes wiki!

Here I will explain how to use the different tools in this repository.
Please note that you will require Matlab installed on your computer. As of now, these fixes are based on FlyTracker version 1.0.4, and have been tested and working on the following version of Matlab:

- R2015a
- R2016b


### FlyTracker MultiFix
This fix will allow FlyTracker to calculate all relative features between all flies, irrespective of the number of individuals. This means that these features will be added to the *-feat.mat file, exported in either the output .xls/.csv file(s), and exported as .mat files into the JAABA folder (along with their respective derivatives).

Go to the directory where your FlyTracker folder is located, then go into the 'tracking' subfolder.

![](file:///C:/Users/Sol/Desktop/tracker_directory.png)


Once there, simple replace the 'feat_compute.mat' file with the one contained in FlyTracker MultiFix.