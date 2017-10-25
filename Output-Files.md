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
* Voxelwise thresholded beta map.nii: This file contains voxels that meet the voxelwise critical value specified in the analysis. 
* Voxelwise thresholded beta map_clustidx.nii: This file takes the Voxelwise thresholded beta map.nii and replaces each discrete cluster with a number label that can be looked up in the Clusterwise thresholding output subdirectory file "Table of clusters.txt." Note that this file does not reflect apply the clusterwise thresholding, so many cluster labels may be present. Most or all of these will not meet the critical cluster threshold criterion.

#### Clusterwise thresholding output
* Largest clusters.mat: This file contains a list of volumes of the single largest clusters that survived voxelwise thresholding at each permutation step of the clusterwise permutation process. This list is sorted to determine the critical cluster size value corresponding to a requested clusterwise P value.
* Table of clusters.txt: This file contains a list of contiguous islands of SVR-β values that survive voxelwise thresholding. Each row corresponds to one cluster, sorted large to small. The first column contains the numbered identity of each voxel, which can be looked at visually in the Voxelwise thresholded beta map_clustidx.nii file. The second column contains P values for the clusters based on the permutation testing performed. A value of .05, for instance, in this column, indicates that a cluster was larger than 95% of those clusters that were generated at random during the permutation process, corresponding to a P value of .05. 
* Thresholded by cluster size.nii: This file contains SVR-β values that survive both voxelwise thresholding and clusterwise thresholding.

### Overview file
An overview file will be created that can be viewed in an HTML Viewer or web browser. The file contains:
* Analysis summary: Narrative describing the specifications of the analysis and its completion.
* Lesion overlaps: Thumbnails of the lesion overlap of the patient sample and outline of the regions meeting the minimum lesion threshold
* Unthresholded SVR-β map: Thumbnails showing various slices of the unthresholded SVR-β map. This should be interpreted with caution since an extreme value does not necessarily guarantee that it is reliable (i.e. significant)
* Voxelwise thresholded SVR-β map: If permutation testing was conducted, this section will contain thumbnails showing various slices of the voxelwise thresholded SVR-β map. Voxels in this image meet the specified voxelwise critical value.
* Clusterwise thresholded SVR-β map: If permutation testing was conducted, this section will contain thumbnails showing voxels belonging to clusters that exceed both voxelwise and clusterwise thresholding. The number of significant clusters will be reported and labeled numerically by size. If there are no significant clusters there will be no results here.
* Behavioral nuisance model diagnostics: If a behavioral nuisance model was specified in the analysis, this section will plot pairwise correlations of the predictors.
* Cluster correction threshold stability: If permutation testing was conducted this section will show how the largest clusters in the data relate to the cluster size cutoff as it evolved over the course of permutation testing (e.g., every 100 permutations over 10,000 permutations).

All of the information in the summary output is available in the raw files that are created by the SVR-LSM analysis.