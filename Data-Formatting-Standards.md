### Basepath

You recordings should be placed into a folder with the following basepath: '/experimenter/animal/'

* Replace experimenter with your name
* Replace animal with the animal ID

### Animal metadata

Metadata regarding animal information, surgery details, probe details should be recorded here

### Recordings

A new folder '/experimenter/animal/recordings/' will contain all raw recordings. These can be organised in folders as you see fit. However, they should be logically named so that another person can understand their organisation.

### LFP

To analyse LFP data, we reduce the sampling rate of our acquired data to something more manageable and that speeds up computations. The lab uses a sample rate of 1250 Hz for LFP analysis.

Decimation is a 2-step process: 
1. Reduce high-frequency signal components with a digital lowpass filter.
2. Downsample the filtered signal by R; that is, keep only every Mth sample (i.e. R = 20000 Hz / 1250 Hz = 16).

*Why do we first use a lowpass filter?*
Downsampling alone causes aliasing of high-frequency signal components. The first step, if necessary, is to suppress aliasing to an acceptable level. To ensure this, the cutoff frequency must be less than 1 / R times the Nyquist (i.e. (1 / 16) * 10000Hz = 625 Hz).

To achieve this, we use the Matlab function **decimate()**. This function filters the data with an 8th order Chebyshev Type I lowpass filter with cutoff frequency .8*(Fs/2)/R (i.e 500 Hz), before resampling at 1/R times the original sample rate (i.e. 1250 Hz). 

We then store this data in a struct called LFP. This struct is saved as a baseName.lfp.mat file. This file has the LFP data for every channel in the recording. The channels are mapped according to the probe used.