# Filter chains
PulseEqualizer GUI supports pre-configured filter chains. A filter chain is a list of module-ladspa-sink’s and one optional module-equalizer-sink connected in a row to each other.

To define a chain, the modules need to be loaded in the reverse order always referring to next filter or module in stream direction. To do this, a unique name must be given to the module via the  sink_name parameter and the following filter must be set by it’s name via the sink_master parameter. It is possible to also set a display name for the filter by e.g. sink_properties="device.description=EQ-1"

As an example within the ~/.config/pulse/default.pa:

Connect the equalizer to the audio device 

	load-module module-equalizer-sink sink_name=eq_1 sink_properties="device.description=EQ-1"

Connect a ladspa filter to the equalizer_1 (given the sc4 ladspa filter is available on the system)

	load-module module-ladspa-sink sink_master=eq_1 sink_name=co_1 sink_properties="device.description=CO-1" plugin=sc4_1882 label=sc4 control=1,1.5,401,-20,20,5,15

The sc4_1882 filter is a compressor to keep audio volume at about the same level and needs to be installed with the swh-plugins package.

	sudo apt install swh-plugins


On playback, PulseEqualizer GUI will connect the chain together based on the sink_master, when first element of the chain is selected within Kodi.

Warning: you might experience instability of pulseaudio, when using chains in combination with removable devices (bluetooth, usb-dongle, etc). In this case, disable the module loading of "load-module module-switch-on-connect" and "load-module module-switch-on-port-available" in default.pa by commenting them out.