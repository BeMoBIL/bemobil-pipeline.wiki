The BeMoBIL pipeline includes a fully automatic [adaptive mixture independent component analysis (AMICA)](https://sccn.ucsd.edu/~jason/amica_web.html) processing. This is done in the function `bemobil_process_all_AMICA`, a wrapper function that incorporates all necessary processing steps from the preprocessed
EEG struct (line noise removed, bad channels interpolated, average referenced) to AMICA computation, dipole fitting,
and artifact IC cleaning. AMICA autorejection is supported and recommended, all information including the rejected
time points is stored in the final `EEG.etc` struct.  

The function stores the intermediate files of AMICA processing and accompanying plots in the folder specified in `bemobil_config.spatial_filters_folder` and its subfolder `bemobil_config.spatial_filters_folder_AMICA` (`'4_spatial-filters\4-1_AMICA'` by default).

## High-pass filtering

high-pass filtering is a standard preprocessing before computing ICA. It was shown that higher filter cutoffs are necessary with increased mobility and increased channel count ([Klug & Gramann, 2020](https://onlinelibrary.wiley.com/doi/10.1111/ejn.14992)). 

There is a diminishing returns effect for the number of ICs classified as brain and thus the filter cutoff frequency should be selected with care.
![classification of ICs](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/mainwiki/highpass_classification.jpg)

This effect is not just relevant for source analysis and number of ICs as it also affects the signal-to-noise ratio of ERPs when cleaned with ICA (the ICA information was copied on an unfiltered dataset here to make sure the effect was not due to the filter itself, but only due to the improved ICA decomposition).

![ICA SNR](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/mainwiki/highpass_SNR.jpg)

Taken together, it is important to select the correct high-pass filter cutoff, but a default of 1.5 Hz is chosen in the pipeline. This is higher than the standard approach, as often 0.5 Hz is used (which corresponds to a filter of 1 Hz in EEGLAB because EEGLAB specifies the filter as passband edge, not the cutoff frequency). Please cite [Klug & Gramann (2020)](https://onlinelibrary.wiley.com/doi/10.1111/ejn.14992) if you select a filter based on this work.

## AMICA with auto rejection

Subsequently, the data is processed with AMICA. No time-domain cleaning is performed before doing so because AMICA comes with its own cleaning option: At the beginning of the processing, several times (as specified by `bemobil_config.AMICA_n_rej`, recommended 5) samples with a log-likelihood that is x standard deviations below average (specified by `bemobil_config.AMICA_reject_sigma_threshold`, recommended 3) are removed from the database AMICA works on. This means samples where AMICA itself is less confident that the model fits are being rejected. In our tests, this method yielded better decompositions than using other time-domain cleaning options which is why it is recommended. A plot of the rejected samples is generated. 

*Important*: These samples are not removed from the data itself, AMICA only disregards them when computing the spatial filters internally. The rejections are stored in `EEG.etc`. The matrix `EEG.etc.remove_data_intervals` is formatted such that it can directly be used: `EEG_removed = eeg_eegrej(EEG, EEG.etc.remove_data_intervals);`



