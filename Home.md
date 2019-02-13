Welcome to the pncSingleFuncParcel wiki!

## Abstract: 
Brain structure and functions dynamically changes during the adolescent, however, the comparison of parcellation across this stage is still absent.  

## Run the codes according to the order:
### Step_1st_PrepareData:
```Step_1st_SubjectFilter.R```
<br>&emsp; Selecting our sample (i.e., 713 subjects). 
<br>&emsp; Inclusion criteria: fsFinalExclude = 0; healthExcludev2 = 0; ltnExcludev2 = 0; restExclude = 0; restExcludeVoxelwise = 0; nbackExclude = 0; nbackExcludeVoxelwise = 0; idemoFcExclude = 0; idemoFcExcludeVoxelwise = 0. Finally, a sample of 713 subjects was created.
<br>```Step_2nd_ExtractBehavior.R```
<br>&emsp; We extracted the demographics, head motion during diffusion scanning and executive function performance.
<br>```Step_3rd_CopyStructFSFiles.R```
<br>&emsp; Copying FreeSurfer processing results of structural MRI data, will be used for projecting functional data to surface space.
<br>```Step_4th_DataFSProcessing.m```  
&emsp; Projecting functional time series to surface space, and smoothing with 6mm kernel size in the fsaverage5 surface space. Particularly, resting-state data has 120 time points, Nback fMRI data has 231 time points, and emotion identification fMRI data has 204 time points. For task fMRI data, we have regressed the task information.
<br>```Step_5th_MergeModalities.m``` 
<br>&emsp; Merging the three functional MRI modality across time points. So we have one functional imaging data with 555 time points for each subject.

### Step_2nd_SingleParcellation:
Here, step1 to step4 are codes for single brain functional parcellation (Li et al., 2017, NeuroImage). See https://github.com/hmlicas/Collaborative_Brain_Decomposition for the codes of single parcellation. According to Yeo atlas (Yeo et al., 2011, J Neurophysiol), we parcellated the brain into 17 networks. 
<br>```Step_1st_CreatePrepData.m```
<br>&emsp; Creating the spatial neighborhood for fsaverage5 surface space. After removing medial wall, we have 18715 vertices.
<br>```Step_2nd_ParcellationInitialize.m```
<br>&emsp; Calculating the group parcellation, which will be the initialization of single subject parcellation. We randomly chose 100 subjects and combined these subjects' data along time points and run non-negative matrix factorization (NMF) to decompose the whole brain into 17 networks. We repeated this procedure 50 times, finally 50 group atlas was acquired.
<br>```Step_3rd_SelRobustInit.m```
<br>&emsp; Using normalized cuts based spectrum clustering method to cluster the acquired 50 group atlases. Finally, one group atlas was acquired. 
<br>```Step_4th_IndividualParcel.m```
<br>&emsp; Based on the acquired group atlas and the subject's specific fMRI data, we calculated the atlas for this specific subject. Finally, each subject had a loading matrix (size: 18715*17), in which the loading value quantifies the probability each vertex belonging to each network. 
<br>```Step_5th_AtlasInformation_Extract.m```
<br>&emsp; Extracting all subjects' loading matrix information into the same folder.
<br>&emsp; Also, calculating the hard label for each subject by categorizing each vertex to the network with the highest loading, and extracting all subjects' hard label information into the same folder.
<br>```Step_6th_GroupAtlas_Extract.m```
<br>&emsp; Extract loading matrix group atlas (the output of the script 'Step_3rd_SelRobustInit.m') and create the group hard label atlas by categorizing each vertex to the network with the highest loading.
<br>```Step_7th_Homogeneity.m```
<br>&emsp; Calculating the time series homogeneity for each subject based on their hard label atlas. The homogeneity was computed by averaging Pearson's correlations between the time series of all pairs of vertices within each network. The average correlations were then averaged across all networks while accounting for network size (Kong et al., 2018, Cerebral Cortex).
<br>```Step_8th_Visualize_Workbench_Atlas.m```
<br>&emsp; Creating files for workbench visualization, including group loading map of 17 network, group hard label atlas and two specific subjects' hard label atlases.
<br>```Step_9th_Visualize_Workbench_AtlasVariability.m```
<br>&emsp; 

















### 2nd_Matrix_Extraction_Remove_BrainStem.m 
Copying probabilistic matrices and removing the 192th region (i.e., lateraloccipital_2_L) from the matrix for all 946 subjects, resulting in a 232*232 matrix for each subject. We removed this region because it was missing in 18 subjects' brain parcellation map. 

### 3th_BehaviorExtract.m 
<br>&emsp; ```We extracted the demographics, total brain volume, head motion during diffusion scanning and executive function performance.``` 

