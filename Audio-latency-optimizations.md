# Audio latency optimizations

Other than in games, audio latency on media players is not a big problem, as long as audio and video are in sync. On pulseaudio, I have identified two types of latency, the filter latency introduced by pulseaudio equalizer and the buffer latency between the different pulse filter and sound modules, both with different symptoms.

#### 1. Latency introduced by pulseaudio equalizer module

Unfortunately it seems that the pulseaudio module does not report the correct latency back to the media players (not only Kodi). On my different systems, this causes an audio delay of 350ms compared to the video stream. 

To compensate for this, the latency offset slider has been introduced to the addon. This setting will be saved depended on the output device and whether equalizer is in the playback chain or not. 

This method also provides the possibility do compensate for latencies introduced by the output device. For example my Bose bt-earphones have a latency of 150ms on the raspberry pi. So to playback over *equalizer -> BT-Bose* gives a total latency of 500ms. With the latency-offset slider, it is possible to configure pulseaudio for this and get video and audio perfect in sync. 

This settings will be saved, so whenever I choose *equalizer -> BT-Bose* as output, the correct latency of 500ms will be set in the system.

#### 2. Latency introduced by pulseaudio buffers

Especially in case of chains, the latency between different pulseaudio modules will sum up. This does not affect the audio/video synch, however may be a bit disturbing if you start / stop / seek the playerback, as the audio playback will start and stop a bit later than the video playback. 

This can be optimized by configuring pulseaudio buffer sizes. 

edit ~/.config/pulse/default.pa, find and change the line          

	...
	load-module module-udev-detect
	...

to

	...
	load-module module-udev-detect tsched=no
	...

edit ~/.config/pulse/daemon.conf, find and change the lines

	...
	; default-fragments = 8
	; default-fragment-size-msec = 25
	...

and change them to

	...
	default-fragments = 2
	default-fragment-size-msec = 15
	...
 
restart pulseaudio or reboot. 

This will reduce the buffer sizes and with this start the audio playback more immediate. If the buffer size becomes to small however, the audio quality can be affected.    