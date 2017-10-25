# Background
## Lesion symptom mapping
Voxel-based lesion-symptom mapping (VLSM) has become a common method for localizing brain function (Bates et al., 2003), relating behavioral performance to the status of each voxel in the brain as lesioned/spared across a patient sample. Voxels where lesions covary with performance are inferred to relate to the behavior under investigation. Traditional VLSM assumes independence across voxels, but this assumption is unwarranted given spatial autocorrelation inherent to neuroimaging data and the non-random distribution of lesions (Husain & Nachev, 2007). Simulations show this assumption can lead to biased lesion-symptom maps, but that multivariate methods may reduce this error (Mah et al., 2014). Recently, such a multivariate method, support vector regression (SVR-LSM), has outperformed traditional VLSM (Zhang et al., 2014). 
## Support vector regression
Support vector machine (SVM) a machine learning method used to build predictive models of complex phenomena by applying patterns discovered in training set. SVR is adaptation of SVR to regression framework.

## Initial SVR-LSM implementation
Application to LSM developed by Zhang et al. (2014)
** Voxel values of lesion maps are features (1/0) 
** Behavioral vector used as target of training
** Back-project predictive hyperplane of trained model into brain space to visualize findings (SVR-β map)
** Determine voxelwise reliability via permutation testing and thresholding 

# Current Implementation
Adaptation of existing SVR-LSM (Zhang et al., 2014).

## New Features
* Clusterwise FWE correction via permutation testing
* Allows computation completely within MATLAB software
* Flexible handling of covariates via nuisance models
* Load/save configuration files
* Parallelization
* Output summary
* Model diagnostics

### Cluster-level correction
### Flexible handling of covariates 
Handled via nuisance model with statistical partialing out strategy. 
### Lesion-volume control methods
#### No correction
#### Direct Total Lesion Volume Control (dTLVC)
Direct total lesion volume control (dTLVC; Zhang et al., 2014), divide voxel values by sqrt of lesion volume
but does not affect spared (zero valued) voxels
#### Regress on Behavior
#### Regress on Lesion Data
#### Regress on Both
Regress lesion volume out of both lesion/behavior data 
Equivalent to addt’l predictor in a multiple regression


# Permutations
## 
## Diagnostic output

## Software Interface
### Choosing behavior and Specifying analysis options
### Adding and controlling covariates
### 
### Options Menu

## Output Files
The program makes various output files that can be viewed with the "View Results" button after an analysis has completed. Alternatively, the files can be found in your system file browser. If a Summary Output file was created, the View Results button will launch this HTML file in MATLAB's web browser.

### Output file structure
Output files are created in the output directory specified by the analysis (e.g. "my analyses"). The folder containing the analysis output will match the name of the analysis name specified by the graphic interface (e.g., "my new analysis"). Within this output folder, there will be another subdirectory indicating the date on which the analysis was run (e.g., "25-Oct-2017"), and within the date folder, there will be another subdirectory corresponding to the behavior under investigation and the tails specified in the analysis (e.g., "Naming, one-tailed (negative)"). All together, this path may look like /home/andrew/my analyses/my new analysis/25-Oct-2017/Naming, one-tailed (negative)/.

### Output created with or without permutation testing
Whether or not permutation testing is selected, the analysis will produce a number of files, including
* Beta map (unthresholded).nii: This file contains
* All lesion overlap.nii: This file contains a sum of all of the lesions for individuals included in the analysis. The values in this image correspond to how many individuals had lesions at the given point in the image. It will be named to match how many lesions contributed to the image (e.g., "All lesion overlap n=45.nii").
* Minimum lesion mask.nii: This file contains a binary mask indicating where the number of lesion in the patient sample exceeded the minimum lesion cutoff value in the analysis configuration. In other words, the analysis is restricted to voxels that have values of 1 in this image. The file in named to reflect the minimum lesion mask value specified in the analysis (e.g., Minimum lesion mask >=9.nii).
* overview.html: This file contains an overview of the analysis specification and results. 
* Analysis Parameters.mat: This file contains the parameters chosen for the analysis when it was conducted. This file can be loaded back into SVR-LSM GUI to view the analysis configuration later, shared with colleagues, etc. Note that this file may contain absolute paths to flies, which may need to be reconfigured if files are moved or the parameter file is viewed on a different system from the one on which it was created.
* rtemplate.nii: This file contains an SPM canonical template that is resliced to your sample's lesion space data to be used as an underlay in the summary output file. It simple has the same image dimensions as your lesion data. It can be deleted or ignored and does not play a role in the actual analysis.
* images subdirectory: This directory contains images displayed in the overview.html file, and plays no role in the actual analysis.

### Additional output created with permutation testing
If permutation testing for voxelwise and clusterwise thresholding is conducted, a subdirectory will be created that is named "Voxelwise p005 based on 1000 permutations," with the p value corresponding to the p voxelwise p value specified in the analysis and the number of permutations corresponding to that specified in the analysis.
#### Voxelwise thresholding output
* Beta value cutoff mask.nii: This file contains SVR-β values that correspond to the voxelwise critical P value specified for voxelwise thresholding in the analysis. Note that these values are different from voxel to voxel, which is different from traditional mass-univariate analyses.
* Thresholded P values: This file contains SVR-β values observed in the analysis translated into P values (based on permutation testing). If "Invert p-map" is selected in the analysis, then the values are 1-P so that .995 is equivalent to a P value of .005. This can assist with viewing in image viewing software. Otherwise, the values are raw P values, so that .995 corresponds to a P value of .995 (very not significant).
* Voxelwise thresholded bet map.nii:
* Voxelwise thresholded beta map_clustidx.nii:

#### Clusterwise thresholding output
* Largest clusters.mat: This file contains a list of volumes of the single largest clusters that survived voxelwise thresholding at each permutation step of the clusterwise permutation process. This list is sorted to determine the critical cluster size value corresponding to a requested clusterwise P value.
* Table of clusters.txt: This file contains a list of contiguous islands of SVR-β values that survive voxelwise thresholding. Each row corresponds to one cluster, sorted large to small. The first column contains the numbered identity of each voxel, which can be looked at visually in the Voxelwise thresholded beta map_clustidx.nii file. The second column contains P values for the clusters based on the permutation testing performed. A value of .05, for instance, in this column, indicates that a cluster was larger than 95% of those clusters that were generated at random during the permutation process, corresponding to a P value of .05. 
* Thresholded by cluster size.nii: This file contains SVR-β values that survive both voxelwise thresholding and clusterwise thresholding.

### Overview file
An overview file will be created 
specified folder, there will be created a subdirectory corresponding to the name 
## Appendix
### Analysis walk-through
