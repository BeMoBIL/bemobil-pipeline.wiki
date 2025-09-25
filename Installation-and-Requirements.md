# Download and installation

To install the toolbox, you can just download the 'bemobil_pipeline' plugin in the EEGLAB plugin manager. This will not suffice, though, as the pipeline requires some additional toolboxes!

# Requirements

The BeMoBIL Pipeline requires the following to be installed. 

To prevent path issues, we recommend having no other toolboxes in your MATLAB path than those recommended here, or at least to have those added after all other toolboxes. Otherwise, it might be that other toolboxes overwrite scripts or functions from our required toolboxes.

There are two different ways to install the pipeline and the required packages: 
- DEFAULT: Use up-to-date MATLAB and EEGLAB, but do a minor manual fix in some code. Comparably easy, as it uses the EEGLAB Plugin Manager.
- FALLBACK: Use the MATLAB and EEGLAB versions, as well as the versions of all plugins, that were used when the pipeline was originally created. Requires more manual labor as the Plugin Manager is not functional in that EEGLAB version, thus all packages have to be installed manually.

In general, we strongly recommend using the [startup](https://www.mathworks.com/help/matlab/ref/startup.html) file to add toolboxes such as EEGLAB to MATLAB. This way, the path is always clean and can easily be changed with a change of the startup script and a restart of MATLAB. 

NOTE: The individual EEGLAB plugins do not have to be added in the startup path since they are automatically loaded when EEGLAB is started.

## MATLAB 
The pipeline was created using Matlab R2020a. Required R2020a or above, recommended R2023a or above. 

NOTE: Current EEGLAB is not compatible with MATLAB 2022 and below. If you prefer using a older MATLAB version you need to use the FALLBACK install instruction!

### Required MATLAB toolboxes (independently of MATLAB version)
- Signal Processing Toolbox
- Statistics and Machine Learning Toolbox
- Optimization Toolbox

## EEGLAB
The pipeline was created using [EEGLAB](https://github.com/sccn/eeglab) v2020. We found a change in newer EEGLAB versions that, while not fully breaking the pipeline, will limit the bad channel detection implemented in the pipeline, so you can either use exactly EEGLAB v2020 or you can make a minor change in a toolbox to fix the issue. 

### DEFAULT Installation of current EEGLAB

This requires MATLAB R2023 or higher! Download the latest [EEGLAB](https://github.com/sccn/eeglab) (also 2023 or higher). 

#### Required EEGLAB Plug-ins
All plugins can be downloaded using the [EEGLAB Plugin Manager](https://sccn.ucsd.edu/eeglab/plugin_uploader/plugin_list_all.php) directly within EEGLAB!   
- Standard plugins: These are provided if using an EEGLAB version from the SCCN download. Otherwise, clone recursively (git clone -recursive) or install via the EEGLAB plugin manager: IClabel, clean_rawdata, dipfit, firfilt
- the BeMoBIL Pipeline :)
- AMICA 
- [viewprops](https://github.com/sccn/viewprops) 
- bva-io
- Zapline-plus 
- Fieldtrip-lite

IMPORTANT: After downloading all plugins, type `edit clean_channels.m` in the MATLAB Command Window to open up the clean_channels script from the clean_rawdata toolbox. Use CTRL+F to find the `reset_rng` variable, which is declared in line 68. Change the declaration to `reset_rng = false`. Now you're all set! :)

### FALLBACK Installation of EEGLAB 2020

You can download older versions on the EEGLAB [download website](https://sccn.ucsd.edu/eeglab/download/daily/). 

NOTE: Using EEGLAB v2020 breaks the plugin downloader, so you need to download the plugin code from the respective git repositories and move the files into the `eeglab2020_0\plugins\` folder. The repositories are linked below. Use the latest release tag unless otherwise specified. 
 
#### Required EEGLAB Plug-ins  
- Standard plugins: These are already provided if using an EEGLAB version from the SCCN download: IClabel, clean_rawdata, dipfit, firfilt. IMPORTANT: Do NOT update them!
- the [BeMoBIL Pipeline](https://github.com/BeMoBIL/bemobil-pipeline/releases) :)
- [AMICA](https://github.com/sccn/amica) download the main branch on git as zip. 
- [bva-io](https://github.com/arnodelorme/bva-io) newer than v1.7. NOTE: The release tags in the repository are not up to date, you need to download the main branch as zip directly.
- [Zapline-plus](https://github.com/MariusKlug/zapline-plus) 
- [Fieldtrip](https://github.com/fieldtrip/fieldtrip)

## Noteworthy additions for follow-up processing 

These tools are not required to run the pipeline itself but are either used regularly in our own research or may be part of MoBI workshops.

- [Unfold Toolbox](https://github.com/unfoldtoolbox/unfold)
- [Eye-EEG extension for EEGLAB](https://github.com/olafdimigen/eye-eeg)
- [Brainstorm](https://github.com/brainstorm-tools/brainstorm3)

---
This page was last updated on 2025-09-25.
