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

## Output
## Appendix
### Analysis walk-through
