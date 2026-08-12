# soundkeeper-linux
Linux equivalent of SoundKeeper (to prevent external audio devices from putting themselves to sleep).

# Support
ZERO SUPPORT, WARRANTIES, OR GUARANTEES OF ANY KIND (other than the applicable GPL license) ARE PROVIDED BY THE DEVELOPER.

You use this software entirely at your own risk, and the issue tracker is intentionally closed. If you want anything about this software changed or fixed, create your own fork and fix it yourself. You are welcome to send a pull request if you want to be a particularly good Samaritan, but I make no guarantees that I'll ever merge it or even comment on it.

# What is this for?
Home theater receivers (AVRs), wireless gaming headsets, and other external audio devices are often designed to power down their amplifiers or put themselves to sleep if the audio stream is pure silence for some (short) period of time. When the audio stream starts playing again, there's an annoying lag before the external audio device finally wakes up and starts producing audio again. This is super annoying for Linux-based PCs or gaming devices where audio isn't always constantly playing, because it means the first few moments of audio are wrongly inaudible when audio starts playing after a few minutes of silence.

[SoundKeeper](https://veg.by/en/projects/soundkeeper/) is a Windows app designed to solve this problem for Windows PCs by always emitting a non-audible audio stream in the background (low frequency -- below the range of human hearing -- at low volume) to prevent the audio device from going to sleep. It works very well and is absolutely essential for anyone who connects their Windows PC to a home theater AVR or a wireless gaming headset.

This project is the equivalent of that, but for Linux systems with a desktop environment. It's really just a simple `bash` script around the `play` command provided by the `sox` package.

In my limited experimentation to date, I have not found a way to make this work on a console-only system (such as Raspberry Pi OS Lite) without blocking/preventing audio output from other programs (such as games and emulators). It's on my mental TODO list to look into this deeper to see if it can be made to work there. I will update this paragraph if I ever figure it out.

# Prerequisites
1. A Linux system with a desktop environment and either the ALSA or PulseAudio sound system.
1. GNU `bash`
1. GNU `grep`
1. GNU `ps`
1. [SoX](https://github.com/chirlu/sox) (install via your system's package manager)

# Installation
1. `sudo -i` (to open a shell as `root`)
1. `cd /usr/local/src`
1. `git clone https://github.com/c0d3h4x0r/soundkeeper-linux.git`
1. `cd soundkeeper-linux`
1. `cp ./usr/local/sbin/soundkeeper-* /usr/local/sbin/`
1. `chmod ugo+x /usr/local/sbin/soundkeeper-*`

# Configuration and usage
The `soundkeeper-*` script is smart enough to only run a single instance of itself on the system, even if multiple users execute it or one user executes it multiple times.

Two versions of the script are provided:
 - `soundkeeper-pulseaudio`: for systems that use the PulseAudio sound system
 - `soundkeeper-alsa`: for systems that use the ALSA sound system

In whatever control panel or app you use to control autostart programs for your desktop environment (I've used *Autostart* in KDE Plasma, and *Autostar* for GNOME), add a new entry to run the correct `soundkeeper-*` script automatically at startup.

Alternatively, you could add a global profile login script (example: `/etc/profile.d/soundkeeper.sh`) to automatically run the correct `soundkeeper-*` script as a background job at login.

After configuring the script to run at login/startup, log out, log back in, open a command shell, and run `sudo ps aux | grep -F soundkeeper` to verify the background process is running. You won't hear anything (that's the point), but you should notice your external audio device no longer goes to sleep or fails to play the first few moments of audio produced by other applications.
