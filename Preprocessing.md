Preprocessing of EEG data in the BeMoBIL pipeline can be done using the `bemobil_process_all_preprocessing` function. This is a wrapper that incorporates all necessary processing steps from the basic EEG set (e.g. all blocks merged together, and non-experiment parts removed) up to the preprocessed dataset which has line noise removed, channels interpolated, average reference, and relevant information stored in the `EEG.etc` struct. It stores intermediate files on disk in the location provided in `bemobil_config.EEG_preprocessing_data_folder` and plots several analytics plots which are saved alongside their respective files.

## Basics

As a first step, some basics are being prepared in the `bemobil_process_EEG_basics` function:

1. The EEG structure is filled with ur-data, mainly to make sure events are safe.
2. Unused electrodes are removed. This can be set in the config file using the `bemobil_config.channels_to_remove` entry.
3. The data is resampled (if it is not already at the correct sampling rate) to the frequency declared in `bemobil_config.resample_freq`.
4. Noise is removed with ZapLine-plus. If `bemobil_config.zaplineConfig.noisefreqs` is declared empty (`[]`), the function will use the full automatic adaptation. This is the default and recommended. However, there are plenty of parameters that can be adjusted if the cleaning is not working as intended. See `'help clean_data_with_zapline_plus'` for more info about parameter tweaking. This step can be avoided by setting the whole `'bemobil_config.zaplineConfig'` field to `[]`.
5. Channel names can be changed in case they were named incorrectly or contain an unnecessary prefix. Use the `bemobil_config.rename_channels` setting for this. Here, a cell array (`{}`) of text should be entered. If this cell array has only one entry, it is assumed this entry is a prefix that should be removed (e.g. `{'BrainVision RDA_'}`), if it is a 2D matrix of size `EEG.nbchans,2` the channels of the first column are renamed to their respective entry in the second column.
6. A reference channel can be added with zeros when declared in `bemobil_config.ref_channel`. This allows feeding back the data of the reference channel when then data is re-referenced to the average in a later step.
7. Channel locations are imported. If the `bemobil_config.channel_locations_filename` entry is empty, it is assumed that channels are in the standard 10-20 system and standard locations will be looked up. If a filename is provided, the file is being loaded and channels will receive their respective locations. In that case, if a reference channel was declared before, the file *must* contain the location of the reference with the name specified above. 
8. If a reference was provided earlier, all channels get this information entered.
9. The channel types are declared to be either EEG (default), EOG (as provided in `bemobil_config.eog_channels`, will be ignored in bad channel detection and re-referencing), REF (if entered above).

The data set will now be saved with the name provided in `bemobil_config.basic_prepared_filename`.
