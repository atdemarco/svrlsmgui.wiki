## Initial SVR-LSM implementation
The application of support vector regression to lesion-symptom mapping was developed by Zhang et al. (2014). The approach treats voxel values of lesion maps as features (1/0) and the behavioral vector as the target of training. After the model is trained, the predictive hyperplane is back-projected into brain space to visualize the findings (SVR-β map). Voxelwise reliability is determined by a voxelwise threshold determined via permutation testing.

## This Implementation
This implementation is an adaptation of the existing SVR-LSM (Zhang et al., 2014), and is described in DeMarco & Turkeltaub (submitted).

## New Features
* Clusterwise FWE correction via permutation testing
* Allows computation completely within MATLAB software
* Flexible handling of covariates via nuisance models
* Load/save configuration files
* Parallelization
* Output summary
* Model diagnostics

## Details of new features
## Cluster-level correction
Cluster level family-wise error correction is conducted via permutation testing.
## Flexible handling of covariates 
Arbitrary covariates are handled via nuisance model with a statistical partialing out strategy.
### Lesion-volume control methods
Five options for lesion volume control are provided, including:
* No correction
* Direct Total Lesion Volume Control (dTLVC; Zhang et al., 2014), divide voxel values by sqrt of lesion volume
but does not affect spared (zero valued) voxels
* Regress on Behavior
* Regress on Lesion Data
* Regress on Both: Regress lesion volume out of both lesion/behavior data. Equivalent to addt’l predictor in a multiple regression
## Diagnostic output
ADD ME