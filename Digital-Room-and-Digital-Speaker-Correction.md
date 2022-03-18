# Digital Room and Digital Speaker Correction

The aim of digital room or speaker correction is to produce a flat amplitude cross the whole spectrum and, to a certain extend, compensate speaker deficiencies or room audio reflections. 

**This can significantly improve the audio quality**.    

PulseEqualizer has some functionality that supports digital room correction for each channel. 

The basic procedure is as follows.

1. Play a sweep	- to measure the channel
2. Import the recorded spectrum of the previous sweep and save it as room correction
3. Select the room correction per audio device

Detailed example with pictures can be found here:
[HOWTO Digital Room Correction](https://forum.kodi.tv/showthread.php?tid=365874)

#### Combination of digital correction and filter profiles

The digital room correction is then fixed for the channel and not changed by the slider settings or the filter profiles. Those come on top to the room correction and stored separately.

#### The Sweep

The sweep is a linear sweep and produces a flat amplitude for all frequencies between 50Hz and 20kHz. This is different to other programs that produce a logarithmic sweep. 

#### File Format

The file format used by PulseEqualizer however is an open csv file format and of course open for manual changes. With this it is possible to configure the filter in any way.

The room correction filter are stored internally as filter coefficients and range from 0 (off) to 1 (no change to volume) to 2(double volume) and so on.

The files to imported are in dB and follow a specific naming convention, one file per channel.

	name.[channel_nr].txt
	
	livingroom.1.txt   (front-left)
	livingroom.2.txt   (front-right)
	...

Audacity is a tool that can produce those files. 
