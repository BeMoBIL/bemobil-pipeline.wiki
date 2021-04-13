BeMoBIL pipeline requires the following to be installed to optimally operate. 
Except for the Matlab version & toolboxes, all of the tools the pipeline depends on can be downloaded from here (link to the BeMoBIL EEGLAB repository?). 

# MATLAB 
The pipeline was created using Matlab 20XX. Recommended 20XX or above. 

## List of Matlab toolboxes required 
- Signal Processing Toolbox
- Statistics and Machine Learning Toolbox

# EEGLAB
The pipeline was created using [EEGLAB](https://github.com/sccn/eeglab) version v2021. Recommended v2021 or above.
 
## List of EEGLAB Plug-ins required
- Standard plugins: Clone recursively (git clone -recursive) or install via the EEGLAB plugin manager
- Zapline from [NoiseTools](http://audition.ens.fr/adc/NoiseTools/src/)
- AMICA, see the website of [Jason Palmer](https://sccn.ucsd.edu/~jason/) for setup
- bids-matlab-tools (bemobil_bids2set requires an unofficial version here [link to repository])

# Other tools 
FieldTrip (bemobil_bids2set requires an unofficial version here [link to repository])
