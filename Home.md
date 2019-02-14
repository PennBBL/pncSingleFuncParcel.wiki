Welcome to the pncSingleFuncParcel wiki!

## Abstract: 
Functional brain organization dynamically changes during the adolescent, however, the comparison of parcellation across this stage is still absent. In a sample of 713 human youths (ages 8-23 yr) who completed multi-modal functional MRI imaging (i.e., resting-state, nback, emotion identification) as part of the Philadelphia Neurodevelopmental Cohort, we capitalized upon a recently developed single-subject brain parcellation method in order to parcellate each subject's brain into 17 networks. We found


## Run the codes according to the order:
### Step_1st_PrepareData:
1. Step_1st_SubjectFilter.R
<br>&emsp; Selecting our sample (i.e., 713 subjects). 
<br>&emsp; ```Inclusion criteria: fsFinalExclude = 0; healthExcludev2 = 0; ltnExcludev2 = 0; restExclude = 0; restExcludeVoxelwise = 0; nbackExclude = 0; nbackExcludeVoxelwise = 0; idemoFcExclude = 0; idemoFcExcludeVoxelwise = 0. Finally, a sample of 713 subjects was created.```
2. Step_2nd_ExtractBehavior.R
<br>&emsp; ```We extracted the demographics, head motion during diffusion scanning and executive function performance.```
3. Step_3rd_CopyStructFSFiles.R
<br>&emsp; ```Copying FreeSurfer processing results of structural MRI data, will be used for projecting functional data to surface space.```
4. Step_4th_DataFSProcessing.m  
&emsp; ```Projecting functional time series to surface space, and smoothing with 6mm kernel size in the fsaverage5 surface space. Particularly, resting-state data has 120 time points, Nback fMRI data has 231 time points, and emotion identification fMRI data has 204 time points. For task fMRI data, we have regressed the task information.```
5. Step_5th_MergeModalities.m 
<br>&emsp; ```Merging the three functional MRI modality across time points. So we have one functional imaging data with 555 time points for each subject.```

### Step_2nd_SingleParcellation:
Here, step1 to step4 are codes for single brain functional parcellation ```(Li et al., 2017, NeuroImage)```. See ```https://github.com/hmlicas/Collaborative_Brain_Decomposition``` for the codes of single parcellation. According to Yeo atlas ```(Yeo et al., 2011, J Neurophysiol)```, we parcellated the brain into 17 networks. 
1. Step_1st_CreatePrepData.m
<br>&emsp; ```Creating the spatial neighborhood for fsaverage5 surface space. After removing medial wall, we have 18715 vertices.```
2. Step_2nd_ParcellationInitialize.m
<br>&emsp; ```Calculating the group parcellation, which will be the initialization of single subject parcellation. We randomly chose 100 subjects and combined these subjects' data along time points and run non-negative matrix factorization (NMF) to decompose the whole brain into 17 networks. We repeated this procedure 50 times, finally 50 group atlas was acquired.```
3. Step_3rd_SelRobustInit.m
<br>&emsp; ```Using normalized cuts based spectrum clustering method to cluster the acquired 50 group atlases. Finally, one group atlas was acquired.``` 
4. Step_4th_IndividualParcel.m
<br>&emsp; ```Based on the acquired group atlas and the subject's specific fMRI data, we calculated the atlas for this specific subject. Finally, each subject had a loading matrix (size: 18715*17), in which the loading value quantifies the probability each vertex belonging to each network.``` 
5. Step_5th_AtlasInformation_Extract.m
<br>&emsp; ```Extracting all subjects' loading matrix information into the same folder.```
<br>&emsp; ```Also, calculating the hard label for each subject by categorizing each vertex to the network with the highest loading, and extracting all subjects' hard label information into the same folder.```
6. Step_6th_GroupAtlas_Extract.m
<br>&emsp; ```Extract loading matrix group atlas (the output of the script 'Step_3rd_SelRobustInit.m') and create the group hard label atlas by categorizing each vertex to the network with the highest loading.```
7. Step_7th_Homogeneity.m
<br>&emsp; ```Calculating the time series homogeneity for each subject based on their hard label atlas. The homogeneity was computed by averaging Pearson's correlations between the time series of all pairs of vertices within each network. The average correlations were then averaged across all networks while accounting for network size (Kong et al., 2018, Cerebral Cortex).```
8. Step_8th_Visualize_Workbench_Atlas.m
<br>&emsp; ```Creating files for workbench visualization, including group loading map of 17 network, group hard label atlas and two specific subjects' hard label atlases.```
9. Step_9th_Visualize_Workbench_AtlasVariability.m
<br>&emsp; ```Calculating inter-subjects variability of loadings according to the formula: MADM=median(|x(i) - median(x)|).```
<br>&emsp; ```Calculating the average of 17 variability brain map.```
<br>&emsp; ```Calculating inter-subjects variability of all subjects hard label atlases according to the formula: H(x)=-sum(p(label(i))*log2(p(label(i))), i is from 1 to 17, p(label(i)) is the probability label(i) appears.``` 
10. Step_10th_Correspondence_YeoSystems.m
<br>&emsp; ```Calculating the overlap between our group atlas and Yeo 17 atlas (Yeo et al., 2011, J Neurophysiol) in order to name each network in our atlas.``` 

