This script can turn a Linux rig into a 24-7 JW Broadcasting "TV station".

* Videos is played randomly in a loop
* New videos get downloaded regularly
* Resumes playback when restarting
* Old videos get deleted when disk space is low
* Videos belonging to selected categories is kept longer

## Configuration

All configuration is done inside the script, and is pretty self-explanatory.

*As the message there says, the configuration is not fool-proof. Setting variables to invalid values can cause the script to malfunction in weird ways - and I'm to lazy to find out what could happen.*

## Installation and preparation

This guide is written for a Raspberry Pi, but naturally this can be used on any Linux box. If you're not using a Pi, you'll have to change the line starting with `omxplayer` in the config file to another media player.

---

Install your distro of choice to a SD-card. A lite version of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is a good choice :)

Maybe add a partition on the SD-card for storing the videos, before you plug it into the Pi... Or add some external storage.

Boot the Pi and login. User: `pi` Password: `raspberry` Hostname: `raspberrypi` (if you are SSH'ing)

Install the required software

    sudo apt-get update
    sudo apt-get install omxplayer git

Download and install the JW scripts

    git clone https://github.com/allejok96/jw-scripts.git
    cd jw-scripts
    sudo ./install.sh

Tweak the configuration (at least comment out `unconfigured=1`)

    sudo nano /etc/jwb-rpi.conf

Enable the service

    sudo systemctl enable jwb-rpi jwb-rpi-downloader

If you selected some categories with `keep_categories` you can run this command to download all videos from them. This might take a while. If you didn't select any categories, all videos - yes *ALL* - will be downloaded.

    jwb-rpi-downloader

Now you should have your own JW Broadcasting TV station. Reboot it and see if it works!

    reboot
