# Welcome to the FlyTracker_Fixes Wiki!

Here I will explain how to use the files found in this repository.
Please note that you will require Matlab installed on your computer. As of now, these fixes are based on FlyTracker version 1.0.5, and have been tested and working on the following version of Matlab:

- R2015a
- R2016b

### FlyTracker Patch
1. Go to [FlyTracker](http://www.vision.caltech.edu/Tools/FlyTracker/)'s webpage, and download the latest version (1.0.5 as of writing this wiki).
2. Download this repo and extract its contents to your directory of choice.
3. Replace the corresponding files in your FlyTracker-1.0.5 installation with the ones downloaded from this repo:

      *  "feat_augment.m", "feat_compute.m", and "tracker_job.m" will be found in the "FlyTracker-1.0.5 -> tracking" folder;

      * "writeJAABA.m" and "writeXls.m" will be found in the "FlyTracker-1.0.5 -> tracking -> utilities" folder.

4. You now ready to start tracking all your animals and get all that juicy data!

### Output Data Structure
For two animals:
The structure of data output by FlyTracker remains unaltered:
* one "[filename]-feat.mat" file;
* one "trx.mat" file;
* one "perframe" folder within the "[filename]_JAABA" folder;
* one xls file within the "[filename]-trackfeat" folder, with personal and relative data per animal in each sheet.

For more than two animals:
Relative features are computed in a pairwise manner. In the simplest case, with 3 animals, we will get:
* three "[filename]-feat.mat" files: "[filename]-feat_1_2.mat", "[filename]-feat_1_3.mat", and "[filename]-feat_2_3.mat";
* three "trx.mat" files: "trx_1_2.mat", "trx_1_3.mat", and "trx_2_3.mat";
* three "perframe" folders within the "[filename]_JAABA" folder: "perframe_1_2", "perframe_1_3", "perframe_2_3";
* three xlsx files within the "[filename]-trackfeat" folder: "[filename]-trackfeat_1_2.xlsx", "[filename]-trackfeat_1_3.xlsx", and "[filename]-trackfeat_2_3.xlsx".

Therefore, for each pairwise comparison, one of each kind of file is generated, containing the data relative to that pair of animals (e.g., data for animals 2 and 3 are contained in the "_2_3"-suffixed files). This means that:
* the more animals you track, the more files you will generate, which consumes time and disk space;
* it is very important to correct animal identities after tracking is complete using the "visualizer.m" program, AND to establish beforehand how to identify each animal in a consistent manner so that one can easily know which animal's data is within each file (e.g, I can identify the male fly as animal1, the wildtype female as animal2, and the mutant female as animal3; for all my experiments, these must the identities I give attribute to all flies, i.e., all male flies are attributed the animal id of 1, and so on). 

### Integration with JAABA
In order to use JAABA for classification on experiments that have more than two animals, a few changes need to be made when initiating a new project. After selecting "eyrun_norm" as the Target Type, and entering your behavior name, you MUST add a suffix in the form of "_n_m", where n and m are the identities of the flies whose behavior you want to classify, to the following fields:
* "Tracking Data File Name";
* "Output/Score File Name";
* "file.perframedir" Value, which is accessed by clicking on the "Advanced" button.

This means that any classifier you apply in JAABA will apply only for that specific pair of animals; moreover, the scores files exported from JAABA will be in the form of "scores_[BehaviorName]_n_m.mat", which means that if you classify all three pairs, you will generate three different scores files for each behavior you classify.