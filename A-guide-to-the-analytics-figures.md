Throughout the pipeline, figures are created to enable quick checks if the processing worked as anticipated. They are located within the data folder of each participant and level. They contain the participant prefix and number in the beginning (in the following examples, these are `'vp_'` and `66`, respectively), and all plots are created both as `.png` and as `.fig` files (to be opened in MATLAB). 

## EEG Preprocessing

All plots to check the EEG preprocessing are stored in the respective folder (`3_EEG_preprocessing` by default).

### Raw data

The first thing to check is the raw data. This can be done in the `vp_66_raw.png` figure, where six 10 second sections of the data are plotted:

![plot of raw data](https://raw.githubusercontent.com/BeMoBIL/bemobil-pipeline/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_raw.png)

These six sections will be used to plot the different cleaning steps to enable direct comparison.

### Zapline-Plus

[Zapline-Plus](https://github.com/MariusKlug/zapline-plus) automatically detects and removes spectral noise artifacts. This means not only 50 Hz line noise but also other noise that can arise from devices in the lab. Analytics plots are saved for every noise frequency. The figures contain the frequency in their name, e.g. `vp_66_basic_prepared.set_zapline_28_2402.png` is the plot for the detected noise frequency of 28.2402 Hz and `vp_66_basic_prepared.set_zapline_49_984.png` the one for 49.984 Hz. 

![zapline 28hz](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_basic_prepared_zapline_28_2402.png)
![zapline 50hz](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_basic_prepared_zapline_49_984.png)

These plots contain all information that is necessary to determine the success of the cleaning in a colorblind-friendly color scheme.
The top row of the figure contains visualizations of the cleaning process, the bottom row contains the final spectra and analytics information.

In the top row, first, the noise frequency of this iteration is shown in a zoomed-in spectrum around the frequency. 
The threshold that led to the detection of this frequency is shown in addition, unless the detection is disabled.
Next, the cleaning of the individual chunks is visualized in two ways: 
The number of removed components per chunk, and the individual noise frequency detected for each chunk.
Additionally, chunks in which no noise was detected are marked as such and the mean number of removed components is denoted in the title of the plot.
As each chunk contains a set of components and accompanying artifact scores, this is too much to be visualized without cluttering the plot, so we chose to only plot the mean artifact scores over all chunks next. 
This plot also contains the mean number of removed components again as a vertical line. 
Ideally, this line should cross the scores around the "elbow" of the curve, which indicates that the outliers, the components which carry the most noise, were detected correctly.
The abscissa is cut to one third of the number of components to allow the visualization of the knee point. 
The sigma value that was used for the detector is denoted in the title of this plot.
To finalize the visualization of the cleaning process, the zoomed-in spectrum of the cleaned data is shown alongside the thresholds that determine if the cleaning was too strong or too weak with respective horizontal lines. 
The legend of this plot also contains the proportion of frequency samples that are below or above these thresholds, which determines whether the cleaning needs to be adapted.
It may happen that values exceeding these thresholds remain, which can be either due to the minimum or maximum sigma being reached or due to the fact that the cleaning would to too strong if set to a stronger level.

The bottom left plot shows the raw spectrum as the mean of the log-transformed channel spectra.
Vertical shaded areas denote the minimal and maximal frequency to be checked by the detector, as this can be useful to know in case a spectral peak is present in this area and thus uncleaned.
In the bottom mid plot the spectra of the cleaned (green), as well as the removed data (red), are plotted.
The abscissa in this plot is relative to the noise frequency which facilitates distinguishing removed harmonics from other frequencies.
Last, as it was shown that Zapline can have undesirable effects on the spectrum below the noise frequency ([Miyakoshi, 2021](https://www.frontiersin.org/articles/10.3389/fninf.2020.597079/full)), the bottom right plot shows the spectra of the raw and cleaned data again zoomed in to the part 10 Hz below the noise frequency to determine if this was the case. 
In the title of these plots we also denote several analytics values: the proportion of removed power (computed on log-transformed data, corresponding to the geometric mean) of the complete spectrum, of the power +-0.05 Hz around the noise frequency, and of the power -11 Hz to -1 Hz below the noise frequency, as well as the ratios of power +-0.05 Hz around the noise frequency to the center power before and after cleaning.

These plots facilitate both, an understanding of the data set itself, as well as the functioning of the cleaning.
Although the algorithm is adaptive in many ways and should work "as is", it is naturally possible that the noise has properties that make cleaning with Zapline-plus difficult or impossible. 
Hence, these plots should always be inspected to determine if the cleaning was successful.

### Bad channel detection and interpolation

We use the `clean_rawdata` EEGLAB plugin to detect bad channels. However, as this plugin uses a random initialization it does not always find the same channels. This only happens after a restart of MATLAB, of when the cache is cleared (which happens within the BeMoBIL pipeline). Finally only channels that are flagged as bad more than a given proportion (adjustable in the config file) are taken as bad. To make this process transparent it is plotted in `vp_66_interpolated_channels.png`. Here the bad channels of each iteration are shown in the first plot, then their ratio and the final detected bad channels. The order of the channels is the same as in the figures of the data itself. In case a reference channel was entered in the config, this reference channel will be visible as an added channel at the bottom (which was done in this example), but this added channel will be discarded and only created newly after the interpolation.

![bad channel detection](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_bad_channels_detection.png)

Subsequently, the final bad channels are visualized in `vp_66_bad_channels.png`, which contains the same data sections as the raw data plot. In case a reference channel was entered in the config, this reference channel will be visible as an added channel at the bottom (which was done in this example), but this added channel will be discarded and only created newly after the interpolation.

![bad channels](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_bad_channels.png)

Lastly, these channels will be removed and interpolated, and the data will be finally average referenced and visualized in `vp_66_interpolated_channels.png`. Again, in case a reference channel was entered in the config, this reference channel will now be visible at the bottom (which was done in this example). This is the channel that will be available for analysis. Other than the use of ICA this data is fully preprocessed.

![interpolated channels](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/EEG-preprocessing/vp_66_interpolated_channels.png)

## AMICA

All plots to check the adaptive mixture independent component analysis (AMICA) processing are stored in the respective folder (`4_spatial-filters\4-1_AMICA` by default). 

To allow the direct check of the ICA result topographies, all ICs are plotted in `vp_66_all_ICs.png`.

![all ICs](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/AMICA/vp_66_all_ICs.png)

Additionally, we plot the samples that were automatically rejected by AMICA in `vp_66_AMICA_autoreject.png`. We do not use another time-domain cleaning of artifacts as in our experience AMICA knows best what fits and what does not. This comes with the drawback of small numbers of consecutive samples being removed, which makes the plot look more red than it should (as the red removed samples are plotted last and are always at least one pixel wide). Be sure to check the % value at the top. This should be in the range of 2-10%, depending on the signal quality of your data. If you want to check samples in detail, you can also open the `.fig` file in MATLAB. Only the first 10th of the channels is plotted here since the figure otherwise becomes too large. Note in this example that the first part of the data was more noisy than the second part, as the data contains merged datasets from mobile and stationary conditions.

![amica autoreject](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/AMICA/vp_66_AMICA_autoreject.png)

## Final single-subject data

In the final single-subject folder (`5_single-subject-EEG-analysis` by default) are plots about the final cleaned file. All these deal with automatic ICA cleaning using ICLabel. The final data without ICLabel cleaning is stored in `vp_66_preprocessed_and_ICA.set` and it is identical to the plot of the interpolated channels of the EEG preprocessing. The dataset only contains additional info of ICA and is otherwise unchanged.

The `vp_76_cleaned_with_ICA.set` data, however, has all artifact ICs, as classified by ICLabel with the parameters of the config, removed (by default, only brain ICs are kept). To allow a check of this process, the remaining brain IC topographies are plotted in `vp_66_cleaned_with_ICA_ICs_kept.png` and their equivalent dipoles are plotted in `vp_66_cleaned_with_ICA_brain_dipoles.png`.

Note that this is a *very important* part to check because ICLabel is the weakest link in the chain of automatic MoBI data processing. It is the best tool we have, but the results are not always perfect, as can be seen in IC 49 of this participant (clearly a bad channel, misclassified as brain).

![ICs kept](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/single_subject_final/vp_66_cleaned_with_ICA_ICs_kept.png)
![brain dipoles](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/single_subject_final/vp_66_cleaned_with_ICA_brain_dipoles.png)

Since the dipoles are plotted in 3D it is recommended to also check the `.fig` file in MATLAB to move the view around.

As the last plot, in `vp_66_cleaned.png` the final cleaned data are visualized again in the six data sections to allow the full comparison with the raw data.

![final cleaned data](https://github.com/BeMoBIL/bemobil-pipeline/blob/master/wiki_images/analytics_plots/single_subject_final/vp_66_cleaned.png)

Taken together, these plots allow the full examination of all relevant intermediate steps as well as the final result of the pipeline.