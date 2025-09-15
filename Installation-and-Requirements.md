# Download and installation

To install the toolbox, you can just download the 'bemobil_pipeline' plugin in the EEGLAB plugin manager. This will not suffice, though, as the pipeline requires some additional toolboxes!

# Requirements

The BeMoBIL Pipeline requires the following to be installed to optimally operate. 
Except for the Matlab version & toolboxes, we provide download links to all of the tools the pipeline depends on. 

To prevent path issues we recommend having no other toolboxes in your MATLAB path than those recommended here, or at least to have those added after all other toolboxes. Otherwise it might be that other toolboxes overwrite scripts or functions from our required toolboxes.

In general, we strongly recommend using the [startup](https://www.mathworks.com/help/matlab/ref/startup.html) file to add toolboxes using [addpath](https://www.mathworks.com/help/matlab/ref/addpath.html) instead of actually manipulating the path in the MATLAB GUI. This way, the path is always clean and can easily be changed with a change of the startup script and a restart of MATLAB.

## MATLAB 
The pipeline was created using Matlab R2020b. Required R2020a or above. 

### Required MATLAB toolboxes
- Signal Processing Toolbox
- Statistics and Machine Learning Toolbox
- Optimization Toolbox

## EEGLAB
The pipeline was created using [EEGLAB](https://github.com/sccn/eeglab) v2020. We found a change in newer EEGLAB versions that, while not fully breaking the pipeline, will limit the bad channel detection implemented in the pipeline, so we recommend using exactly EEGLAB v2020. You can download older versions on the EEGLAB [download website](https://sccn.ucsd.edu/eeglab/download/daily/). NOTE: Using EEGLAB v2020 breaks the plugin downloader, so you need to download the plugin code from the respective git repositories and move the files into the `eeglab2020_0\plugins\` folder. The repositories are linked below. Use the latest release tag unless otherwise specified. Last updated on 2025-09-15.
 
### Required EEGLAB Plug-ins
See also documentation for [EEGLAB Plugin Manager](https://sccn.ucsd.edu/eeglab/plugin_uploader/plugin_list_all.php)   
- Standard plugins: These are provided if using an EEGLAB version from the SCCN download. Otherwise clone recursively (git clone -recursive) or install via the EEGLAB plugin manager  
  [IClabel](https://github.com/sccn/ICLabel)  
  [Clean_rawdata](https://github.com/sccn/clean_rawdata)  
  [dipfit](https://github.com/sccn/dipfit)  
  [firfilt](https://github.com/widmann/firfilt)  
- AMICA, see the website of [Jason Palmer](https://sccn.ucsd.edu/~jason/amica_web.html) for setup. The MPICH installation file comes with the plugin when downloading AMICA via the EEGLAB plugin manager. 
- [bva-io](https://github.com/arnodelorme/bva-io) newer than v1.7. NOTE: The release tags in the repository are not up to date, you need to download the main branch directly.
- [Zapline-plus](https://github.com/MariusKlug/zapline-plus) for line noise removal. 
- [Fieldtrip](https://github.com/fieldtrip/fieldtrip) for BIDS compatibility and much more.

## Noteworthy additions for follow-up processing 

These tools are not required to run the pipeline itself but are either used regularly in our own research or may be part of MoBI workshops.

- [Unfold Toolbox](https://github.com/unfoldtoolbox/unfold)
- [Eye-EEG extension for EEGLAB](https://github.com/olafdimigen/eye-eeg)
- [Brainstorm](https://github.com/brainstorm-tools/brainstorm3)
