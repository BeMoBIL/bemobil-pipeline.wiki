BeMoBIL pipeline requires the following to be installed to optimally operate. 
Except for the Matlab version & toolboxes, we provide download links to all of the tools the pipeline depends on. 

# MATLAB 
The pipeline was created using Matlab R2019. Recommended R2019a or above. 

## List of Matlab toolboxes required 
- Signal Processing Toolbox
- Statistics and Machine Learning Toolbox
- Optimization Toolbox

# EEGLAB
The pipeline was created using [EEGLAB](https://github.com/sccn/eeglab) version v2020.
Recommended v2020 or above.
 
## List of EEGLAB Plug-ins required
See also documentation for [EEGLAB Plugin Manager](https://sccn.ucsd.edu/eeglab/plugin_uploader/plugin_list_all.php)   
- Standard plugins: Clone recursively (git clone -recursive) or install via the EEGLAB plugin manager  
  [IClabel](https://github.com/sccn/ICLabel)  
  [Clean_rawdata](https://github.com/sccn/clean_rawdata/wiki)  
  [dipfit](https://sccn.ucsd.edu/eeglab/plugins/dipfit3.7.zip)  
  [firfilt](https://github.com/widmann/firfilt)  
- AMICA, see the website of [Jason Palmer](https://sccn.ucsd.edu/~jason/amica_web.html) for setup. The MPICH installation file comes with the plugin when downloading AMICA via the EEGLAB plugin manager. 
- [bids-matlab-tools](https://github.com/sccn/bids-matlab-tools)
- [bva-io](https://github.com/arnodelorme/bva-io) 
- [FieldTrip](https://github.com/fieldtrip/fieldtrip) of FieldTrip LITE for data2bids sufficiently new version (from April 2021 onwards, LITE via the EEGLAB plugin manager is also good)

# Other tools 
- [NoiseTools](http://audition.ens.fr/adc/NoiseTools/src/) for line noise removal 

# For MoBI Workshop May 2021
The following are required for hands-on sessions on DAY 3 of MoBI Workshop 1.0 on May 25-27 2021.
- [Unfold Toolbox](https://github.com/unfoldtoolbox/unfold/archive/refs/heads/master.zip) up-to-date version
- [Eye-EEG extension for EEGLAB](https://github.com/olafdimigen/eye-eeg/archive/refs/heads/master.zip) v0.85
- [Brainstorm](https://github.com/brainstorm-tools/brainstorm3)
