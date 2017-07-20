Welcome to the Goffin Lab wiki.

### Goal
This repo will store all the code you will need as a Goffin Lab member.

### Approach
We use a mostly matlab-based approach for our data analysis. We will provide a collection of functions for analysis of electrophysiological data from our neuroscience experiments.

We break our repository into preprocessing elements (automated processing to extract LFP and spiking activity which are the basis of nearly all of our work) and analysis elements that will be individualized to the particular experiment and experimenter.

###  Electrophysiological recordings
Unless stated otherwise, electrophysiological signals are acquired continuously at 20 kHz sampling rate and bandpass-filtered between 0.1 Hz – 6 kHz.

### Preprocessing
All data are preprocessed into a single set of formats that can then be used by our analysis code. 
Those formats are described under the ['Data Formatting Standards'](https://github.com/darrengoffin/goffinlab/wiki/Data-Formatting-Standards) page on the wiki.

### Analysis
Analysis scripts begin "DG_". In this way, we avoid name duplication with the other external packages (and all our code can be searched in Matlab with TAB autocomplete).

All analyses must be performed using these scripts. If you generate your own scripts they must be added to this repo to ensure consistency and correct coding. 