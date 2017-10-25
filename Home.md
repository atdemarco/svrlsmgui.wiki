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

## Appendix
### Analysis walk-through
