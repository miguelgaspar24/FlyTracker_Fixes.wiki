# Welcome to the FlyTracker_Fixes wiki!

Here I will explain how to use the different tools in this repository.
Please note that you will require Matlab installed on your computer. As of now, these fixes are based on FlyTracker version 1.0.4, and have been tested and working on the following version of Matlab:

- R2015a
- R2016b
  

### FlyTracker MultiFix
This fix will allow FlyTracker to calculate all relative features between all flies, irrespective of the number of individuals. This means that these features will be added to the *-feat.mat file, exported in the output .xls/.csv file, and exported as .mat files into the JAABA folder.

1. Go to the directory where your FlyTracker folder is located, then go into the 'tracking' subfolder.
2. Once there, simple replace the 'feat_compute.mat' file with the one contained in FlyTracker MultiFix.

All done!
  
### FlyTracker Patch
This fix has been developed for those who have already data tracked by previous versions of FlyTracker, and are thus missing relative features, and wish to have those missing features available without going through the lengthy process of tracking all their data again with FlyTracker MultiFix. This group of scripts simply computes the relative features and adds them to the already present *-feat.mat file, while also regenerating the output .xls/.csv files and the respective JAABA folder.

1. After downloading and extracting the patch folder to your directory of choice.
2. Open 'main_patch.m'.
3. Set the 'folderspath' variable to the path where you have your videos and FlyTracker output folders that you wish to patch:     folderspath = 'I:\HAVE\FLYTRACKER\FOLDERS\HERE\'
4. Run the script.

- If the patch is successful, a message box will appear telling  the user everything went smoothly.
- If any errors occur during the patch, an error box will show up, informing the user of how many errors happened, and in which of the attempted patched folders those errors occurred. The user should then look for a log entitled 'error_log.txt' where a trace of the error can be found. After any error has been redressed, the user should delete the error log(s) to get the success message box.
  

Within FlyTracker MultiFix, there are also a couple of helper scripts:
- 'truncator': if the user needs, for some reason, to revert their *-feat.mat files back to a format without any relative features, they can load the desired 'feat' variable into Matlab's workspace, set the 'folder' variable to the location of that file, and the corresponding file will be truncated to include only personal features.
- 'matrix_comparison': if the user suspects that somewhere along the patching process pre-existing data relating to personal features has been altered, this script will compare the personal features of the *-feat.mat file before and after patching (provided the user kept a copy of the files before attempting to patch), returning a value of 1 if, and only if, every single value of the personal features are identical.