PulseEqualizer allows direct access to the main menus via hotkey configurations.

Following commands are available and can be inserted in the keymaps.xml:
	
- xbmc.RunScript(script.pulseequalizer.gui)			: 	Main menu
- xbmc.RunScript(script.pulseequalizer.gui,profile)	:	Profile selection menu
- xbmc.RunScript(script.pulseequalizer.gui,equalizer)	:	Equalizer Window
- xbmc.RunScript(script.pulseequalizer.gui,device)	:	Output device selection
- xbmc.RunScript(script.pulseequalizer.gui,correction):	Room Correction menu
- xbmc.RunScript(script.pulseequalizer.gui,latency)	:	latency slider


- xbmc.RunScript(script.pulseequalizer.gui,volup)		:	increase system volume
- xbmc.RunScript(script.pulseequalizer.gui,voldown)	:	decrease system volume
 

#### Slider Step Size

As of v2.1.2 and in case of a slow key repeating remote control, it is possible to specify a increased step size for the sliders in the Volume Gui and Equalizer Gui.

this is done by adding the step size (1-10) into the command. 

- xbmc.RunScript(script.pulseequalizer.gui,equalizer,10)	: increases the step size to 10
- xbmc.RunScript(script.pulseequalizer.gui,volup,5) 		: increases the step size to 5
- xbmc.RunScript(script.pulseequalizer.gui,volup,5) 		: increases the step size to 5

also possible:

- xbmc.RunScript(script.pulseequalizer.gui,5)	: this will bring up the main menu and increases the step size to 5 if system volume or equalizer is chosen. 

#### Example

Examples of a file keymap file: ~/.kodi/userdata/keymaps/equalizer.xml

	<keymap>
		<global>
			<keyboard>
				<l>xbmc.RunScript(script.pulseequalizer.gui,profile)</l>
				<m>xbmc.RunScript(script.pulseequalizer.gui,equalizer)</m>
				<n>xbmc.RunScript(script.pulseequalizer.gui,device)</n>
				<p>xbmc.RunScript(script.pulseequalizer.gui,latency)</p>
			</keyboard>
		</global>
		<FullscreenVideo>
			<keyboard>
				<f>xbmc.RunScript(script.pulseequalizer.gui,volup)</f>
				<e>xbmc.RunScript(script.pulseequalizer.gui,voldown)</e>
			</keyboard>
		</FullscreenVideo>
	</keymap>

For my old TV, which assigns the color and program up and down buttons.

	<keymap>
		<global>
			<keyboard>
				<key id="251">RunScript(script.pulseequalizer.gui,5)</key>
			</keyboard>
		</global>
		<FullscreenVideo>
			<keyboard>
				<key id="252">RunScript(script.pulseequalizer.gui,device)</key>
				<key id="253">RunScript(script.pulseequalizer.gui,equalizer,10)</key>
				<key id="210">RunScript(script.pulseequalizer.gui,volup,5)</key>
				<key id="211">RunScript(script.pulseequalizer.gui,voldown,5)</key>
			</keyboard>
		</FullscreenVideo>
	</keymap>

Do not insert volup / voldown into the "gloal" section, as every time you press the key, an new instance of the script and the pyhton module is started. This may slow the system down. 

If you use volup/voldown on a headless system, you may want to disable the flat volume control of pulseaudio to avoid conflict between Kodi and PulseEqualizerGui. 

This is done by inserting a line into pulse/daemon.conf followed by a pulseaudio restart.

	...
	flat-volumes = no
	...

