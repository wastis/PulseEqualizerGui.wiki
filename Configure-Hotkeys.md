PulseEqualizer allows direct access to the main menus via hotkey configurations.

For easy configuration, PulseEqualizer (v.2.1.3+) includes a mini keymap editor.

Following commands are available and can be inserted in the keymaps.xml:
	
- xbmc.RunScript(script.pulseequalizer.gui)			: 	Main menu
- xbmc.RunScript(script.pulseequalizer.gui,profile)	:	Profile selection menu
- xbmc.RunScript(script.pulseequalizer.gui,equalizer)	:	Equalizer Window
- xbmc.RunScript(script.pulseequalizer.gui,device)	:	Output device selection
- xbmc.RunScript(script.pulseequalizer.gui,correction):	Room Correction menu
- xbmc.RunScript(script.pulseequalizer.gui,latency)	:	latency slider


- xbmc.RunScript(script.pulseequalizer.gui,volup)		:	increase system volume
- xbmc.RunScript(script.pulseequalizer.gui,voldown)	:	decrease system volume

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

Do not insert volup / voldown into the "gloal" section, as every time you press the key, an new instance of the script and the pyhton module is started. This may slow the system down. 

If you use volup/voldown on a headless system, you may want to disable the flat volume control of pulseaudio to avoid conflict between Kodi and PulseEqualizerGui. 

This is done by inserting a line into pulse/daemon.conf followed by a pulseaudio restart.

	...
	flat-volumes = no
	...