### Step_3rd_SingleParcellation_Kong:
Using Kong et al's single brain parcellation method ```(Kong et al., 2018, Cerebral Cortex; https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Kong2019_MSHBM)``` on our dataset. Then we will test the consistence between our results and Kong et al's method. 
1. Step_1st_ConvertFileFormat.m
<br>&emsp; ```Converting .mgh file into .nii.gz file. Kong et al's method need this kind input.``` 
2. Step_2nd_PrepareInput_ForGenerateProfile.m and Step_3rd_GenerateProfile.m
<br>&emsp; ```As we have three modalities (resting-state, nback and emotion identification fMRI) and Kong et al's method needs multiple sessions data, so we just used each modality as a separate session. So, we have three sessions here.```  
```Generating the functional connectivity profiles and estimate initialization parameters.``` 
3. Step_4th_PrepareInput_ForParcellation.m and Step_5th_IndividualizedParcellation.m
<br>&emsp; ```Single parcellation for each subject. The group atlas and inter-/intra- subjects variability information was from Kong et al., paper. The parameters (https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Kong2019_MSHBM/examples/input) were generated by GSP dataset, which has the same scanning parameters with PNC dataset we used. We used parameters c=30 and alpha=200, which was the optimal parameters for GSP dataset reported in Kong et al., 2018 Cerebral Cortex.```
4. Step_6th_Homogeneity.m
<br>&emsp; ```Calculating the within-network time series homogeneity of the atlas for each subject.``` 
5. Step_7th_Visualize_Workbench.m
<br>&emsp; ```Creating the files for visualization in workbench, including one group atlas and two single subjects' atlases.```
6. Step_8th_LabelVariability_Map.m
<br>&emsp; ```Calculating the inter-subjects variability and creating files for visualization in workbench.```
7. Step_9th_Correspondence_YeoSystems.m
<br>&emsp; ```Calculating the overlap between group atlas from Kong et al., method and Yeo 17 atlas (Yeo et al., 2011, J Neurophysiol) in order to name each network.``` 

#### Note: In all the following analysis, we mainly focused on loading atlas (or probabilistic atlas) and used hard label atlas as validation. That because we suppose each brain area may involve in multiple brain functions. 
### Step_4th_AtlasSimilarity:
1. Step_1st_Hongming_Kong.m
<br>&emsp; ```For each subject, we calculated the similarity (adjusted rand index) between hard label atlas in our results and the hard label atlas from Kong et al's method. ```
2. Step_2nd_Individual_Group_AtlasLoading.m
<br>&emsp; ```For loading atlas, we calculated the similarity (Pearson correlation) of each network between individual subject's atlas and group atlas.```
3. Step_3rd_AgeCognitionEffect_Individual_Group_AtlasLoading.R
<br>&emsp; ```For loading atlas, we calculated the age and cognition effects of the similarity (individual vs. group) of each network.```
4. Step_4th_Individual_Group_AtlasLabel.m
<br>&emsp; ```For hard label atlas, we calculated the similarity (adjusted rand index) of each network between individual subject's atlas and group atlas.```
5. Step_5th_AgeCognitionEffect_Individual_Group_AtlasLabel.R
<br>&emsp; ```For hard label atlas, we calculated the age and cognition effects of ARI (individual vs. group) of each network.``` 

### Step_5th_NetworkSizeEffects:
We tested if network size change with age or cognition. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is assumed to be non-linear. 
1. Step1_NetworkSize_AtlasLoading_AgeCognitionEffects.R
<br>&emsp; ```For loading atlas, network size was quantified by the sum of loadings of the network.``` 
2. Step2_NetworkSize_AtlasLabel_AgeCognitionEffects.R
<br>&emsp; ```For hard label atlas, network size was quantified by the number of vertices.```