### 4rd_Energy_Calculation: 
Matlab codes to calculate the control energy. Frontoparietal system activation, which was specified a priori (Yeo et al., 2011, J Neurophysioi), was used as all subjects' target state. Connection probabilistic matrices based on FSL's probabilistic tractography were used, which allowed us to model up to two crossing fibers per voxel compared to tensor-based deterministic approaches (Behrens et al., Nature Neuroscience, 2003; Behrens et al., NeuroImage, 2007; Graham et al., NeuroImage, 2018; Gong et al., Cerebral Cortex, 2009). 
1. EnergyCal_All0Ini_TargetFP.m 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: frontoparietal activation. ```
   <br>&emsp; ```Finally, a 949*232 energy matrix was created, representing the energy each region needed to transition from initial state to target state for all subjects.```
2. EnergyCal_All0Ini_TargetFP_NullNetworks.m
   <br>&emsp; ```Compared to script 1, here we used null networks that simultaneously preserves the degree and strength distribution. We Repeated 100 times. Null networks were created using function null_model_und_sign.m of BCT (https://sites.google.com/site/bctnet/). The script for generating null networks is in folder 'NullNetworks'.  ```
3. EnergyCal_All0Ini_TargetFPShuffled.m
   <br>&emsp; ```Compared to script 1, here we shuffled the mean activation across nodes randomly. We repeated 100 times.```
4. EnergyCal_All0Ini_TargetMotor.m: 
   <br>&emsp; ```Motor system activation was used as target state here.```

### 5th_Energy_CompareToNullNetworks.R
Comparing the control energy with real networks to those obtained from the corresponding null networks at whole brain average level. 
<br>&emsp; ```We hypothesized that the real brain network need less energy compared to the null network, because of the optimised topological structure.```

### 6th_Extract_WholeBrainStrength.m
Extracting the total connection strength (i.e., the sum of all connection values) of probabilistic network, which was used as covariate in the statistical analysis. 

### 7th_Energy_AgeCognitionEffects.R
1. Age effects of control energy to activate frontoparietal system at whole-brain, Yeo system and nodal level across all subjects. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is non-linear.
<br>&emsp; ```As 8-23 ages is characterized rapid development of executive control, we expect the control energy needed for the transition decreases with development. ```
2. Cognition effects of control energy to activate frontoparietal system. We controlled the age here. 
<br>&emsp; ```We expect subjects with better executive function performance need less control energy to activate frontoparietal system. ```

### 8th_MediationAnalysis
Having identified a significant relationship between control energy in the bilateral middle cingulate cortex and both age and executive function, we conducted mediation analyses to investigate the extent to which control energy accounted for the association between age and executive function. 

### 9th_AgeEffects_Validation
#### Controlling confounding factors
1. 1st_Energy_Effects_NullNetworks.R 
<br>&emsp; ```Test whether the age effects exist in the null networks that preserves distribution of degree and strength, to demonstrate the age effects were related to the topological structure of brain networks.```
2. 2nd_Energy_Effects_ShuffledTarget.R
<br>&emsp; ```Test whether the age effects exist after shuffling the target state across the nodes, to demonstrate the age effects of energy were specific to frontoparietal activation target state.```
3. 4th_Energy_Effects_RegressModCon.R
<br>&emsp; ```Test whether the age effects exist after controlling modal controllability.```
4. 6th_Energy_Effects_RegressModularity.R
<br>&emsp; ```Test whether the age effects exist after controlling modularity Q index.```
5. 7th_Energy_AgeEffects_TargetMotor.R
<br>&emsp; ```Age effects of control energy to reach the motor system activation.```

### 10th_PredictAge
Individualized prediction of brain maturity using the pattern of whole-brain control energy.
1. 1st_EnergyAgeCognition_SaveMat.R:
<br>&emsp; ```Extracting energy, demographics, and total network strength for prediction analysis.```
2. 2nd_AgePrediction_Energy_2Fold.py
<br>&emsp; ```Predict brain maturity using whole-brain control energy pattern, 2-fold cross-validation/split-half was used here. We first sorted the subjects according to the age and split the subjects into two halves, the first one is (1st, 3rd, 5th, ...) and the second one is (2nd, 4th, 6th, ...).```
<br>&emsp; ```We applied permutation testing (i.e., 1,000 times) to evaluate the significance of the prediction accuracy.```
3. 3th_Prediction_Specificity_Sig.m
<br>&emsp; ```Calculating the significance of the prediction accuracy based on the results of permutation testing. We controlled the covariates while calculating the correlation between actual and predicted scores.```
4. 4th_Weight_AllSubjects.py
<br>&emsp; ```Using all subjects to calculate a contribution map of prediction.```
5. 5th_AgePrediction_Energy_2Fold_RandomCV.py
<br>&emsp; ```Validate the prediction using random split half, which was repeated 100 times and then averaged.```
6. 6th_Prediction_Specificity_Sig_RandomCV.m
<br>&emsp; ```Calculating the correlation and MAE between actual and predicted scores for Random CV.```

## Note:
g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization when calculating all subjects' energy metrics. I recommend to set path /data/jux/BBL/projects/pncControlEnergy/scripts/MatlabToolbox/PANDA_1.3.1_64. g_ls.m and PSOM are included in this folder.
