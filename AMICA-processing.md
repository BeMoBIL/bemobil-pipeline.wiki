The BeMoBIL pipeline includes a fully automatic [adaptive mixture independent component analysis (AMICA)](https://sccn.ucsd.edu/~jason/amica_web.html) processing. This is done in the function `bemobil_process_all_AMICA`, a wrapper function that incorporates all necessary processing steps from the preprocessed
EEG struct (line noise removed, bad channels interpolated, average referenced) to AMICA computation, dipole fitting,
and artifact IC cleaning. AMICA autorejection is supported and recommended, all information including the rejected
time points is stored in the final `EEG.etc` struct.  

The function stores the intermediate files of AMICA processing and accompanying plots in the folder specified in `bemobil_config.spatial_filters_folder` and its subfolder `bemobil_config.spatial_filters_folder_AMICA` (`'4_spatial-filters\4-1_AMICA'` by default).

## High-pass filtering

high-pass filtering is a standard preprocessing before computing ICA. It was shown that higher filter cutoffs are necessary with increased mobility and increased channel count ([Klug & Gramann, 2020](https://onlinelibrary.wiley.com/doi/10.1111/ejn.14992)). 

There is a diminishing returns effect for the number of ICs classified as brain and thus the filter cutoff frequency should be selected with care.
![classification of ICs](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/mainwiki/highpass_classification.jpg)

This effect is not just relevant for source analysis and number of ICs as it also affects the signal-to-noise ratio of event-related potentials (ERPs) when cleaned with ICA (the ICA information was copied on an unfiltered dataset here to make sure the effect was not due to the filter itself, but only due to the improved ICA decomposition).

![ICA SNR](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/mainwiki/highpass_SNR.jpg)

Taken together, it is important to select the correct high-pass filter cutoff, but a default of 1.5 Hz is chosen in the pipeline in the `bemobil_config.filter_lowCutoffFreqAMICA` parameter. This is higher than the standard approach, as often 0.5 Hz is used (which corresponds to a filter of 1 Hz in EEGLAB because EEGLAB specifies the filter as passband edge, not the cutoff frequency). It is possible to adjust the filter order (affecting the transition bandwidth), too, and to add a low-pass filter, but these usually do not result in better decompositions, because muscle activity information is present in high-frequency ranges and necessary for ICA to filter it out. Please cite [Klug & Gramann (2020)](https://onlinelibrary.wiley.com/doi/10.1111/ejn.14992) if you select a filter based on this work. 

This filter will only be applied to compute the AMICA and will not have any effect on the final dataset other than an improved decomposition.

## AMICA with auto rejection

Subsequently, the data is processed with AMICA. No time-domain cleaning is performed before doing so because AMICA comes with its own cleaning option: At the beginning of the processing, several times (as specified by `bemobil_config.AMICA_n_rej`, recommended 5) samples with a log-likelihood that is x standard deviations below average (specified by `bemobil_config.AMICA_reject_sigma_threshold`, recommended 3) are removed from the database AMICA works on. This means samples where AMICA itself is less confident that the model fits are being rejected. In our tests, this method yielded better decompositions than using other time-domain cleaning options which is why it is recommended. A plot of the rejected samples is generated. This feature can be disabled by setting the `bemobil_config.AMICA_autoreject` flag to `0`.

*Important*: These samples are not removed from the data itself, AMICA only disregards them when computing the spatial filters internally. The rejections are stored in `EEG.etc`. The matrix `EEG.etc.remove_data_intervals` is formatted such that it can directly be used: `EEG_removed = eeg_eegrej(EEG, EEG.etc.remove_data_intervals);`

*Also important*: If stricter cleaning is being used (higher `bemobil_config.AMICA_n_rej` and/or lower `bemobil_config.AMICA_reject_sigma_threshold`), more samples will be discarded by AMICA. This means that likely the decomposition will *look* better and dipoles might have less residual variance. However, this also means that the rejected samples did not contribute to the decomposition, which in turn means that the decomposition is not fit to these samples and artifactual contributions might bleed into brain ICs. Hence, it may be that even though the decomposition looks better, the SNR of your final measures, in the end, is worse than when using less cleaning. Thus we recommend using only moderate cleaning and accept the fact that, well, some data is just noisy...

## Dipole fitting

The fitting of EEG equivalent dipoles is done using the `dipfit` toolbox of EEGLAB with standard settings of a 3-layer boundary element model (BEM). 

If a non-standard electrode layout is being used and participant-specific electrode location files are available, this needs to be warped to the standard locations to enable dipole fitting. For this, it is best to use a subset of four or five electrodes around the head where the corresponding closest 10-20 (or 5-10) electrode is known. These electrode pairs can be entered in `bemobil_config.warping_channel_names` as (n_electrodes x 2) cell arrays where the first column is the channel number and the second is the respective 10-20 channel name, e.g. `bemobil_config.warping_channel_names = {3,'FTT9h';45,'FTT10h';84,'AFz';87,'Cz'};`.

It is possible to remove ICs outside of the head, have a residual variance threshold for removal, or fit more than one dipole. These should only be used in specific circumstances and be kept off in most cases.

## Copying of ICA information

The ICA processing thus far happened on high-pass filtered data. Since many final measures require the data to be filtered with a lower filter cutoff (e.g. ERPs at ~0.2 Hz), the computed AMICA information including rejections and dipole fitting is copied back to the initial preprocessed dataset. This will then be stored in the folder specified by `bemobil_config.single_subject_analysis_folder` with the name specified by `bemobil_config.preprocessed_and_ICA_filename`. This data is identical to the preprocessed data but contains ICA information that can be used for cleaning.

## Final filter

In order to provide a directly usable data set, a final filter is applied using the `bemobil_config.final_filter_lower_edge` (high-pass filter, recommended 0.2 Hz) and `bemobil_config.final_filter_higher_edge` (low-pass, recommended empty, i.e. not used). This filter will be applied to all sets in the `bemobil_config.single_subject_analysis_folder`. Using the recommended 0.2 Hz high-pass filter will remove slow drifts in the data, but leave all relevant information intact, even for ERP analysis.

## Cleaning with IC Label

As a very last step, the data is cleaned with the [ICLabel](https://www.sciencedirect.com/science/article/abs/pii/S1053811919304185) classifier as specified in `bemobil_config.iclabel_classifier`. In our experience on MoBI datasets, the `'lite'` classifier works better than the `'default'` one, especially in detecting muscle ICs. If it is only important to detect brain ICs, the `'default'` classifier might work better.

Only classes that are specified in `bemobil_config.iclabel_classes` are kept in the data, all others are removed. By default, the popularity vote is used, meaning each IC gets the class assigned which has the highest probability. It is possible to also set a different threshold using the `bemobil_config.iclabel_threshold` parameter (in the [0 1] range). Then, the summed score of the iclabel_classes must be higher than this threshold to keep an IC. 

The cleaned dataset is saved with the name specified in `bemobil_config.single_subject_cleaned_ICA_filename` alongside a plot of the kept IC topographies and dipoles.

*Important*: This is a critical step in the cleaning. We find that ICLabel often performs sufficiently well to justify using it since it makes the IC cleaning objective, but there might be cases where it fails, especially in data sets containing many muscle sources. It is very important that the plots are inspected and being checked for obvious missclassifications. It is the best tool we know for MoBI IC classification, but it is still not always great.