### Step_6th_PredictionAnalysis:
Individualized prediction of brain maturity and executive function performance using brain spatial topography (i.e., the pattern of whole-brain loadings or hard label).
1. Step_1st_AgeCognitionPsycho_SaveMat.R
<br>&emsp; ```Importing the demographics, motion and executive function performance into .mat file.```
#### AtlasLoading
Here we used whole-brain loading pattern as features for prediction.
1. Step_1st_AtlasFeature_SaveMat.m
<br>&emsp; ```For each subject, reshaping the loading matrix (18715*17) to a vector (1*318155), then combine all subjects' vectors. So, we have a big matrix 713*318155. However, most columns are all 0, we remove these columns. Finally, we have a matrix 713*83414, with 713 subjects and 83414 features.```
<br>&emsp; ```Removing these 0 columns or not have no impact on the final prediction accuracy, as these features are 0 for all subjects and have no contribution to the prediction. But removing them could reduce the matrix size and accelerate the computation.```
2. Step_2nd_Prediction_2Fold_Age.py and Step_2nd_Prediction_2Fold_EFAccuracy.py
<br>&emsp; ```Predict brain maturity and executive function (EF) performance using atlas loading features acquired in the first step. Two-fold cross validation/split-half was used here. We first sorted all subjects according to the age or EF and split the subjects into two halves, the first one is (1st, 3rd, 5th, ...) and the second one is (2nd, 4th, 6th, ...). Ridge regression was used to predict the behavior.```
<br>&emsp; ```We applied permutation testing (i.e., 1,000 times) to evaluate the significance of the prediction accuracy.```
3. Step_3rd_Prediction_Specificity_Sig_Age.m and Step_3rd_Prediction_Specificity_Sig_EFAccuracy.m
<br>&emsp; ```Calculating the significance of the prediction accuracy based on the results of permutation testing. We controlled the covariates while calculating the correlation between actual and predicted scores.```
4. Step_4th_Prediction_ScatterPlot_2Fold_Age.R and Step_4th_Prediction_ScatterPlot_2Fold_EFAccuracy.R
<br>&emsp; ```Visualizing the scatter plot of the correlation between actual and predicted scores, controlling for covariates.```
5. Step_5th_Weight_AllSubjects_Age.py and Step_5th_Weight_AllSubjects_EFAccuracy.py
<br>&emsp; ```Using all subjects to calculate a contribution map of prediction.```
6. Step_6th_Weight_Visualize_Workbench_Age.m and Step_6th_Weight_Visualize_Workbench_EFAccuracy.m
<br>&emsp; ```Creating image files of contribution map for visualization in workbench.```
#### AtlasLabel
We also used hard label atlas to predict brain maturity and executive function performance. Totally the same 6 steps as AtlasLoading part. 

### Step_7th_Corr_EvoGradientMyelinScalingCBF
We calculated the correlation between variability and age/cognition prediction weights, and also calculated the correlation between variability/age weights/cognition weights and evolutionary expansion ```(Hill et al., 2010, PNAS)```/principle gradient ```(Margulies et al., 2016, PNAS)```/myelin ```(Fukutomi et al., 2018, NeuroImage)```/allometric scaling ```(Reardon et al., Science)```/cerebral blood flow. Spin test ```(https://github.com/spin-test/spin-test; Alexander-Bloch et al., 2018, NeuroImage)``` was used to evaluate the significance of the correlation. 
1. Step_1st_PrepareData_ForSpinTest.R
<br>&emsp; ```Importing variability/age weights/cognition weights into .csv file, which will be the input file for the spin test function.```
2. Step_2nd_SpinTest_PermutationCreate.m
<br>&emsp; ```Creating 1,000 permutation data of variability/age weights/cognition weights using spin test function.```
3. Step_3rd_Data_Extract.m
<br>&emsp; ```Extracting all data into a .mat file, including actual data and 1,000 permutation data of variability, age prediction weights and EF prediction weights, also including the values of evolutionary expansion, principle gradient, myelin, allometric scaling and mean CBF data.```
4. Step_4th_MeanVariability_AgeCognitionEffects_Corr.R
<br>&emsp; ```Calculating the correlation between variability and age or cognition prediction weights. Also calculating the correlation between variability and the 1,000 permuted age or cognition prediction weights. The P value was calculated by dividing the number of permutations that showed a higher value than the actual value for the real sample by the total number of permutations (i.e., 1,000).```
5. Step_5th_Corr_Variability.R
<br>&emsp; ```Calculating the correlation between variability and evolutionary expansion / principle gradient / myelin / allometric scaling / cerebral blood flow, and also calculating the significance of the correlation.```
6. Step_6th_Corr_AgeWeights.R
<br>&emsp; ```Calculating the correlation between age prediction weights and evolutionary expansion / principle gradient / myelin / allometric scaling / cerebral blood flow, and also calculating the significance of the correlation.```
7. Step_7th_Corr_CognitionWeights.R
<br>&emsp; ```Calculating the correlation between EF prediction weights and evolutionary expansion / principle gradient / myelin / allometric scaling / cerebral blood flow, and also calculating the significance of the correlation.```


## Note:
1. g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization. Both g_ls.m and PSOM can also be found in our previous software PANDA (https://github.com/ZaixuCui/PANDA; https://www.nitrc.org/projects/panda). 
2. The functions folder include the functions of homogeneity calculation, fMRI data projection to surface, modalities merge, and ridge regression for both continuous variables and categorical variables. 
