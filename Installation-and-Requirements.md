# Download and installation

To install the toolbox, download the [latest release](https://github.com/BeMoBIL/bemobil-pipeline/releases) version of the pipeline and drop it in the plugin folder of your EEGLAB. You can also clone this repository using git if you plan to make changes and contribute them. 

MATLAB needs to be restarted for this to take effect.

# Requirements

BeMoBIL pipeline requires the following to be installed to optimally operate. 
Except for the Matlab version & toolboxes, we provide download links to all of the tools the pipeline depends on. 

## MATLAB 
The pipeline was created using Matlab R2019. Recommended R2019a or above. 

### Required MATLAB toolboxes
- Signal Processing Toolbox
- Statistics and Machine Learning Toolbox
- Optimization Toolbox

## EEGLAB
The pipeline was created using [EEGLAB](https://github.com/sccn/eeglab) v2020.
Recommended v2020 or above.
 
### Required EEGLAB Plug-ins
See also documentation for [EEGLAB Plugin Manager](https://sccn.ucsd.edu/eeglab/plugin_uploader/plugin_list_all.php)   
- Standard plugins: Clone recursively (git clone -recursive) or install via the EEGLAB plugin manager  
  [IClabel](https://github.com/sccn/ICLabel)  
  [Clean_rawdata](https://github.com/sccn/clean_rawdata)  
  [dipfit](https://github.com/sccn/dipfit)  
  [firfilt](https://github.com/widmann/firfilt)  
- AMICA, see the website of [Jason Palmer](https://sccn.ucsd.edu/~jason/amica_web.html) for setup. The MPICH installation file comes with the plugin when downloading AMICA via the EEGLAB plugin manager. 
- [bids-matlab-tools](https://github.com/sccn/bids-matlab-tools)
- [bva-io](https://github.com/arnodelorme/bva-io) 
- [FieldTrip](https://github.com/fieldtrip/fieldtrip) or FieldTrip LITE for data2bids sufficiently new version (from April 2021 onwards, LITE via the EEGLAB plugin manager is also good)

## Other required tools 
- Both [NoiseTools](http://audition.ens.fr/adc/NoiseTools/src/) and [Zapline-Plus](https://github.com/MariusKlug/zapline-plus) (wrapper for a function of noisetools) for line noise removal 

## Noteworthy additions for follow-up processing 

These tools are not required to run the pipeline itself but are either used regularly in our own research or may be part of MoBI workshops.

- [Unfold Toolbox](https://github.com/unfoldtoolbox/unfold)
- [Eye-EEG extension for EEGLAB](https://github.com/olafdimigen/eye-eeg)
- [Brainstorm](https://github.com/brainstorm-tools/brainstorm3)
