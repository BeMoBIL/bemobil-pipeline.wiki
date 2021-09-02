The BeMoBIL Pipeline is an open-source MATLAB toolbox for processing and visualization of mobile brain/body imaging data. It includes wrappers for EEGLAB functions, the use of additional EEGLAB plugins, and comes with additional functionalities. The EEG preprocessing incorporates a robust cleaning protocol optimized for MoBI data, which is typically contaminated with motion artifacts (more muscle movement, cable sway, fluctuating line noise...), but should be also applicable on stationary data with minor parameter tuning. Using the configuration struct, users can also easily customize the pipeline to fit the needs of their own data. Each processing step is documented within the EEG.etc struct and analytics plots are generated throughout the process to enable quick and effective checks of the data.

In parallel, the pipeline performs preprocessing of motion data that is synchronized to the EEG data at import. This way, users are able to analyze the EEG and motion streams "together", meaning that events extracted from motion data can be copied to the EEG data, for example.  

Apart from the preprocessing and spatial filtering pipeline, there is also a functionality to improve the group level analysis for sources (ICs) by using a repeated clustering approach that optimizes the clustering for a given region of interest.

If you have any comments, questions, or suggestions, please open issues here on git, join our [discord server](https://discord.gg/xJMru7XVXY), or write an email to marius.s.klug@gmail.com! 

***

A guide to setting up the necessary tools and dependencies for the pipeline can be found [here](https://github.com/BeMoBIL/bemobil-pipeline/wiki/Requirements-for-BeMoBIL-Pipeline). Once all this is set, download or clone this repository and drop it in the plugin folder of your EEGLAB. 


***

Following is an example of the BeMoBIL pipeline output :   

    Data/
        0_source-data
        1_BIDS-data
        2_raw-EEGLAB
        3_EEG-preprocessing
        4_spatial-filters 
        5_single-subject-EEG-analysis
        6_single-subject-motion-analysis  



When the source data is in .xdf format, you can use [bemobil_xdf2bids](https://github.com/BeMoBIL/bemobil-pipeline/wiki/BeMoBIL-BIDS-tools-:-XDF2BIDS) to first convert it to BIDS. Otherwise, we encourage you to first have it ready in [BIDS](https://bids.neuroimaging.io/) using tools provided by [FieldTrip](https://github.com/fieldtrip) or [EEGLAB](https://github.com/sccn/bids-matlab-tools).   

For getting started, we recommend you to have a look at the following three scripts in the root directory of the pipeline. 

    example_bemobil_process_all_EEG_data.m
    example_bemobil_process_all_motion_data.m
    example_bemobil_config.m


The two scripts `example_bemobil_process_all_EEG_data.m` and `example_bemobil_process_all_motion_data.m` will both load `example_bemobil_config.m`. So the configuration file serves as the summary of settings used throughout the pipeline. For customizing, please read through the comments in `example_bemobil_config.m`. There is one more mfile prefixed by `example_`, which is

    example_bids_metadata.m 

This script contains the metadata struct that one can enter as input to `bemobil_xdf2bids.m`. If you already have your data in BIDS or do not need to add metadata during xdf to bids conversion, you may skip this step by commenting out corresponding lines in `example_bemobil_process_all_EEG_data.m` which contains codes that import data. Specific instruction is given as comments. If you already have your data in BIDS, you can as well skip this part.  