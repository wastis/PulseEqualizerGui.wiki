# Kodi PulseEqualizer GUI Addon

PulseEqualizer GUI is an addon that provides a pulseaudio configuration front end for linux based Kodi systems. 

This includes:

- Configuration of the pulseaudio equalizer and profile management

- Manage equalizer profiles (add, remove and change)

- [Digital Room Correction](https://github.com/wastis/PulseEqualizerGui/wiki/Digital-Room-and-Digital-Speaker-Correction) and room correction management

- Adjust latency-offset

- System volume control

- [Hotkeys](https://github.com/wastis/PulseEqualizerGui/wiki/Configure-Hotkeys)

### Tested on

> Linux Mint 20.1   

> Debian 10/11 headless [example setup](https://github.com/wastis/PulseEqualizerGui/wiki/Example-setup-on-Debian-Headless)  

> Raspberry PI 2b and 3b [example setup](https://github.com/wastis/PulseEqualizerGui/wiki/Example-setup-on-Raspberry-Pi) 

> Ubuntu 18 headless  

### Installation

Pulse Equalizer requires the module pulseaudio-equalizer to be installed on the system.

	sudo apt install -y pulseaudio-equalizer

On **headless systems**, Kodi needs to be launched in a user session with pulseaudio and dbus service already running. It further requires to be set to use pulseaudio instead of alsa by setting the environment variable KODI_AE_SINK=PULSE.

On **slow systems**, such as raspberry PI 2/3, the python standard libraries should be pre-compiled with optimization level 1 set. This significantly improves the performance of all addons.

See Raspberry PI and Debian headless chapters for examples.

*2022 wastis*

![Kodi PulseEqualizerGui](https://github.com/wastis/PulseEqualizerGui/blob/main/resources/images/Equalizer.png)