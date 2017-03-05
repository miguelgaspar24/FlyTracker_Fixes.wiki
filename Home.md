# Welcome to the FlyTracker_Fixes wiki!

Here I will explain how to use the different tools in this repository.
Please note that you will require Matlab installed on your computer. As of now, these fixes are based on FlyTracker version 1.0.4, and have been tested and working on the following version of Matlab:

- R2015a
- R2016b
  

### FlyTracker MultiFix
This fix will allow FlyTracker to calculate all relative features between all flies, irrespective of the number of individuals. This means that these features will be added to the *-feat.mat file, exported in either the output .xls/.csv file(s), and exported as .mat files into the JAABA folder (along with their respective derivatives).

1. Go to the directory where your FlyTracker folder is located, then go into the 'tracking' subfolder.
2. Once there, simple replace the 'feat_compute.mat' file with the one contained in FlyTracker MultiFix.

All done!

  
### FlyTracker Patch
This fix has been developed for those who have already data tracked by previous versions of FlyTracker, and are thus missing relative features, and wish to have those missing features available without going through the lengthy process of tracking all their data again with FlyTracker MultiFix. This group of scripts simply takes the *-feat.mat file already present and computes the relative features, while also regenerating the output .xls/.csv files and the respective JAABA folder.

After downloading and extracting the patch folder to your directory of choice, open 'main_patch.m' and set the 'folderspath' variable to the path where you have your videos and FlyTracker output folders that you wish to patch:

folderspath = 'I:\HAVE\FLYTRACKER\FOLDERS\HERE\'

You are then ready to run the script. After a successful patch, a message box will appear telling  the user everything went smoothly. If any errrors occur during patch, an error box will show up, informing you of how many errors happened, and in which of the attempted patched folders you should look for an error log entitled 'error_log.txt' where a trace of the error can be found.