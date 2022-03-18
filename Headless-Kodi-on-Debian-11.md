# Headless Kodi on Debian 11

This is an example setup for Kodi with PulseEqualizer Gui running on a headless Debian 11. I personally like Debian as it is slim, fast and the whole set-up process is very easy. Disadvantage is, Kodi on Debian is not always on the latest release. If it is important to be always on the latest release of Kodi, it is better to choose Ubuntu as base system.    

## Installation

Download Debian net install and launch it. I personally prefer the non-graphical installation, so select _Install_. Everything should be straight forward. 

In the Software selection:

	- un-select	Debian desktop environment
	- un-select	Gnome
	- select 	ssh
	- select	standard system utilities

### Basic Preparation
When installation if Debian base system is finished and after reboot, some basic setup steps needs to be done. Login as root.

	#
	# console login as root
	#
	
	# very basic tools installation
	apt install sudo net-tools
	
	# add your "user" to sudo
	usermod -a -G sudo,input "user"
	
	# if needed, check ip address (to use ssh, for example)
	ifconfig
	
	# we are done as root
	exit

### PulseAudio and Kodi installation procedure

Everything else needs to be done as "user". So login as "user" via e.g. ssh for easy copy / paste.

It is possible to copy the whole content in the box below and paste it to the ssh console. After entering the password, it will run the complete installation steps automatically. 

	#
	# Important, login as "user" e.g. remote (ssh "user"@ip)
	#
	
	#install required packages
	sudo apt install -y vim samba kodi pulseaudio pulseaudio-equalizer swh-plugins python3-pil
	
	# add your user to required groups
	sudo usermod -a -G pulse $USER
	
	# optional - disable vim visuell mode
	echo "set mouse-=a" >> ~/.vimrc
	
	# enable and start pulseaudio, ensure default configuration is created
	systemctl --user daemon-reload 
	systemctl --user enable pulseaudio.service 
	systemctl --user enable pulseaudio.socket 
	systemctl --user start pulseaudio.service
	
	#create pulseaudio user configuration
	mkdir -p ~/.config/pulse 
	cp /etc/pulse/daemon.conf /etc/pulse/default.pa ~/.config/pulse/
	
	# optional - create static audio filter
	echo -e 'load-module module-equalizer-sink sink_name=eq_1 sink_properties="device.description=EQ-1"\nload-module module-ladspa-sink sink_master=eq_1 sink_name=co_1 sink_properties="device.description=CO-1" plugin=sc4_1882 label=sc4 control=1,1.5,401,-20,20,5,15' >>  ~/.config/pulse/default.pa
	systemctl --user restart pulseaudio.service
	
	#prepare kodi auto startup in user session
	mkdir -p ~/.config/systemd/user/
	echo -e '[Unit]\n Description=kodi startup service\n After = pulseaudio.service\n\n[Service]\n Environment = KODI_AE_SINK=PULSE\n ExecStart=/usr/bin/kodi\n TimeoutSec=0\n StandardOutput=journal\n StandardError=journal\n Restart = on-abort\n RemainAfterExit=yes\n\n[Install]\n WantedBy=default.target\n' > ~/.config/systemd/user/kodi.service
	
	# enable kodi service
	systemctl --user enable kodi.service
	
	#enable user linger for the user. This will autoload the user's systemd scripts on system start up
	loginctl enable-linger $USER
	
	#
	# Install PulseEqualizer Gui
	#
	
	# create addon directory
	mkdir -p ~/.kodi/addons/script.pulseequalizer.gui
	
	# download PulseAudioEqualizer and extract it to the addon directory
	wget https://github.com/wastis/PulseEqualizerGui/archive/refs/tags/v2.1.1.tar.gz
	tar --strip-components 1 -C ~/.kodi/addons/script.pulseequalizer.gui -xf v2.1.1.tar.gz 
	
	# finnaly start Kodi. It will ask to enable PulseEqualizer Gui. Just press Yes. 
	systemctl --user restart kodi

## Optimizations

In order to speed up the system, some optimizations are possible.

	#
	# Boot time
	#

	#for faster bootup, set GRUB timeout to 0
	sudo mv /etc/default/grub /etc/default/grub.bk
	sudo bash -c "echo -e ""'GRUB_HIDDEN_TIMEOUT_QUIET=true\nGRUB_TIMEOUT=0\nGRUB_CMDLINE_LINUX_DEFAULT="quiet"\nGRUB_CMDLINE_LINUX="quite"\nGRUB_RECORDFAIL_TIMEOUT=0'"" > /etc/default/grub"
	sudo update-grub

	#
	# General addon performance
	#

	# Improve Kodi's addon's performance, this will set read/write/execute-rights for everyone to python cache
	sudo find /usr/lib/python3* -name "__pycache__" -exec chmod -R 777 {} \;

	# as an alternative, pre-compile python libraries with optimization level 1
	# sudo python -m compileall -o 1 /usr/lib/python3*
	
	#
	# Audio latency
	#

	# decrease audio latency by lowering the pulseaudio buffer size - these are very small buffers, increase them if audio problems occure
	echo -e '\ndefault-fragments = 2\ndefault-fragment-size-msec = 15\n' >> ~/.config/pulse/daemon.conf
	systemctl --user restart pulseaudio.service


