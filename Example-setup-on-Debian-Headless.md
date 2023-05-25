This is an example setup for Kodi with PulseEqualizer Gui running on a headless Debian 11. I personally like Debian as it is slim, fast and the whole set-up process is very easy. Disadvantage is, Kodi on Debian is not always on the latest release. If it is important to be always on the latest release of Kodi, it is better to choose Ubuntu as base system.    

## Installation

Download Debian net install and launch it. I personally prefer the non-graphical installation, so select _Install_. Everything should be straight forward. 

In the Software selection:

	- un-select	Debian desktop environment
	- un-select	Gnome
	- select 	ssh
	- select	standard system utilities

### Basic Preparation
After installation and reboot, some basic setup steps needs to be done. Login as root.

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
	sudo apt install -y kodi pulseaudio pulseaudio-equalizer swh-plugins
	
	# add your user to required groups
	sudo usermod -a -G pulse $USER
	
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
	
	# power options
	# enable power-off and reboot in Kodi Power Options
	# backup the policy file, just in case
	sudo cp /usr/share/polkit-1/actions/org.freedesktop.login1.policy ~/org.freedesktop.login1.policy.bk
	# note: this will change /usr/share/polkit-1/actions/org.freedesktop.login1.policy
	echo -e "def r(c,v):\n\tp1=c.find(v)\n\tp2=c.find('</ac',p1)\n\treturn c[:p1] + c[p1:p2].replace('auth_admin_keep','yes')+c[p2:]\nwith open('/usr/share/polkit-1/actions/org.freedesktop.login1.policy', 'r') as f: c=f.read()\nwith open('/usr/share/polkit-1/actions/org.freedesktop.login1.policy', 'w') as f: f.write(r(r(c,'login1.power-off\"'),'login1.reboot\"'))" | sudo python3
	
	# Install PulseEqualizer Gui
	#
	
	# download linux addon repository and extract it to the addon directory
	wget https://raw.github.com/wastis/LinuxAddonRepo/master/repository.linuxaddons-1.0.1.zip
	
	#reboot
	sudo reboot
	
	# Kodi should come up now, if not check driver Installation below. 

	# within kodi 
	# -> Settings -> System -> Add-ons -> Unknown Source = on
	# -> Settings -> Add-ons -> Install from zip file
	# select Home folder -> repository.linuxaddons-1.0.1.zip
	# -> install from repository -> Linux Addon Repository -> Program add-ons -> Pulse Equalizer

#### Driver installation	

If Kodi is not coming up after reboot, some non-free Graphics driver or firmware might need to be installed.

In this case, visit [Debian graphics card](https://wiki.debian.org/GraphicsCard)

	#example of amd/ati
	
	#find graphic card name
	lspci -nn | grep VGA
	#-> 00:01.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Sumo [Radeon HD 6550D] [1002:9640]
	
	# add non-free sources to /etc/apt/sources.list
	sudo sed -i 's/main/main contrib non-free/g' /etc/apt/sources.list
	sudo apt update
	
	# install driver
	sudo apt install xserver-xorg-video-amdgpu
	
	# for very old chips:
	# sudo apt install xserver-xorg-video-ati
	
	# install firmware
	sudo apt install firmware-amd-graphics
	
	sudo reboot

#### USB auto mount

	#create udev script
	echo -e 'KERNEL!="sd[a-z][0-9]", GOTO="auto_mount_end"\nIMPORT{program}="/sbin/blkid -o udev -p %N"\nENV{ID_FS_LABEL}!="", ENV{dir_name}="%E{ID_FS_LABEL}"\nENV{ID_FS_LABEL}=="", ENV{dir_name}="usb-%k"\nACTION=="add", ENV{mount_options}="relatime,rw,user"\nACTION=="add", ENV{ID_FS_TYPE}=="exfat|vfat|ntfs", ENV{mount_options}="relatime,user,umask=000,utf8"\nACTION=="add", SUBSYSTEMS=="usb", SUBSYSTEM=="block", RUN+="/bin/mkdir -p /media/%E{dir_name}", RUN+="/usr/bin/systemd-mount --no-block -o $env{mount_options} /dev/%k /media/%E{dir_name}"\nACTION=="remove", SUBSYSTEMS=="usb", SUBSYSTEM=="block", ENV{dir_name}!="", RUN+="/usr/bin/systemd-umount -l /media/%E{dir_name}", RUN+="/bin/rmdir /media/%E{dir_name}"\nLABEL="auto_mount_end"' | sudo tee /etc/udev/rules.d/usb_auto_mount.rules 2&>1
	
	# reload rules
	sudo udevadm control --reload-rules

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
	
	# Improve Kodi's addon's menu performance
	# pre-compile python libraries with optimization level 1
	sudo python3 -m compileall -o 1 /usr/lib/python3*
	
	# as an alternative, this will set read/write/execute-rights for everyone to python cache
	# sudo find /usr/lib/python3* -name "__pycache__" -exec chmod -R 777 {} \;
	
	#
	# Audio latency
	#
	
	# decrease audio latency by lowering the pulseaudio buffer size - these are very small buffers, increase them if audio problems occure
	echo -e '\ndefault-fragments = 2\ndefault-fragment-size-msec = 15\n' >> ~/.config/pulse/daemon.conf
	systemctl --user restart pulseaudio.service


