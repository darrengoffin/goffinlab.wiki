### Basepath

You recordings should be placed into a folder with the following basepath: '/experimenter/animal/'

* Replace experimenter with your name
* Replace animal with the animal ID

### Animal metadata

Metadata regarding animal information, surgery details, probe details should be recorded here

### Recordings

A new folder '/experimenter/animal/recordings/' will contain all raw recordings. These can be organised in folders as you see fit. However, they should be logically named so that another person can understand their organisation.

### LFP

The raw (1250Hz, all channels) LFP will be stored in a baseName.lfp.mat file.
This file has the LFP data for every channel in the recording.
The channels are mapped according to the probe used.